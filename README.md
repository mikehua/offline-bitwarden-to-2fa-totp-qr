# Offline Bitwarden to 2FA TOTP QR

A zero-storage, zero-backend, single-file offline web application (`index.html`) that extracts TOTP 2FA tokens from an unencrypted Bitwarden JSON export strictly in memory and renders scannable QR codes onto `<canvas>` elements for Google Authenticator, Authy, and other standard TOTP apps.

**Live site:** [mikehua.github.io/offline-bitwarden-to-2fa-totp-qr](https://mikehua.github.io/offline-bitwarden-to-2fa-totp-qr/)  
**Air-gapped / offline use:** Download [`index.html`](index.html) and open it directly in your browser (`file://`).

## Usage

1. Export your Bitwarden vault as an **unencrypted `.json`** file in a secure, isolated environment.
2. Open [`index.html`](index.html) directly in a browser (`file://...`) — no server, build step, or internet connection required.
3. Drag and drop (or select) the `.json` file.
4. Scan each QR code using Google Authenticator or another standard TOTP app, marking cards **Done** as you go (tracked strictly in memory for the current session).
5. When finished, click **Wipe & Clear**, close the browser tab, and **securely delete the unencrypted Bitwarden JSON export** from disk (and empty your OS trash/recycle bin).

## Verifying Offline / Zero Network Activity

1. Check the `<meta http-equiv="Content-Security-Policy">` tag at the top of `index.html`:
   `default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src data: blob:; form-action 'none'; base-uri 'none';`
   Any accidental network request, external script, font, or form submission is blocked by the browser.
2. Open **Browser DevTools &rarr; Network** before loading your export, or disconnect your machine from Wi-Fi/Ethernet. Confirm zero network requests are made.
3. Search `index.html` to verify there are no persistence APIs (`localStorage`, `sessionStorage`, `indexedDB`, `cookie`, `serviceWorker`), no `fetch`/`XMLHttpRequest`, and no `console.*` logging.

## Security Reminder

Unencrypted Bitwarden JSON exports contain all vault secrets in plaintext. Only create one on a trusted or air-gapped device, keep it out of cloud-synced folders, and permanently delete it immediately after migrating your 2FA tokens.

## Phase 2 Extension Boundary (Optional)

Inside `index.html`, `BatchMigrationExtension` defines a clean module boundary (`schemePrefix: 'otpauth-migration://offline?data='`) where Google Authenticator protobuf batch export encoding can be plugged in later without changing the Bitwarden parser or canvas QR renderer (`renderQrToCanvas`).
