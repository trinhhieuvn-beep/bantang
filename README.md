# Battle City 1985 (Android APK)

This repository contains the game's HTML assets and a GitHub Actions workflow that builds a debug APK with Capacitor.

## Build on GitHub

Push to `main` or `master`, or start **Build Android APK** from the Actions tab. When the run finishes, download the `BattleCity1985-Android-APK` artifact and extract `app-debug.apk`.

The game autosaves during play and when paused or sent to the background. Use the power button to save and exit, then choose **Chơi tiếp ván đã lưu** on the next launch. Saves stay in this app's local storage on the same device.

The workflow creates the Android platform during CI, so the repository only needs the files in this package. See `HUONG_DAN_UP_GITHUB.txt` for upload steps.
