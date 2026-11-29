# CMS admin notes (Nexus CMS Gateway + Decap)

Site: Throne of Families and Nations (`throneoffamiliesandnations.org`)
Gateway client id: `cmuksi5m70001psp7u5vj5dls`
Last updated: 2026-11-29

> This file is served publicly with the rest of the static site. It contains
> no secrets. Do not add tokens, keys or credentials here.

## How the admin works

- `/admin/` runs Decap CMS (loaded from unpkg) with a custom backend,
  `admin/nexus-gateway-backend.js`, registered as `nexus-gateway`.
- The backend does not talk to GitHub. It calls the Nexus CMS Gateway
  (`https://nexus-cms-gateway.nexus-digital-solutions.workers.dev`), which
  mints GitHub installation tokens and reads/commits files.
- Sign-in: a Nexus admin clicks "Edit this site" in the Gateway dashboard, or
  an editor uses the emailed magic link. Either way the browser lands on
  `/admin/#nexus_handoff=<token>`. `admin/index.html` captures the token before
  Decap boots, and the backend exchanges it (single use, about 60 seconds) for
  a session token held in **sessionStorage** (per tab; survives a refresh,
  cleared when the tab or browser closes; never localStorage or a cookie).
- Decap itself also keeps a "logged-in user" record in `localStorage` under
  the key `decap-cms-user` (name and login only, no token). It outlives the
  tab, which matters for the sign-in bug below.
