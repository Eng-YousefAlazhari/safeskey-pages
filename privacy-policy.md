# سياسة الخصوصية — SafeKey
# Privacy Policy — SafeKey

**آخر تحديث / Last updated:** 2026-12-17  
**التطبيق / App:** SafeKey  
**المطوّر / Developer:** يوسف الأزهري (Yousef Al Azhari)  
**التواصل / Contact:** yousefyaqubalazhari@gmail.com

---

## 1) نظرة عامة / Overview

**عربي:** SafeKey تطبيق لإدارة كلمات المرور يعمل على جهازك (أوفلاين أولًا). هدفه حفظ بيانات خزنتك محليًا بشكل آمن، مع خيار اختياري لنسخ احتياطي مشفّر إلى Google Drive.

**English:** SafeKey is a password manager app that works on your device (offline-first). It is designed to keep your vault data stored locally and securely, with an optional encrypted backup to Google Drive.

---

## 2) البيانات التي نتعامل معها / Data We Handle

### أ) بيانات الخزنة المحلية / Local vault data
**عربي:** كلمات المرور والعناصر التي تحفظها داخل الخزنة تُخزَّن محليًا على جهازك. لا نملك خادمًا يستقبل محتوى خزنتك، ولا ننسخ محتواها إلى خوادمنا.

**English:** Passwords and items you save in the vault are stored locally on your device. We do not operate a server that receives your vault contents, and we do not copy your vault contents to our servers.

### ب) بيانات ربط Google Drive (اختيارية) / Google Drive connection data (optional)
**عربي:** إذا اخترت أنت ربط Google Drive للنسخ الاحتياطي، يستخدم التطبيق تسجيل الدخول بحساب Google للحصول على معلومات الحساب الأساسية (مثل معرّف الحساب/البريد الإلكتروني) ورمز/إذن وصول (access token) لتمكين ميزة النسخ الاحتياطي. يُستخدم هذا فقط لتنفيذ العملية التي طلبتها (عرض النسخ، رفع نسخة، استعادة نسخة).

**English:** If you choose to connect Google Drive for backup, the app uses Google Sign-In to obtain basic account information (such as account ID/email) and an access token/permission to enable backup. This is used only to perform the action you request (list backups, upload a backup, restore a backup).

### ج) ما لا نجمعه / What we do not collect
**عربي:** لا نبيع بياناتك، ولا نعرض إعلانات، ولا نضمّن حزم تتبّع إعلاني داخل التطبيق. لا نجمع محتوى خزنتك على خادم تابع لنا.

**English:** We do not sell your data, do not show ads, and do not include advertising tracking SDKs in the app. We do not collect your vault contents on a server owned by us.

---

## 3) نطاق Google Drive المستخدم / Google Drive Scope Used

**عربي:** يستخدم SafeKey نطاق Google Drive التالي فقط:
- `https://www.googleapis.com/auth/drive.appdata`

هذا النطاق يسمح للتطبيق بالوصول إلى **مجلد appDataFolder** (مساحة مخفية خاصة بالتطبيق داخل Google Drive الخاص بك) فقط. لا يطلب التطبيق الوصول إلى بقية ملفاتك أو مجلداتك في Google Drive.

**English:** SafeKey uses only this Google Drive scope:
- `https://www.googleapis.com/auth/drive.appdata`

This scope allows the app to access only the **appDataFolder** (a hidden, app-specific space in your own Google Drive). The app does not request access to your other Google Drive files or folders.

---

## 4) النسخ الاحتياطي والتشفير / Backup and Encryption

**عربي:** ملف النسخة الاحتياطي يُحفظ بصيغة `.enc` مشفّرة. يعتمد SafeKey على تصميم تشفير بمعمارية zero-knowledge: يتم تشفير النسخة محليًا قبل رفعها، ولا نملك كلمة مرورك الرئيسية ولا مفتاح الاستعادة، ولا يمكننا قراءة محتوى النسخة أو خزنتك.

**English:** The backup is saved as an encrypted `.enc` file. SafeKey uses a zero-knowledge encryption design: the backup is encrypted locally before upload, and we do not have your master password or recovery key, so we cannot read your backup or vault contents.

> ملاحظة / Note: حماية بياناتك تعتمد أيضًا على قوة كلمة المرور الرئيسية وحفظ مفتاح الاستعادة في مكان آمن. / Your protection also depends on using a strong master password and keeping your recovery key safe.

---

## 5) مشاركة البيانات / Data Sharing

**عربي:** لا نشارك بياناتك الشخصية أو محتوى خزنتك مع أطراف ثالثة لأغراض تسويقية. عند استخدام Google Drive، تتم العملية مع خدمات Google وفق سياسات Google الخاصة بحسابك.

**English:** We do not share your personal data or vault contents with third parties for marketing purposes. When you use Google Drive, the operation is performed with Google services under Google's own policies for your account.

---

## 6) خياراتك والتحكم / Your Choices and Controls

**عربي:** يمكنك في أي وقت:
- عدم ربط Google Drive واستخدام التطبيق محليًا فقط.
- تسجيل الخروج من حساب Google داخل التطبيق.
- حذف النسخ الاحتياطية السحابية من داخل التطبيق.
- حذف بيانات التطبيق من جهازك.
- إلغاء وصول SafeKey من إعدادات حساب Google (أذونات الأمان/التطبيقات المتصلة).

**English:** You can at any time:
- Not connect Google Drive and use the app locally only.
- Sign out of Google inside the app.
- Delete cloud backups from inside the app.
- Delete the app data from your device.
- Revoke SafeKey access from your Google Account settings (Security / connected apps permissions).

---

## 7) الأطفال / Children

**عربي:** التطبيق غير موجّه للأطفال دون السن القانوني المناسب، ولا نستهدف جمع بيانات الأطفال.

**English:** The app is not directed to children under the applicable legal age, and we do not target collecting children's data.

---

## 8) التغييرات على هذه السياسة / Changes to This Policy

**عربي:** قد نحدّث هذه السياسة عند تغيير سلوك التطبيق. سنعدّل تاريخ "آخر تحديث" أعلى هذه الصفحة.

**English:** We may update this policy when the app behavior changes. We will update the "Last updated" date at the top of this page.

---

## 9) التواصل / Contact

**المطوّر / Developer:** يوسف الأزهري (Yousef Al Azhari)  
**البريد الإلكتروني / Email:** yousefyaqubalazhari@gmail.com
