# Last.fm API credentials

The extension ships with Web Scrobbler's public API key and shared secret (set in the `config` object in `background.js`), and works without any setup.

## Using your own key

Registering your own application gives you separate usage stats and means you don't depend on Web Scrobbler's key. Last.fm's API terms limit keys to personal, non-commercial use unless you get their consent.

1. Create an application at https://www.last.fm/api/account/create. Name and description are free text; leave the callback URL empty.
2. Copy the API key and shared secret.
3. In `background.js`, replace `apiKey` and `sharedSecret` in `this.config`.
4. Reload the extension and log in again.

If you publish your own build, don't commit a private shared secret to a public repository.
