# Presenza for Android

[**Download the newest version**](https://github.com/Quickskillscoding/presenza-app/releases/latest/download/presenza.apk)

You need an account from your admin to use the app.

## Install

1. Open the link above on your Android phone and wait for the download to finish.
2. Open the downloaded file. If Android asks, allow your browser to install apps.
3. Tap **Install**, then open Presenza and sign in.

To update, do the same again. Do not uninstall the old version first. If you are on duty, open Presenza again after updating so that tracking continues.

## Publishing a version

Push an annotated tag such as `v0.2.0` whose message has these two lines:

```
apk: https://expo.dev/artifacts/...
sha256: <checksum of the APK>
```

The workflow downloads that APK, checks it and publishes it as `presenza.apk`.
