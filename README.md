# Poolsuite Last.fm Scrobbler

A Firefox extension that scrobbles tracks played on [Poolsuite.net](https://poolsuite.net) to your Last.fm profile. A free Last.fm account is enough.

It reads the current track from the Poolsuite page, sends a "Now Playing" update right away, and scrobbles the track once you've listened for 30 seconds.

## Running locally

The extension isn't published to the Firefox Add-ons site yet.

Temporary install:

1. Open `about:debugging` in Firefox and choose **This Firefox**.
2. Click **Load Temporary Add-on...** and select `manifest.json`.

It stays loaded until Firefox restarts.

With [web-ext](https://github.com/mozilla/web-ext), which reloads on changes:

```bash
npx web-ext run
```

To keep it installed across restarts, use Firefox Developer Edition or Nightly, set `xpinstall.signatures.required` to `false` in `about:config`, package the extension (`npx web-ext build`) and install the resulting `.zip` as an add-on file.

## Logging in

1. Open the extension's options page and click **Login with Last.fm**.
2. Authorize the extension on the Last.fm page that opens.
3. Go back to the options page and click **Complete Login**.
4. Play something on Poolsuite.net.

## API credentials

The extension uses [Web Scrobbler](https://github.com/web-scrobbler/web-scrobbler)'s public API key and shared secret, so no setup is needed. If you'd rather use your own, see [GET_API_CREDENTIALS.md](GET_API_CREDENTIALS.md). Security and privacy details are in [SECURITY.md](SECURITY.md).

## Debugging

There are two standalone pages for checking the Last.fm signing and auth flow by hand: `test-signature.html` and `test-oauth.html`. Open them in a browser. Extension logs appear in the background page console (`about:debugging`, **Inspect**) and in the Poolsuite tab's console.

## License

MIT. See [LICENSE](LICENSE).
