# Floatify — Android Studio project

Floatify is a native Android starter app with:
- Movable floating bubble overlay
- Quick Notes saved locally on the device
- Basic one-operation calculator (+, -, *, /)
- Start/stop controls and persistent foreground notification

## Build an APK
1. Install Android Studio (recent stable version) and Android SDK Platform 35.
2. Open this `Floatify` folder in Android Studio.
3. Allow Gradle sync to finish.
4. Connect an Android phone or use an emulator, then press Run.
5. To create an APK: Build > Build Bundle(s) / APK(s) > Build APK(s).
6. The debug APK is normally at `app/build/outputs/apk/debug/app-debug.apk`.

## First run
1. Open Floatify.
2. Tap **Allow display over other apps** and enable permission for Floatify.
3. Return to Floatify and tap **Start floating button**.
4. Tap the purple **F** bubble to open the tools. Drag it to reposition.
5. Open Notes or Calculator. Use the app's Stop button to turn off the bubble.

## Notes
- This is a starter build, not yet a Play Store release.
- Overlay permission is sensitive and must be clearly explained to users.
- Android vendor battery management may stop background services; test on multiple devices.
- Target SDK is set to 32 for this first prototype to keep the foreground overlay service simple. Before public Play Store release, update target SDK and review current Google Play policies and Android foreground-service requirements.
- No account, cloud sync, analytics, or API key is used. Notes remain on the device.

## Build APK without Android Studio (GitHub Actions)

This project includes `.github/workflows/build-apk.yml` for a cloud build.

1. Create a GitHub repository (private is fine) and upload the **contents** of this `Floatify` folder to its root.
2. Open the repository's **Actions** tab. If prompted, enable workflows.
3. Select **Build Floatify APK** and tap **Run workflow** (or wait for the first push build).
4. When the run finishes successfully, open the run and download the `Floatify-debug-apk` artifact.
5. Extract the downloaded artifact ZIP; it contains `app-debug.apk`. Install it on Android and allow installation from that source when prompted.

The APK is a debug build for testing/sideloading, not a signed Play Store release. Keep the repository private if you do not want the source public.
