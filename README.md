# Nexify Android

Android WebView app for Nexify Music. The Android project source is packaged in `nexify-android.zip.b64`; GitHub Actions restores it and builds a debug APK.

## Build
Open **Actions → Build Nexify APK**. The APK is published as the `Nexify-Music-APK` workflow artifact.

The app uses the supplied Nexify HTML interface in `app/src/main/assets/www/index.html`. Configure the Music API URL and API key from the in-app Settings screen.
