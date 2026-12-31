# GithubFilesUploader (UnrestrictedPicker)

A jailbreak tweak for iOS 15+ (Dopamine rootless and roothide) that removes file-type restrictions from the system document picker, adds a hidden-file browser, and uploads files and folders straight to a GitHub repository through the GitHub API. Useful when working from an iPhone, where Safari and the Files app hide dotfiles such as `.github/workflows`.

Package name: `com.custom.unrestrictedpicker` · Version: 4.1.1

## Features

- **Unrestricted pickers:** hooks the document picker and DocumentManager configuration so every file type can be selected, with multi-selection.
- **Hidden files browser:** a built-in browser that shows dotfiles and hidden folders (including `.github/workflows/main.yml`), with toggles to show or hide junk files.
- **Folder handling:** pick a whole folder and choose to upload it directly to GitHub, zip it (keeping hidden files such as `.github`), upload all files inside it, or pass the original folder through.
- **Direct GitHub upload (Git Data API):** uploads single files, multiple files, folders or mixed selections as **one commit**, preserving relative paths such as `.github/workflows`.
  - Custom repository sub-path and commit message.
  - Initializes an empty repository automatically.
  - Verifies each uploaded blob with SHA-1 and rejects mismatches.
  - Retries on GitHub rate limits and warns when workflow files need the **Workflows** permission.
  - 25 MB per-file safety limit for API uploads.
- **Token storage in the Keychain:** the personal access token is stored as a Keychain generic password and can be cleared from the upload screen.
- **Share Sheet action:** an "Upload via UnrestrictedPicker" activity for the Files app and other apps.
- **Floating mode banner:** a draggable banner to switch between file, folder, hidden-file and GitHub modes.
- **Safe copies:** checks free space and file sizes while staging files, and cleans temporary files when done.

The tweak loads in the processes listed in `UnrestrictedPicker.plist`: UIKit, DocumentManager, the Files app, local and iCloud file providers, Safari and SafariViewService.

## Build

```bash
export THEOS=~/theos
make package FINALPACKAGE=1 THEOS_PACKAGE_SCHEME=rootless   # Dopamine rootless
make package FINALPACKAGE=1 THEOS_PACKAGE_SCHEME=roothide   # Dopamine roothide
```

The GitHub Actions workflow builds the package on Ubuntu. Prebuilt packages are attached to the [Releases](https://github.com/DOO2H/GithubFilesUploader/releases):

- `UnrestrictedPicker_4.1.1_roothide.deb` for Dopamine roothide
- `UnrestrictedPicker_4.1.1_rootless.deb` for Dopamine rootless

## Install

1. Download the `.deb` that matches your jailbreak.
2. Open it in **Sileo** and install.
3. Respring.

## Use

1. Create a GitHub personal access token with **Contents: Read and write** (plus **Workflows: Read and write** if you upload `.github/workflows` files).
2. In any app, open a document picker, or select files in the Files app and use the Share Sheet action.
3. Choose the file, folder, hidden-file or GitHub mode from the banner or chooser.
4. For GitHub uploads, paste the repository (`owner/repo`), branch, optional sub-path, commit message and token, then tap **Start upload**.

## Files

- `Tweak.x`: hooks, browser, Share Sheet activity and GitHub uploader.
- `UnrestrictedPicker.plist`: injection filter.
- `Makefile`, `control`: Theos build and package metadata.

---

<div dir="rtl">

# GithubFilesUploader (UnrestrictedPicker) (بالعربية)

تويك جلبريك لنظام iOS 15 فأحدث (Dopamine rootless وroothide) يزيل قيود أنواع الملفات من منتقي المستندات في النظام، ويضيف متصفحاً للملفات المخفية، ويرفع الملفات والمجلدات مباشرة إلى مستودع GitHub عبر GitHub API. مفيد عند العمل من الآيفون، حيث يخفي Safari وتطبيق الملفات الملفات التي تبدأ بنقطة مثل `.github/workflows`.

## المميزات

- **منتقي بدون قيود:** يسمح باختيار كل أنواع الملفات مع التحديد المتعدد.
- **متصفح الملفات المخفية:** يعرض الملفات والمجلدات المخفية بما فيها `.github/workflows`.
- **التعامل مع المجلدات:** رفع المجلد مباشرة إلى GitHub، أو ضغطه كـ ZIP مع الحفاظ على الملفات المخفية، أو رفع كل الملفات بداخله.
- **رفع مباشر إلى GitHub (Git Data API):** يرفع الملفات والمجلدات في **Commit واحد** مع الحفاظ على المسارات النسبية، ويهيّئ المستودع الفارغ تلقائياً، ويتحقق من سلامة كل ملف ببصمة SHA-1، ويعيد المحاولة عند حدود الطلبات.
- **حفظ التوكن في Keychain.**
- **خيار في قائمة المشاركة** لتطبيق الملفات والتطبيقات الأخرى.
- **شريط عائم** للتبديل بين أوضاع الملفات والمجلدات والملفات المخفية وGitHub.
- **نسخ آمن** مع فحص المساحة والأحجام وتنظيف الملفات المؤقتة.

## البناء

```bash
make package FINALPACKAGE=1 THEOS_PACKAGE_SCHEME=rootless
make package FINALPACKAGE=1 THEOS_PACKAGE_SCHEME=roothide
```

الحزم الجاهزة في صفحة [Releases](https://github.com/DOO2H/GithubFilesUploader/releases):
- `UnrestrictedPicker_4.1.1_roothide.deb` لـ Dopamine roothide
- `UnrestrictedPicker_4.1.1_rootless.deb` لـ Dopamine rootless

## التثبيت

1. حمّل ملف `.deb` المناسب لجهازك.
2. افتحه في **Sileo** وثبّته.
3. أعد تشغيل SpringBoard (Respring).

## الاستخدام

1. أنشئ GitHub Personal Access Token بصلاحية **Contents: Read and write** (ومعها **Workflows** إذا كنت سترفع ملفات `.github/workflows`).
2. افتح منتقي الملفات في أي تطبيق، أو حدّد ملفات في تطبيق الملفات واستخدم خيار المشاركة.
3. اختر الوضع المناسب، ثم أدخل المستودع والفرع والرسالة والتوكن واضغط **بدء الرفع إلى GitHub**.

</div>
