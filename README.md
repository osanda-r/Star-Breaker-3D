# Star Breaker 3D

A touch-friendly, offline vertical space shooter — packaged as a native Android app.

## Project layout

| Path | Purpose |
| --- | --- |
| `www/index.html` | The game itself (single-file HTML5/JS, no external assets or network) |
| `android/` | Native Android shell — plain Java + WebView, zero runtime dependencies |
| `.github/workflows/build-apk.yml` | CI workflow that compiles the APK |

## Building the APK

### Option 1 — GitHub Actions (no toolchain required)

Push to this repo (or run the **Build APK** workflow manually from the
Actions tab). When the run finishes, download the **`star-breaker-debug-apk`**
artifact — it contains the installable APK.

### Option 2 — Android Studio / local Gradle

1. Install [Android Studio](https://developer.android.com/studio) (JDK 17 and Android SDK 35).
2. Open the `android/` folder as a project.
3. Run ▶, or from a terminal:

   ```bash
   cd android
   ./gradlew assembleDebug
   ```

4. The APK lands at `android/app/build/outputs/apk/debug/app-debug.apk`.

### Installing on a device

```bash
adb install -r android/app/build/outputs/apk/debug/app-debug.apk
```

or copy the `.apk` to the phone and open it (enable "install from unknown sources").

## App details

- **No permissions** — not even `INTERNET`; the game runs fully offline from APK assets.
- **High score** persists through WebView `localStorage`.
- Portrait-locked, immersive full-screen, auto-pauses when the app is backgrounded;
  the Back button minimizes the app instead of ending a run.
- `minSdk 24` (Android 7.0+), `targetSdk 35`.
