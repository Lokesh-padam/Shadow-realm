# Shadow Realm — Android APK Build Guide

This folder contains everything needed to wrap the Shadow Realm game into a real, installable Android APK using **Capacitor** (the standard way to ship an HTML5 game as a native app).

## What you need on your computer (one-time setup)

1. **Node.js** (v18+) — https://nodejs.org
2. **Android Studio** — https://developer.android.com/studio
   - During setup, let it install the Android SDK + an emulator (or just plug in your phone via USB with Developer Mode + USB Debugging on).

## Build steps

Open a terminal in this folder and run:

```bash
# 1. Install dependencies
npm install

# 2. Add the Android platform
npx cap add android

# 3. Copy the game files into the native project
npx cap sync android

# 4. Open in Android Studio
npx cap open android
```

Android Studio will open the project. Then:

- Click **Build → Build Bundle(s) / APK(s) → Build APK(s)**
- Wait for the build to finish (first build takes a few minutes)
- Click **locate** in the notification to find your APK at:
  `android/app/build/outputs/apk/debug/app-debug.apk`

Copy that `.apk` file to your phone (via USB, email, Google Drive, etc.) and tap it to install. You'll need to allow "Install from unknown sources" the first time.

## Building from command line instead (no Android Studio UI)

If you only need the SDK (not the full IDE):

```bash
cd android
./gradlew assembleDebug
```

APK lands in the same `app/build/outputs/apk/debug/` folder.

## App icon

A starter icon is in `icon-source/icon-512.png`. To apply it properly across all densities:
1. In Android Studio: right-click `app` → **New → Image Asset**
2. Choose **Launcher Icons (Adaptive and Legacy)**
3. Pick `icon-source/icon-512.png` as the foreground image
4. Finish — it generates all required mipmap sizes automatically

## Publishing to the Play Store (optional, later)

The debug APK above works fine for installing on your own device or sharing directly. To publish on the Play Store you'd need to:
1. Generate a signed release build (Build → Generate Signed Bundle/APK)
2. Create a Google Play Developer account ($25 one-time fee)
3. Upload the signed `.aab` bundle through the Play Console

## What's already configured for mobile

- Fullscreen, no browser chrome
- Touch controls (on-screen left/right/jump buttons)
- Pinch-zoom and double-tap-zoom disabled
- Auto-scales to fit any phone screen size
- App ID: `com.shadowrealm.game`
- App name: `Shadow Realm`

## Notes

- The game's background music uses the Web Audio API, which works fine inside the Capacitor WebView — no extra plugin needed.
- If gradle build fails on first try, run `npx cap sync android` again and retry — this is usually a one-time SDK license acceptance issue (Android Studio will prompt you).
