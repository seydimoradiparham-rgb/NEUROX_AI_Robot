# wheelofnames Android

Offline Android wheel picker. Package: `com.wheelofnames.app`; min Android 8 (API 26).

## Build
Open this folder in Android Studio or run `gradle assembleDebug` with Android SDK 35 installed. GitHub Actions builds a debug APK on push and uploads it as an artifact.

No INTERNET permission is declared. All UI and logic are bundled in `app/src/main/assets/index.html`.
