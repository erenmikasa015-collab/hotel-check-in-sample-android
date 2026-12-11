# Trying out FaceOnLive for Hotel and Rental Guest Check-In on Android Kotlin

Verify guests against their ID document at hotel, hostel and short-term rental check-in.

A Android (Kotlin) starter for hotel and rental guest check-in, built around the FaceOnLive SDK.

## Why this starter

- Guest ID document scanning and MRZ reading
- Selfie match against the document photo
- Digital check-in without front-desk queues
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), written in Kotlin
- Includes starter Kotlin source files for the app

## Setup

1. Download the SDK files from [Face-Recognition-SDK-Android releases](https://github.com/FaceOnLive/Face-Recognition-SDK-Android/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [Face-Recognition-SDK-Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android).
4. Open the project in Android Studio and run it on a test device.

Tip: Keep the AAR in the `libs/` folder so the SDK stays separate from your own code.

## Prerequisites

- Android Studio, current stable release
- An Android phone with a front camera
- The FaceOnLive Android AAR from its release page

## Use case notes

Guest check-in combines document reading with a selfie match. Show the scanned document details before the match so a misread is caught before the guest reaches the desk.

## Handling data safely

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

## Files

```
hotel-check-in-sample-android/
├── README.md
├── .gitignore
├── app/build.gradle.kts
├── app/src/main/AndroidManifest.xml
└── app/src/main/java/com/example/app/MainActivity.kt
```

## Related SDKs

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

## Notes

Keep your license key out of commits. If you improve the glue code, a pull request is welcome.
