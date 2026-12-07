# BEN 10: GALVAN — Android APK build

This private repository contains the GitHub Actions build pipeline for the GALVAN v0.0.7 Android NativeActivity project.

## Source archive required

Attach this exact file to the draft GitHub Release tagged `v0.0.7`:

`BEN10_GALVAN_MOTOR3D_v007_OMNITRIX_POWERS.zip`

The archive must contain the project root with `CMakeLists.txt`, `android/app/build.gradle`, and the Android assets.

## Build

1. Open **Releases** and upload the source ZIP to the draft `v0.0.7` release.
2. Open **Actions → Build GALVAN Android APK → Run workflow**.
3. Keep the defaults and run it.
4. When the workflow succeeds, download artifact `BEN10-GALVAN-v007-debug-apk`.

The workflow builds an installable arm64-v8a **debug APK** using JDK 17, Gradle 8.9, Android SDK 35, NDK 27.2.12479018, and CMake 3.22.1. It verifies the APK signature before publishing the artifact.

A successful cloud build does not replace testing on the physical Galaxy A51. A release-signed APK is not configured yet.
