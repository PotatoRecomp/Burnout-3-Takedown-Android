# Burnout 3: Takedown for Android

An unofficial native Android port of **Burnout 3: Takedown** (Xbox, 2004). The game is statically recompiled from its original Xbox code, so it runs natively instead of through an emulator.

> [!IMPORTANT]
> No game files are included. You need your own legally acquired copy of the game.

## Download

Get the latest APK from [Releases](https://github.com/PotatoRecomp/Burnout-3-Takedown-Android/releases/latest).

When the app opens and the device is online, it checks for a newer version. If one is out, it shows a notice with a download link. Updating is always optional.

## Requirements

- An ARM64 Android device running Android 10 or newer.
- A GPU with Vulkan 1.1.
- The game files from the NTSC-U Xbox version.

## Installation

1. Install the APK.
2. Open the app and allow All Files Access.
3. Copy either the game's `.iso` or its extracted files (`default.xbe` plus its data folders) into this folder:
   ```
   /storage/emulated/0/B3T/
   ```
4. Open the app again.

To update, install the new APK over the old one. Uninstalling first can delete your saves, so export them from the **System** tab before you do.

## Features

- **Graphics**:
  - Render resolution from 35% to 150%, with optional dynamic resolution.
  - 4:3, 16:9 or full-screen aspect ratio.
  - FXAA or SSAA, and anisotropic filtering.
  - CAS and FSR 1 scaling filters with adjustable sharpness.
  - 30 or 60 FPS limit, frame skip and an FPS counter.
  - Motion blur toggle, off by default.
- **Touch controls**:
  - A layout editor, and adjustable opacity.
  - Steering with a stick or arrows, with three response speeds.
  - Touchscreen menus.
- **Controllers**: gamepads, with rumble.
- **Race options**:
  - Third-person rear view.
  - Horn and headlights.
  - Disable the crash camera.
  - Speed in km/h or mph.
  - Distance to rivals and AI driver names.
- **Custom music**: your own songs in races, with next and previous track.
- **Skips**: intros and movies.
- **Cheats**: unlock all events and all cars.
- **Saves**: savedata export and import.
- **Mods**: install and remove `.zip` mods from the app.

## Custom music

1. Copy your songs into the `music` folder inside your game folder, usually `/storage/emulated/0/B3T/music/`. MP3, M4A, AAC, OGG, OPUS, FLAC and WAV files work.
2. Name the files `Title - Artist` to show both in the game.
3. Start a race. R1 plays the next song, L1 the previous one.

The song list and volume are in the **Audio** tab. Custom music does not play in menus, Crash events or split screen.

## Installing mods

1. Open the settings menu and go to the **Mods** tab.
2. Tap **INSTALL** and pick the mod's `.zip` file.
3. Tap **RESTART** when asked.

## Reporting issues

Open an [issue](https://github.com/PotatoRecomp/Burnout-3-Takedown-Android/issues) and include:

- Your phone model and GPU.
- What happened, and where in the game.
- If possible, the logs from `/storage/emulated/0/B3T/logs/`.

## Disclaimer

This is a fan project. It is not affiliated with or endorsed by Electronic Arts, Criterion Games or Microsoft. Burnout is a trademark of Electronic Arts. Do not ask for game files.
