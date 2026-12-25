# SafeKey

**SafeKey** is a simple, secure, offline-first password manager developed by Yousef Al Azhari.

Your vault stays on your device, encrypted locally. SafeKey is built with a **zero-knowledge** design: your master password and recovery key never leave your device, and we cannot read your passwords or backups. Cloud backup to Google Drive is completely optional.

## Features

- **Offline-first local vault** — passwords and sensitive items are stored encrypted on your device.
- **Secure lock** with master password and automatic lock when you leave the app.
- **Biometric unlock** (fingerprint / face, when supported by your device).
- **Recovery key** to reset your master password without exposing your vault.
- **Password generator** with configurable length and strength.
- **Vault search** with field filters (app name, website/URL, username, email, folder, note) and partial matching.
- **Encrypted cloud backup** to Google Drive (`appDataFolder`) and restore, with an optional `.enc` file backup.
- **Arabic & English** interfaces, full RTL/LTR support, and Light/Dark themes.
- **No ads, no analytics or advertising trackers, no data selling.**

## Download (Android)

**[Download SafeKey v0.1.0 — arm64-v8a APK (recommended)](https://github.com/Eng-YousefAlazhari/safeskey-pages/releases/download/v0.1.0/SafeKey-0.1.0-arm64-v8a.apk)** — 24.3 MB

This is the right build for **most modern Android phones** (64-bit ARM). Download the APK directly and open it to install — no ZIP extraction needed.

Other builds (only if your device needs them):

- [SafeKey-0.1.0-armeabi-v7a.apk](https://github.com/Eng-YousefAlazhari/safeskey-pages/releases/download/v0.1.0/SafeKey-0.1.0-armeabi-v7a.apk) — very old 32-bit ARM devices
- [SafeKey-0.1.0-x86_64.apk](https://github.com/Eng-YousefAlazhari/safeskey-pages/releases/download/v0.1.0/SafeKey-0.1.0-x86_64.apk) — 64-bit x86 devices / emulators

Install **only one** APK. If Android shows an install conflict, uninstall the previous SafeKey version first — **make an encrypted backup before uninstalling**, because local vault data is removed with the app.

## How it protects your data

- The master password and raw encryption key are never written to plain storage or logs.
- Vault records are kept in an encrypted local database; secrets are stored through the platform secure storage.
- Backups are encrypted on-device before upload (`.enc`), using the `drive.appdata` scope only — the app cannot access your other Google Drive files.
- You can use SafeKey without ever connecting Google Drive.

## Links

- [Home page](./index.md)
- [Privacy Policy](./privacy-policy.md)
- [OAuth Verification Note](./oauth-verification-note.md)
- [Download SafeKey v0.1.0 (arm64-v8a APK) from GitHub Releases](https://github.com/Eng-YousefAlazhari/safeskey-pages/releases/download/v0.1.0/SafeKey-0.1.0-arm64-v8a.apk)

## Contact

**Developer:** Yousef Al Azhari (يوسف الأزهري)  
**Email:** yousefyaqubalazhari@gmail.com