- When there is no usable session the backend shows one full-page panel with
  a "Sign in" button (titles: "Sign in to edit this site", "You're signed
  out", "Your session has ended", "Can't reach the editing service", "Editing
  is paused for this account"). These panels come from `PANEL_COPY` in
  `nexus-gateway-backend.js`, not from Decap or the Gateway.
- Enforcement is on the Gateway (Bearer session token; 401 for a dead
  session, 403 `ACCESS_PAUSED` for paused access). The backend's
  `restoreUser()` only tells Decap's interface to treat someone as signed in.

## Incident 1: new posts failed to publish (Nov 2026)

**Symptom:** publishing a new blog post showed
`Failed to persist entry: GitHub read failed: Not Found`. Editing existing
posts was unaffected. It had worked for about three months.

**Not the cause:** tokens, the GitHub App, the private key, or the Gateway.
The Gateway correctly answered 404 for a filename that does not exist yet.

**Root cause:**
1. When saving a new entry, Decap checks whether the file already exists
   (`entryExist`, called from `generateUniqueSlug` during `persistEntry`).
2. Decap core 3.19.1 (bundled in decap-cms 3.16.3 and earlier) treated any
   error from that check as "file does not exist, carry on".
3. From decap-cms 3.17.0 (14 Oct 2026, core 3.20.0) only an error with
   `status === 404` counts as "does not exist". Anything else aborts the save.
4. `authedJson` threw a plain `Error` with no `status`, so the check failed.
5. `admin/index.html` loaded `decap-cms@^3.0.0`, so every browser silently
   moved to the newer Decap. The failure appeared only when someone next
   created a new post (the previous one in the repo is dated 2026-10-03).

**How it was confirmed:**
- DevTools Network tab: `GET .../entries?path=content/blog/2026-11-29-...&file=true`
  returned 404 and no `/commit` request followed.
- Stack trace: `nexus-gateway-backend.js` threw, `entryExist` re-threw,
  `generateUniqueSlug` then `persistEntry` aborted.
- Console showed `decap-cms-core 3.21.0` on the live page.

**Fix (two files in `admin/`):**
- `nexus-gateway-backend.js`: `authedJson` now sets `err.status = res.status`
  on failed Gateway responses, so a Gateway 404 reaches Decap as a status 404.
  This sits on top of the 7 Oct 2026 session refactor (sessionStorage, panels,
  access-paused handling), which still threw plain errors.
- `index.html`: Decap pinned to `decap-cms@3.18.0` (the version that was
  running when the fault was diagnosed). The 7 Oct refactor still used
  `^3.0.0`.

**Verify after deploy:** hard-refresh `/admin/` (Ctrl+Shift+R), open it via
"Edit this site", create a test post and publish. In Network, the
`...&file=true` request should return 404 and then a `/commit` request should
follow. Delete the test post afterwards.

## Incident 2: "You're signed out" panel after a valid magic link (Nov 2026)

**Symptom:** after clicking a fresh magic link, the page showed the
"You're signed out" panel while the address bar read
`/admin/#/collections/blog`, meaning Decap had in fact loaded the blog
collection underneath. Sign-in worked the first time, then failed on later
attempts, and it differed between devices.

**Root cause (from reading Decap 3.19.1 and 3.21.0 source; not yet observed
in a live browser trace):**
1. After any successful sign-in, Decap stores a user record in
   `localStorage` (`decap-cms-user`).
2. A later visit, for example the magic link opened in a new tab, has that
   record but an empty `sessionStorage` token. The handoff token is waiting
   but has not been exchanged yet.
3. On boot Decap calls `restoreUser()` because a stored user exists. The
   backend rejected it (no session token).
4. In Decap's `actions/auth.ts`, `authenticateUser()` handles a rejected
   restore by dispatching `logoutUser()`, which calls the backend's
   `logout()`. That method paints the "You're signed out" panel.
5. Decap then carries on and signs in with the handoff token, so the page
   underneath was fine, but the full-page panel stayed on top.

The logout-on-failed-restore behaviour is identical in core 3.19.1 and
3.21.0. It was harmless until the 7 Oct 2026 refactor made `logout()` show a
panel. So this is not caused by the Decap upgrade.

**Fix:** in `restoreUser()`, when there is no session token but a handoff
link is waiting (`window.__NEXUS_HANDOFF__` or `nexus_handoff=` in the URL),
exchange it and resolve, instead of rejecting. Decap then never calls
`logout()` during a valid sign-in. Exchange failures still show their own
panel (expired, network, paused) through `handleSessionFailure`. With no
token and no handoff, `restoreUser()` still rejects as before.

**Security impact:** none expected. The fix uses the same `ensureSession()`
and single-use handoff exchange as `authenticate()`, shares the one in-flight
exchange, stores nothing new, and the Gateway still enforces access.

**Verify after deploy:**
1. Sign in once (so `decap-cms-user` exists in localStorage).
2. Close the tab. Request a fresh magic link and open it in a new tab. It
   should land in the editor with no "signed out" panel.
3. Open `/admin/` directly in a new tab with no link: you should still see a
   sign-in style panel (that case is unchanged).
4. If the panel still appears, add `console.trace("logout called")` as the
   first line of `NexusGatewayBackend.prototype.logout`, reproduce, and read
   the stack trace to find the caller. Do not commit that line.

Quick diagnostic without code: in DevTools Console run
`localStorage.getItem('decap-cms-user')`. A value means a stored user exists;
`localStorage.removeItem('decap-cms-user')` clears it.

## Incident 3: blog cover images not shown (found Nov 2026)

**Symptom:** testimonies show their images, blog posts do not.

**Cause (confirmed by reading the repo; live site not inspected):**
1. `scripts/build-blog.js` read the Cover Image field (`image`) but never
   wrote it into the listing cards or the post pages.
   `scripts/build-testimonies.js` does write an `<img>` for each testimony,
   which is why only testimonies showed images. Cover images were never
   rendered on this site; this is unrelated to the Decap and backend fixes.
2. The stored value can also be wrong. The 2026-10-03 post stores
   `image: img-20261001-wa0004.jpg` (bare filename), while testimonies store
   `/images/uploads/<file>`. A bare filename resolves relative to
   `/blog/posts/` and 404s. Why the CMS stored it without a folder is not
   established. The file was not in `images/uploads/` in the local checkout
   when checked; the checkout may have been behind GitHub, so confirm it
   exists on GitHub.

**Fix:**
- `scripts/build-blog.js`: new `imageUrl()` turns a bare filename into
  `/images/uploads/<file>` and leaves full URLs and root-relative paths alone.
  The cover is now rendered as a thumbnail on `/blog/` cards and as a hero image
  on each post page. Images that fail to load
  hide themselves instead of showing a broken icon.
- `blog/blog.css`: `.post-thumb` and `.post-hero` styles.
- The home page's "Latest Updates" block is deliberately unchanged: it shows
  no cover images, and `latest.json` carries no `image` field.

**Verify after deploy:** open `/blog/` and a post page; the 3 Oct post
should show its cover if the file exists in `images/uploads/`. If the card
shows no image, check that file exists on GitHub; if it does not, the upload
never saved and the cover must be re-uploaded in the CMS. Also create a test
post with a cover image and check the saved markdown: `image:` should start
with `/images/uploads/`. If it is a bare filename again, the fault is on the
Gateway media route or the backend's media handling, not the build.

Images placed inside the post body with the markdown editor were never
affected by item 1, but they depend on the same path being valid.

### Incident 3b: the image file itself was never saved (Nov 2026)

After the build fix, covers still did not show. Neither image referenced by
the 3 Oct post (`img-20261001-wa0004.jpg`) nor the 29 Nov post
(`/images/uploads/whatsapp-image-2026-11-28-at-14.05.17.jpeg`) existed in
`images/uploads/` in a checkout that already had those posts' markdown.

**Likely cause (inferred from code, not yet confirmed by a live test):**
Decap hands images attached to an entry to the backend in `entry.assets`,
separate from `entry.dataFiles`, and expects the backend to commit them with
the entry (the Decap test and proxy backends do). `persistEntry` in
`nexus-gateway-backend.js` only committed `dataFiles`, so the post was saved
referring to an image that never reached GitHub.

**Fix:** `persistEntry` now uploads each asset through the Gateway's `/media`
route first (sequentially), then commits the post, so a post is never saved
pointing at a file that failed to upload. This needs a live test.

**Verify:** create a test post with a cover image and publish. On GitHub,
confirm a new file appears in `images/uploads/` and the post's `image:` value
starts with `/images/uploads/`. In DevTools Network you should see a
`POST .../media` before the `POST .../commit`. If no `/media` call appears,
Decap is not passing assets here and this theory is wrong.

**Existing posts:** posts saved before this fix still reference missing
files. Open each one in the CMS, re-select the cover image (re-upload it) and
publish again.

### Incident 3c: cover image cropped on post pages (Nov 2026)

**Symptom:** after the image started showing, a tall portrait photo appeared
as a wide strip of the blazer with the head cut off.

**Cause:** `.post-hero` forced every cover into a wide box
(`width:100%`, `max-height`, `object-fit:cover`), which centre-crops portrait
photos.

**Fix (`blog/blog.css` only):**
- `.post-hero` now shows the whole photo uncropped and centred
  (`object-fit:contain`, `width:auto`, max height `min(560px,75vh)`). Portrait
  photos leave empty space at the sides on desktop; that is intended.
- `.post-card .post-thumb` still crops to a card shape but from the top
  (`object-position:center top`), so heads stay in frame.
- If a banner look is preferred later, set `.post-hero` back to
  `width:100%; object-fit:cover; object-position:center top`, which keeps heads
  but cuts off the lower body of portrait photos.

## Favicon (added Nov 2026)

The site had no tab icon. `favicon.svg` at the repo root is a gold crown
(`#C9A438`) on a navy rounded square (`#0F1B33`), drawn from the same crown
shape used in the header and hero of `index.html`.

- Linked with `<link rel="icon" href="/favicon.svg" type="image/svg+xml">` in
  `index.html`, `about.html`, `leadership.html`, `marriage-counselling.html`,
  `testimonies.html`, `contact.html`, and in `PAGE_HEAD` in
  `scripts/build-blog.js` (so all generated blog pages get it).
- Chrome, Edge and Firefox use SVG favicons. Older Safari and iOS home-screen
  shortcuts need a PNG (`apple-touch-icon`), which has not been added.
- Not added to `/admin/index.html`, so the CMS tab keeps the default icon.
- Browsers cache favicons heavily; hard-refresh or use a private window to
  check a change.

## Rolling back

`git revert` the relevant commit. If only Decap misbehaves, pin
`decap-cms@3.16.3` (core 3.19.1, lenient check). That version was not tested
as the last known-good, only identified as the release before 3.17.0.

## Upgrading Decap in future

Decap is pinned on purpose. Do not go back to `^3.0.0`.
1. Change the version in `admin/index.html`.
2. Test: sign in, sign in again in a new tab from a fresh link, edit an
   existing post, create a new post, upload an image, delete a test post.
3. Deploy.

The backend depends on Decap internals (`authComponent`, `restoreUser`,
`logout`, `entryExist` error handling, and Decap calling `logout()` when a
restore fails), so minor releases can break it.

## Security notes

- Session token in `sessionStorage` is readable by any script on the page.
  It expires with the tab and the Gateway session.
- Decap loads from unpkg with full page access. The version is pinned, but a
  compromised exact version would still run. Consider adding a Subresource
  Integrity `integrity=` hash to the script tag (must be recomputed on every
  Decap bump).
- Confirm the Gateway's server-side session lifetime (earlier analysis said
  7 days) is what you want for editors on shared phones. Not verified here.

## Other items noted, not acted on

- The Gateway repo's `CREDENTIALS.md` was not opened. It is not in
  `.gitignore`. Confirm it holds no real secrets and is not committed.
- When pasting a post body, a stray timestamp line was seen at the top of a
  draft. Check drafts before publishing.
