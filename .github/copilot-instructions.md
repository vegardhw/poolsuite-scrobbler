# Copilot Instructions

Firefox WebExtension (Manifest V2, plain JavaScript, no bundler, no `package.json`) that scrobbles tracks from poolsuite.net to Last.fm.

## Build, test, lint

There is no build step, linter, or automated test suite.

- Run locally: `npx web-ext run` (auto-reloads), or load `manifest.json` via `about:debugging` → "Load Temporary Add-on".
- Manual checks: `test-signature.html` (Last.fm MD5 signature) and `test-oauth.html` are standalone pages opened in a browser.

## Architecture

Three isolated contexts that communicate only through `browser.runtime.sendMessage`:

- `content.js` (injected on `*://*.poolsuite.net/*`): `PoolsuiteScrobbler` polls the DOM every 2s, scraping `h3` (track, often `"Artist - Title"`) and `h2` (SoundCloud username, used as fallback artist). Tracks are identified by `artist-title`. It sends `nowPlaying` immediately and `scrobble` after the 30s listening threshold.
- `background.js` (non-persistent event page): handles the message `action`s `scrobble`, `nowPlaying`/`updateNowPlaying`, `startLogin`, `completeLogin`, `logout`, `getLoginStatus`. It talks to the Last.fm API, signs requests (sorted params concatenated + shared secret, MD5, excluding `format`/`callback`), and stores the session. The MD5 is a hand-written implementation inside the class, because no libraries are used.
- `options.html` / `options.js`: login UI; sends the actions above to the background. Login is Last.fm's token flow in two steps: `startLogin` (get token, open auth page) then `completeLogin` (exchange token for a session).

Auth state lives in `browser.storage.local` (`lastfm_temp_token`, plus session/username keys set in `completeUserLogin`). Handlers return `{ success, result | error }`; keep that shape when adding actions.

The API key and shared secret are Web Scrobbler's public credentials (see `GET_API_CREDENTIALS.md`, `SECURITY.md`); don't add other secrets.

## Conventions

- Logging is verbose and prefixed with `[Poolsuite Scrobbler]`, `[Background]`, or `[Signature]`; follow the prefix style.
- Files carry JSDoc headers (`@author VHW`, MIT), and classes/methods are documented with JSDoc.
- Track parsing deliberately falls back to using the H3 text as both artist and title to avoid Last.fm's "Unknown Artist" rejection; preserve that when changing `extractTrackInfo`.
