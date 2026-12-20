# AKSARIX RACING — Android Project v3

Build 04 / app version 1.0.2. Android wrapper uses a fullscreen landscape WebView and loads the Three.js racing game from `app/src/main/assets/index.html`.

## Build APK
1. Open this folder in Android Studio (or push it to a GitHub repository).
2. Use JDK 17 and Android SDK Platform 35.
3. Run `gradle assembleDebug` (Gradle 8.7+) or use the included GitHub Actions workflow.
4. APK output: `app/build/outputs/apk/debug/app-debug.apk`.

## GitHub Actions
Push the project to the `main` or `master` branch, or run **Build AKSARIX RACING APK** from the Actions tab. Download the `AKSARIX-RACING-debug-apk` artifact after the workflow succeeds.

## Build 04 updates
- Synthesized engine tone and collision sound effects using Web Audio (no external audio assets).
- In-game sound toggle.
- Android WebView pauses/resumes with the Activity lifecycle.
- Safer WebView content/file access defaults.
- App version 1.0.2 / versionCode 3.

## Important limitations
- This is still a WebView + Three.js prototype, not a native 3D engine build.
- Three.js is imported from jsDelivr, so the first launch and gameplay require an internet connection.
- APK has not been compiled or device-tested in this environment. The GitHub Actions workflow must complete successfully before an APK can be considered built.
- Graphics quality and frame rate depend on the Android device GPU and WebView version.
