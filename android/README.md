# Android app

An Android wrapper around the web exporter in the repository root (`../index.html`).
The page is bundled into the APK and served to a `WebView` from
`https://appassets.androidplatform.net/assets/index.html` (via `androidx.webkit`'s
`WebViewAssetLoader`), which is a secure context, so Web Bluetooth works exactly as
in Chrome on Android.

The build copies `../index.html` into `app/src/main/assets/` automatically
(`copyWebApp` task in `app/build.gradle`), so the app always tracks the web page —
edit only the root `index.html`.

## What the shell adds

- Bluetooth runtime permissions (`BLUETOOTH_SCAN`/`BLUETOOTH_CONNECT` on Android 12+,
  `ACCESS_FINE_LOCATION` on older versions) required by Web Bluetooth.
- A `AndroidBridge` JavaScript interface exposed to the page:
  - `AndroidBridge.saveFile(name, content)` — TCX export goes through the system
    save dialog (`ACTION_CREATE_DOCUMENT`) instead of a blob download, which WebView
    does not support.
  - `AndroidBridge.openUrl(url)` — the "Upload to Strava" button opens Strava's upload
    page in the browser via `ACTION_VIEW`.
- File picking: the page's `<input type="file">` is served by the system document
  picker (`OpenMultipleDocuments`).
- External links open in the browser instead of navigating the WebView away.

The page itself only uses these hooks when `window.AndroidBridge` exists, so the
web version is unchanged.

## Build

Requires JDK 17 and the Android SDK (Android Studio recommended).

1. Open this `android/` directory in Android Studio (it will fetch Gradle 8.7 and
   the dependencies on first sync; if the wrapper jar is missing, run
   `gradle wrapper --gradle-version 8.7` once with a local Gradle installation).
2. Let Gradle sync, then **Run** on a device or emulator (Web Bluetooth needs a
   real device with BLE).
3. Or from the command line: `./gradlew assembleDebug` (after the wrapper jar
   exists), then install `app/build/outputs/apk/debug/app-debug.apk`.

## Notes

- The page loads PapaParse, Chart.js, the Espruino `uart.js` library and Google
  Fonts from CDNs, so the first run needs internet access. To make the app fully
  offline, download those files into `app/src/main/assets/vendor/` and rewrite the
  URLs in the root `index.html` to relative paths.
- minSdk 26 (Android 8.0), targetSdk 34.

## Release builds via GitHub Actions

The [`Android release`](../.github/workflows/android-release.yml) workflow builds
a signed release APK and publishes a GitHub Release. Trigger it on demand:

1. Repo page → **Actions** → **Android release** → **Run workflow**.
2. Optionally set `tag_name` (default `android-v<version>-<run_number>`) and
   `prerelease`.
3. When it finishes, download `bangle-tcx-<version>.apk` from the created release
   (also attached to the workflow run as an artifact) and install it on your phone.

The workflow generates the Gradle wrapper jar (not committed), installs
`platforms;android-34` / `build-tools;34.0.0`, and runs `./gradlew :app:assembleRelease`.

### Signing

`app/build.gradle` signs the release build from the `KEYSTORE_FILE`,
`KEYSTORE_PASSWORD`, `KEY_ALIAS` and `KEY_PASSWORD` environment variables. The
workflow fills them from these repository secrets:

- `KEYSTORE_BASE64` — your keystore base64-encoded (`base64 -w0 upload-key.jks`)
- `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`

Create a keystore once with:

```sh
keytool -genkeypair -keystore upload-key.jks -alias upload \
  -keyalg RSA -keysize 2048 -validity 10000
```

If the secrets are not set, the workflow signs with an ephemeral keystore, so each
run produces an APK that cannot update a previously installed one — set the secrets
for a stable signing key. Local builds without the environment variables fall back
to the debug keystore (`~/.android/debug.keystore`).
