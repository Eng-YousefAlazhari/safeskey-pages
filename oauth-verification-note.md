# OAuth Verification Note — SafeKey (Google Drive appDataFolder)

This document is ready to copy/paste into the Google OAuth verification form (adapt as needed).

---

## App information
- **App name:** SafeKey
- **Developer:** Yousef Al Azhari (يوسف الأزهري)
- **Contact email:** yousefyaqubalazhari@gmail.com
- **App type:** Password manager (offline-first, local vault)
- **Privacy policy URL:** (add your GitHub Pages privacy-policy URL here)
- **Home page URL:** (add your GitHub Pages home page URL here)

## Scope requested
- `https://www.googleapis.com/auth/drive.appdata` (Google Drive `appDataFolder`)

## Why this scope is needed
SafeKey offers an optional encrypted cloud backup feature. The app needs the `drive.appdata` scope to:
1. Upload an encrypted backup file created by the user to their own Google Drive `appDataFolder`.
2. List existing SafeKey backup files in that `appDataFolder` so the user can choose one.
3. Download a selected backup file so the user can restore it inside the app.
4. Delete a backup file from `appDataFolder` when the user requests deletion.

The app does **not** need access to the user's other Drive files or folders. `appDataFolder` is used because it is an app-specific hidden storage area suitable for app backup data.

## Data accessed / used
- **Google account basic identity** (account ID / email address) via Google Sign-In: shown in the app to identify the connected account and to manage the session.
- **OAuth access token**: used only to call Google Drive API for the appDataFolder backup operations listed above.
- **Backup file (`.enc`)**: an encrypted backup blob stored in the user's own appDataFolder. The app reads/writes it only when the user explicitly requests list/upload/restore/delete.

The app does **not** read, modify, or delete any other Google Drive files.

## Data protection
- Vault/backup data is encrypted locally before upload (zero-knowledge design).
- The master password and recovery key are never sent to us and are not stored by us.
- We do not operate a backend server that receives vault contents or backup plaintext.
- We do not sell user data and do not use advertising/tracking SDKs.
- Users can sign out, delete cloud backups in-app, and revoke SafeKey access from their Google Account permissions.

## User-facing flow (for demo video)
1. User opens SafeKey Backup screen and taps "Show Drive backups" or "Back up to Drive".
2. Google account picker / consent screen appears (user-initiated only).
3. User consents; the app lists/uploads/restores only SafeKey `.enc` backups in appDataFolder.
4. User can sign out or delete cloud backups from the same screen.

## Arabic summary (ملخص عربي)
يطلب SafeKey نطاق `drive.appdata` فقط لتمكين النسخ الاحتياطي الاختياري المشفّر إلى مجلد appDataFolder (مساحة مخفية خاصة بالتطبيق في Google Drive الخاص بالمستخدم). يستخدم التطبيق الإذن لرفع/عرض/تنزيل/حذف ملفات النسخ الاحتياطي `.enc` التي يطلبها المستخدم فقط، ولا يصل إلى أي ملفات أخرى في Drive. النسخة مشفّرة محليًا (zero-knowledge) ولا نملك كلمة المرور الرئيسية ولا مفتاح الاستعادة.
