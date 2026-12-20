# Bridal Bloom — Android APK Project

This ready-to-build Capacitor project wraps your **Bridal Bloom** webpage into a native Android `.apk` file with offline storage and custom launcher icons.

## Option 1: Build APK automatically in the cloud (no Android Studio needed)
1. Unzip this folder.
2. Create a new repository on GitHub and upload all files (including `.github/workflows/build-apk.yml`).
3. Open the **Actions** tab on GitHub and wait ~2 minutes for **Build Bridal Bloom APK** to finish.
4. Click the completed run and download **bridal-bloom-debug-apk** to get `app-debug.apk`.
5. Transfer `app-debug.apk` to your Android phone and tap to install.

## Option 2: Build locally with Android Studio
1. Install Node.js 20+ and Android Studio.
2. Run:
   ```bash
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
   ```
3. In Android Studio, click **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
