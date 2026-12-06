<p align="center">
  <img src="docs/lotd-icon.webp" width="128" alt="Land of the Dead: Road to Fiddler’s Green">
</p>

# Land of the Dead — Native Android port (unofficial)

Work-in-progress Android ARM64 adaptation of *Land of the Dead: Road to Fiddler's Green*.

## Native launcher update

The latest local development build uses a standalone Android launcher and native ARM64 runtime. Original PC game files are supplied separately by the user.

- Native ARM64 execution with SDL2 and OpenGL ES.
- Select your game folder and press **PLAY**.
- Offline single-player focus; no PC streaming, Wine, Winlator or WebView required for the native version.
- No OBB or original game assets bundled in the launcher APK.

## Installation

1. Obtain the launcher APK from the [Releases page](https://github.com/PopeyeP1ay/Land-of-the-Dead-Android/releases) once it is published.
2. Install the APK on a compatible ARM64 Android device.
3. Copy your own compatible, legally obtained and extracted PC game files into `/storage/emulated/0/LOTD/` (internal storage).
4. Make sure the game directory contains `System/LOTD.exe` and the original game data directories, including `Levels`, `Textures` and `Audio`. Do not leave the files inside the PC installer.
5. Open the launcher, grant the requested storage access, select the game folder if necessary, and press **PLAY**.

Use the English PC game edition for English menus and audio. Game language depends on the supplied game files; the launcher does not translate them. Compatibility between different PC game builds is not guaranteed.

## Native Android controls

- Touch movement joystick (WASD), swipe-to-aim, FIRE and ALT
- USE, RELOAD, JUMP, RUN, DUCK
- ESC / Pause and profile-name keyboard input

## Requirements

- ARM64 (arm64-v8a) Android device, Android 8.0 or newer as specified by the current native build configuration.
- OpenGL ES 3.0 support and sufficient RAM and storage for the original game.
- A compatible copy of the original PC game.

## Current testing status

- December 6, 2026: latest local native ARM64 build compiled successfully.
- Original game main menu reached on an Android device.
- Full gameplay, performance and compatibility of this new launcher build are still being tested.
- Earlier native builds were tested on HONOR X6c (NIC-LX2) and BlueStacks 5.

## Source and build status

The `native-android/` directory contains the earlier native Android integration and touchscreen-control source. The `android/` directory is the separate legacy WebView project, not the native launcher described above.

This repository is a source snapshot for review, not a self-contained build. It does not currently include the latest local launcher changes, an APK, original game content, or third-party statically recompiled game-engine sources. The existing CMake configuration references local paths and a missing `wsock_android_offline.c`; separately obtained permitted dependencies and path adjustments are required.

The latest local development build uses SDL2 2.32.10, Android NDK 27, CMake 3.22.1 and Gradle 8.13.

## Dependencies and credits

- [lotd-webport by un4ckn0wl3z](https://github.com/un4ckn0wl3z/lotd-webport) — upstream project; check redistribution permissions before reusing source in public releases.
- [SDL2](https://www.libsdl.org/)

## Legal note

Unofficial fan project. Not endorsed by the original game's publisher or rights holders. Original game binaries, levels, textures, audio and other assets are not distributed here. Redistribution of upstream-derived/recompiled code and APKs requires separate rights review.
