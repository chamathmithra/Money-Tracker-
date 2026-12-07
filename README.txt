MONEY TRACKER - ANDROID STUDIO PROJECT
=====================================

What this is: your Money Tracker web app wrapped in a simple Android app.
Everything runs on the phone. Your data stays on the phone. No internet needed.

BUILD THE APK (on a computer)
1. Install Android Studio (free): developer.android.com/studio
2. Unzip this folder. In Android Studio choose File > Open and pick the
   "money-tracker-android" folder.
3. Wait for "Gradle sync" to finish (first time it downloads things, so you
   need internet and a few minutes). If it asks to install an SDK or
   update something, accept.
4. Menu: Build > Build Bundle(s) / APK(s) > Build APK(s).
5. When it says "APK(s) generated", click "locate". The file is
   app/build/outputs/apk/debug/app-debug.apk

INSTALL ON YOUR ANDROID PHONE
- Send app-debug.apk to your phone (USB cable, Google Drive, WhatsApp to yourself).
- Open it on the phone. Android will ask to allow installs from this source.
  Allow it, then tap Install.
- Or: plug the phone in with USB debugging on and press the green Run button in
  Android Studio.

CHANGING THE APP
- The whole app lives in app/src/main/assets/www/index.html
- Export CSV opens the Android share sheet (send it to Gmail, Drive, etc).

NOTE: This is a debug build for your own use. To publish on the Play Store you
would need a signed release build and a Play developer account.


NO ANDROID STUDIO? BUILD THE APK ONLINE (GitHub, free)
1. Make a free account at github.com and click New repository (name it money-tracker, keep it Private, click Create).
2. On the new repository page click "uploading an existing file".
3. Open the unzipped money-tracker-android folder, select EVERYTHING inside it
   (including the .github folder) and drag it all onto the page. Click Commit changes.
   If the .github folder did not upload: click Add file > Create new file, type the name
   .github/workflows/build-apk.yml and paste in the text below, then Commit.
4. Click the Actions tab. Open "Build APK" and click Run workflow (if it has not started by itself).
5. Wait about 3-5 minutes until it shows a green tick. Click the run, scroll to Artifacts,
   download "money-tracker-apk" (a zip). Unzip it to get app-debug.apk.
6. Send app-debug.apk to your phone and install it (allow installs from this source).

--- text for .github/workflows/build-apk.yml ---
name: Build APK
on:
  workflow_dispatch:
  push:
    branches: [main, master]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v3
        with:
          gradle-version: 8.7
      - name: Build debug APK
        run: gradle assembleDebug --no-daemon
      - uses: actions/upload-artifact@v4
        with:
          name: money-tracker-apk
          path: app/build/outputs/apk/debug/app-debug.apk
