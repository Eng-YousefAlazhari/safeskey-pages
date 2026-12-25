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

**[Download SafeKey v0.1.0 (Android release, ZIP)](https://github.com/Eng-YousefAlazhari/safeskey-pages/releases/download/v0.1.0/SafeKey-0.1.0-android-release.zip)** — 41.5 MB

The ZIP contains the official release APKs split by CPU architecture plus a short install guide:

- `SafeKey-0.1.0-arm64-v8a.apk` — most modern Android phones (64-bit ARM, recommended)
- `SafeKey-0.1.0-armeabi-v7a.apk` — older 32-bit ARM devices
- `SafeKey-0.1.0-x86_64.apk` — 64-bit x86 devices / emulators

Install **only one** APK matching your device. SHA-256 checksums are included inside the ZIP so you can verify the files before installing.

## How it protects your data

- The master password and raw encryption key are never written to plain storage or logs.
- Vault records are kept in an encrypted local database; secrets are stored through the platform secure storage.
- Backups are encrypted on-device before upload (`.enc`), using the `drive.appdata` scope only — the app cannot access your other Google Drive files.
- You can use SafeKey without ever connecting Google Drive.

## Links

- [Home page](./index.md)
- [Privacy Policy](./privacy-policy.md)
- [OAuth Verification Note](./oauth-verification-note.md)
- [Download SafeKey v0.1.0 (ZIP) from GitHub Releases](https://github.com/Eng-YousefAlazhari/safeskey-pages/releases/download/v0.1.0/SafeKey-0.1.0-android-release.zip)

## Contact

**Developer:** Yousef Al Azhari (يوسف الأزهري)  
**Email:** yousefyaqubalazhari@gmail.com
