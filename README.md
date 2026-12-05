[English](README.md) | [繁體中文](README_zh_HK.md)

# NyaUI

> [!IMPORTANT]
> **Disclaimer:** Please read the [Disclaimer](Disclaimer_en.md) before using, modifying, redistributing, or developing based on this project.

A Minecraft Android Launcher and UI/HUD Framework.

![Package](https://img.shields.io/badge/Package-com.nyaui.me-blue)
![Min SDK](https://img.shields.io/badge/Min%20SDK-31-green)
![Target SDK](https://img.shields.io/badge/Target%20SDK-36-orange)

## License

The NyaUI UI source code is licensed under the **GNU General Public License v3.0 (GPL-3.0)**.

The UI source code must remain compliant with the GPL-3.0 license when modified or redistributed.

Independent core functionality and non-GPL components may be distributed or kept closed-source under their respective licenses, provided that they remain properly separated from the GPL-licensed UI source code.

See the [LICENSE](LICENSE) file for the full license text.

## Features

- Discord RPC
- Dynamic Island
- Configurable UI settings
- Third party Client development support
- and others...

## Installation

Download the latest APK from [Releases](../../releases).

> [!NOTE]
> **For Android Devices with Google Mobile Services (2027+ Policy):**
> Because NyaUI is an independent open-source app without Google developer identity verification, GMS-certified devices (Android 8.0+) may block direct installation starting January 2027. Non-GMS devices (such as Mainland China ROMs) are unaffected.
>
> To install on GMS devices, choose one of the following methods:
> - **Option 1 (Native):** Go to **Settings > Developer options > Apps from unverified developers**, enable it, reboot your device, and wait 24 hours to activate permanent sideloading.
> - **Option 2 (Instant / No Wait):** Install using **Shizuku** (via a compatible installer such as InstallerX) or via PC using `adb install app-release.apk`.

## Build Requirements

- JDK 17
- Android SDK (Platform 36)
- Gradle 8.13+

## Build Instructions

Configure your Android SDK path in `local.properties`:

- **macOS / Linux / Termux:** `sdk.dir=/path/to/Android/Sdk`
- **Windows:** `sdk.dir=C\:\\Users\\YourName\\AppData\\Local\\Android\\Sdk`

**Debug APK:**

    ./gradlew assembleDebug

**Release APK:**

    ./gradlew assembleRelease

On Windows, use `gradlew.bat` instead of `./gradlew`.

Release builds require a valid signing configuration in `app/build.gradle`.

## Output

- **Debug APK:** `app/build/outputs/apk/debug/app-debug.apk`
- **Release APK:** `app/build/outputs/apk/release/app-release.apk`

## Notes

- NyaUI provides the Minecraft launcher and general UI/HUD framework.
- Third-party developers can build their own Client implementations using NyaUI's framework.
- Client-specific functionality is not included by default.
