# LifeSandbox AI

Android app for simulating life decisions across Career, Startup, Finance, Relationships, Health, and Education. It is a Kotlin and Jetpack Compose app (`minSdk` 24, `targetSdk` 36, `compileSdk` 36.1).

Pick a category, complete the guided interview, and review likely, best, and worst cases plus risks, a phased roadmap, and tracking KPIs. Simulations are stored on device with Room and listed in the Vault. Community shows sample scenarios you can reuse. Profile selects the model provider: Ollama (the default), GMI Serving, or Gemini.

Gemini reads `GEMINI_API_KEY` from `.env` through the secrets Gradle plugin, which falls back to `.env.example`. The checked-in value is the placeholder `MY_GEMINI_API_KEY`. The app treats that placeholder as unset and runs its offline fallback simulation. `google-services.json` is optional; the Google Services plugin warns and continues when the file is absent.

## Requirements

- JDK 17 or newer. Source compatibility is Java 11. CI uses Temurin 21.
- Android SDK platform `platforms;android-36.1` and Build-Tools `36.0.0`.
- The Gradle wrapper in this repo (Gradle 9.3.1, the minimum for Android Gradle Plugin 9.1.1).

## Setup

```bash
cp .env.example .env
echo "sdk.dir=$ANDROID_HOME" > local.properties
keytool -genkeypair -keystore debug.keystore \
  -storepass android -keypass android \
  -alias androiddebugkey -keyalg RSA -keysize 2048 -validity 10000 \
  -dname "CN=Android Debug,O=Android,C=US"
```

`.env`, `local.properties`, and `debug.keystore` are gitignored. Debug builds sign with that keystore (alias `androiddebugkey`, store and key password `android`). Replace `GEMINI_API_KEY` in `.env` only when you want a real Gemini key packaged into the APK.

Release builds read `KEYSTORE_PATH` (default `my-upload-key.jks`), `STORE_PASSWORD`, and `KEY_PASSWORD`. Debug builds do not need them.

## Build and run

```bash
./gradlew assembleDebug
```

The APK is `app/build/outputs/apk/debug/app-debug.apk`. Install it on a device or emulator (API 24+), or open the project in Android Studio and run the `app` configuration.

## Test

Host unit tests (JUnit, Robolectric, and a Roborazzi screenshot):

```bash
./gradlew testDebugUnitTest
```

Instrumented tests need a connected device or emulator:

```bash
./gradlew connectedDebugAndroidTest
```

CI (`.github/workflows/android.yml`) runs on push and pull request to `main`. It writes the placeholder `.env` and `local.properties`, generates the debug keystore, caches Gradle, and runs `testDebugUnitTest` and `assembleDebug`.
