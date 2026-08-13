# Raccoon Flap — Android app project

This turns the Raccoon Flap game into a real installable Android app
using Capacitor. Everything is already written for you — you just need
to run a few commands on your own computer, because building an APK
requires Android's own tools, which can't run inside a chat.

## What you need to install first (one-time setup)

1. **Node.js** — download and install from https://nodejs.org (choose
   the LTS version). This lets you run the `npm`/`npx` commands below.
2. **Android Studio** — download and install from
   https://developer.android.com/studio. During setup, let it install
   the Android SDK when prompted (default options are fine).

## Building the app

Open a terminal (Command Prompt, Terminal, or the terminal inside
Android Studio) in this project folder, then run these commands one
at a time:

```
npm install
npx cap add android
npx cap sync android
npx cap open android
```

- `npm install` downloads Capacitor's tools into this folder.
- `npx cap add android` creates the native Android project (a new
  `android/` folder appears).
- `npx cap sync android` copies the game files from `www/` into that
  native project.
- `npx cap open android` opens the project in Android Studio.

## Getting the APK

Once Android Studio opens the project:

1. Wait for it to finish "Gradle sync" (a progress bar at the bottom —
   can take a few minutes the first time).
2. In the top menu, go to **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
3. When it finishes, click the **locate** link in the notification
   that pops up (or find it at
   `android/app/build/outputs/apk/debug/app-debug.apk`).
4. Copy that `.apk` file to your phone (email it to yourself, use a
   USB cable, Google Drive, etc.) and tap it on your phone to install.
   Android may ask you to allow "install from unknown sources" the
   first time — that's expected for an app not from the Play Store.

## If you want to run it on your phone directly from Android Studio

Plug your Android phone into your computer with a USB cable, enable
**Developer options → USB debugging** on the phone (search "how to
enable USB debugging on Android" if it's not visible), then in
Android Studio click the green **Run** (play) button. It will install
and launch the app on your phone automatically.

## Later: publishing to the Play Store

That's a separate step involving creating a signed release build and
a Google Play Developer account (one-time $25 fee). Ask when you're
ready and we'll walk through it.
