# MONO.WALL — Android APK + OTA Wallpaper Drops

Everything you need to compile your real Android `.apk` in the cloud (100% free via GitHub Actions — zero Android Studio required) and push up to 100+ new wallpapers over-the-air without forcing users to reinstall the APK.

## 1. Build Your APK in 3 Minutes (Cloud Build)
1. Create a new public GitHub repository (e.g., `monowall-app`).
2. Upload all files from this ZIP (make sure `.github/workflows/build-apk.yml` is included).
3. Open `www/index.html`, find `REMOTE_CATALOG_URL` near the top of `<script>`, and set it to:
   ```js
   const REMOTE_CATALOG_URL = 'https://cdn.jsdelivr.net/gh/YOUR_GITHUB_USERNAME/monowall-app@main/catalog/wallpapers.json';
   ```
4. Commit & push to `main`.
5. Open the **Actions** tab on GitHub → click **Build MONO.WALL Android APK** → download **MONO-WALL-APK** and install `app-debug.apk` on your Android phone or tablet!

## 2. How to Add 100+ New Wallpapers Over Time (No APK Reinstall!)
Whenever you want to release a new wallpaper drop:
1. Open `catalog/wallpapers.json` on GitHub.
2. Increment `"catalog_version"` (e.g., `"1.2"` → `"1.3"`).
3. Add new wallpaper entries to the top of `"wallpapers"` with `"isNew": true` and a fresh `"seed"`, `"palette"`, and `"name"`.
4. Commit! Every installed app fetches the updated JSON on launch and immediately unlocks the new wallpapers for Android, Tablet, and Windows.

## 3. Optional Push Notifications (Firebase FCM — Free Spark Plan)
1. Create a free Firebase project → Add Android app (`com.monowall.app`) → download `google-services.json` into `android/app/`.
2. The `@capacitor/push-notifications` plugin is already pre-configured in `package.json` and `capacitor.config.json`.
3. Whenever you push a new batch to `catalog/wallpapers.json`, send a 1-click notification from the Firebase Messaging console ("New minimal wallpapers just dropped!").
