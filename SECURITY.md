# Security

## API credentials

The API key and shared secret in `background.js` are Web Scrobbler's public credentials. The secret is only used to sign requests to Last.fm. It doesn't grant access to any account: that requires a session key, which the user grants by authorizing the extension on last.fm. See [GET_API_CREDENTIALS.md](GET_API_CREDENTIALS.md) to use your own.

## Stored data

Kept in the browser's extension storage (`storage.local`):

- the Last.fm session key
- the Last.fm username
- a temporary auth token during login

The extension never sees your Last.fm password.

## Privacy

Requests go only to `ws.audioscrobbler.com` and `www.last.fm`. The content script runs only on `poolsuite.net`. Track names and artists are sent to Last.fm for scrobbling. Nothing else is collected or sent anywhere.

## Permissions

- `storage`: save the session
- `https://ws.audioscrobbler.com/*`: Last.fm API calls
- `https://www.last.fm/*`: Last.fm authorization

## Reporting issues

Please report vulnerabilities by emailing the maintainer rather than opening a public issue.
