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
- When there is no usable session the backend shows one full-page panel with
  a "Sign in" button (titles: "Sign in to edit this site", "You're signed
  out", "Your session has ended", "Can't reach the editing service", "Editing
  is paused for this account"). These panels come from `PANEL_COPY` in
  `nexus-gateway-backend.js`, not from Decap or the Gateway.

## Incident: new posts failed to publish (Nov 2026)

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

**Roll back:** `git revert` the commit. If only Decap misbehaves, pin
`decap-cms@3.16.3` (core 3.19.1, lenient check). That version was not tested
as the last known-good, only identified as the release before 3.17.0.

## Upgrading Decap in future

Decap is pinned on purpose. Do not go back to `^3.0.0`.
1. Change the version in `admin/index.html`.
2. Test: sign in, edit an existing post, create a new post, upload an image,
   delete a test post.
3. Deploy.

The backend depends on Decap internals (`authComponent`, `restoreUser`,
`logout`, `entryExist` error handling), so minor releases can break it.
Also check the sign-in flow, since the "signed out" panel is triggered by
Decap calling `logout()`.

## Open issue: "You're signed out" after a magic link

Reported on a phone: clicking the magic link lands on a "You're signed out"
screen. Signing in worked from a laptop and worked once on the phone, then
failed on a later attempt. **Not diagnosed and not fixed by the changes
above.**

Facts gathered so far:
- That screen is `PANEL_COPY.signedout` in `nexus-gateway-backend.js`. It is
  shown only by the backend's `logout()` method. So something called
  `logout()` right after landing. (An earlier investigation worked from a
  local checkout that pre-dated the 7 Oct refactor and wrongly concluded the
  screen did not exist in the site code.)
- Working theory, **unproven**: Decap 3.17+ (core 3.20+) changed its startup
  path so that it calls `logout()` in a case the 7 Oct code did not expect,
  for example when `restoreUser()` rejects on a fresh load. The handoff token
  may be spent by then.
- Handoff tokens are single use and expire after about 60 seconds, so a
  reload, double tap or slow load on mobile data also lands the editor on a
  panel.

How to find the caller: temporarily add `console.trace("logout called")` as
the first line of `NexusGatewayBackend.prototype.logout`, reproduce on the
phone or a laptop (with a fresh link, in a normal browser tab), and read the
stack trace in DevTools. Remove the line afterwards. Also compare behaviour
with Decap pinned to `3.16.3`.

Other checks:
1. Test in an incognito tab with a fresh link.
2. Open the link in Chrome itself, not from inside WhatsApp, Gmail or
   Instagram.
3. Run `npx wrangler tail` in the Gateway repo while clicking a fresh link and
   watch `POST /api/auth/login`, `/api/auth/post-login` and
   `/api/cms/<clientId>/handoff-exchange`. No exchange request means the
   browser never got that far. 401 means the token expired or was reused. 200
   means a session was made and the browser dropped it afterwards.

## Other items noted, not acted on

- The Gateway repo's `CREDENTIALS.md` was not opened. It is not in
  `.gitignore`. Confirm it holds no real secrets and is not committed.
- When pasting a post body, a stray timestamp line was seen at the top of a
  draft. Check drafts before publishing.
