# POS App — Ready-to-Build Android APK & iOS IPA Repo

## How to Build on GitHub (No Local Flutter Required)
1. **Delete `.github/workflows/dart.yml`** from your GitHub repository if it exists.
2. **Extract this ZIP** on your PC. (On Windows, turn on **View -> Show -> Hidden items** in File Explorer so you can see `.github`.)
3. **Upload ALL extracted files and folders** directly to the **root** of your GitHub repository (`pubspec.yaml` must be at the top level, NOT inside a subfolder).
4. Open the **Actions** tab on GitHub:
   - **Build Flutter Android APK** -> download **app-release-apk** from **Artifacts**.
   - **Build Flutter iOS IPA** -> download **app-unsigned-ipa** from **Artifacts**.

## Customizing Your App
- **Replace App Icon:** Replace `assets/icon/app_icon.png` with your own 1024x1024 PNG logo (keep the same filename).
- **Replace App UI:** Edit `lib/main.dart` with your full POS screens (keep `SyncService.instance.startAutoSync()` and `const SyncStatusDot()`).
