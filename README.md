# ScribbleSplatter Android

Native Android wrapper for the local-first ScribbleSplatter PWA.

## Install

Download `ScribbleSplatter-android-debug.apk`, copy it to the Android phone, and open it from Files to install.

Android will show a sideloading warning for debug APKs. Allow install from the file source if prompted.

## Build

```powershell
npm install
npx cap sync android
```

Then build with Android Studio or a CI runner that has Java and the Android SDK:

```bash
cd android
./gradlew assembleDebug
```

The APK is written to:

```text
android/app/build/outputs/apk/debug/app-debug.apk
```

## Data

Settings and session history are stored locally on the device in WebView storage. They do not sync between devices.
