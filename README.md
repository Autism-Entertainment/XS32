# N. Larged XS

<a href="https://recomplauncher.com/game/n-larged-xs"><picture><source media="(prefers-color-scheme: dark)" srcset="https://recomplauncher.com/assets/press/launcher/badge-light.svg"><img alt="Get it on RecompLauncher" src="https://recomplauncher.com/assets/press/launcher/badge-dark.svg" height="48"></picture></a>
<a href="https://quiverlauncher.com/apps/crash-bandicoot-xs-n-larged-xs"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/quiver-launcher-light.svg"><img alt="Get it on Quiver Launcher" src="docs/badges/quiver-launcher-dark.svg" height="48"></picture></a>
<a href="https://decompbuddy.com/games/crash-bandicoot-xs-n-larged-xs-game-boy-advance"><img alt="Install With Decomp Buddy" src="https://decompbuddy.com/install-button.svg" height="48"></a>

A native Windows, Linux and Android port of **Crash Bandicoot XS** (*also known as Crash Bandicoot: The Huge
Adventure* built from the
[Crash Bandicoot XS decompilation](https://github.com/Almamu/CrashBandicootXS-decomp).
This is not an emulator wrapper - the game's code has been compiled to run natively on Windows, Linux and Android devices.
> **You need to dump your own game file from your cartridge.** 
> This repository contains no copyrighted game data and you need to provide your own ROM for it to function.

## Getting started - PC

1. For Windows, download `N-Larged-XS-vX.Y.Z-Windows-x64.zip` or 
   `N-Larged-XS-vX.Y.Z-Linux-x64.tar.gz` for Linux from
   [Releases](../../releases) and extract the folder.
2. Open `NLargedXSLauncher`, select **Import ROM** and select your ROM file (you can also drag & drop it into the window)
3. Select **Launch Game**.

It will create a new executable file `Crash Bandicoot XS`, which is the full game. You can remove the launcher now if you don't need it.
The game settings will be saved in the same folder as the executable, unless you disable portable mode in the game settings, in which case you'll find the files in `C:\Users\YourUsername\AppData\Roaming\CrashBandicootXS` in Windows, and `~/.local/share/CrashBandicootXS/` for Linux.

**Necessary ROM:** *Crash Bandicoot XS (Europe) (En,Fr,De,Es,It,Nl)*,
SHA-1 `bdd061e1b5187c0528928ec0ddb6886b1de16970`. Other versions are not supported and will not work.

On Linux the game needs glibc 2.34 or newer and SDL2 on your system.  With
[RecompLauncher](https://recomplauncher.com/game/n-larged-xs), pick the release and your
ROM, and it does the rest (platform/pc/RECOMPLAUNCHER.md).

Windows may show a SmartScreen warning the first time because the launcher
isn't code-signed; choose **More info → Run anyway**. 
The launcher also has command line launch commands, eg.
`NLargedXSLauncher -i "Crash XS.gba" -l -- --fullscreen`. See
[platform/pc/LAUNCHER.md](platform/pc/LAUNCHER.md) for details.

## Getting started - Android

Download `NLargedXS-<version>.apk` from [Releases](../../releases)
and install it. Upon the first launch, tap **Import ROM** and select your ROM file; This is a one-time procedure, and you can remove the ROM file afterwards.
.

## Features

Press the **~** key on PC / Tap the cog in the warp room on Android / Guide / R3 on controller to open up
the settings menu in the game exclusive for this port. You can customize various settings, such as:

- **Display:** Run the game in a window or in fullscreen, pick your scaling method, enable decorative borders to fill the gaps where black bars would be, or change your framerate.
- **Graphics:** pixel-perfect, smooth, Scale2x/3x and cartoon filters; scanlines and LCD grid overlay, GBA screen colours and simulated LCD ghosting.
- **Controls:** rebindable keyboard and controller, rumble, dynamic buttons.
- **Interface:** Move the HUD from the game to the borders as well as statistics, FPS Counter, speedrun timer, input display.
- **Gameplay:** auto-save, peek up/down, intro skip, additional stats in the pause screen, coyote jump, ledge coyote jump, jump buffer, easier double jump, infinite lives.
- **Audio:** high-quality audio, volume selection.
- **Extras:** Discord Rich Presence, Add as a Non-Steam game shortcut.
- **Portable:** All game data is stored in the same folder as the game.

## Building from source

The port builds on Linux and cross-compiles for Windows with MinGW-w64.
Set up the toolchain from [INSTALL.md](INSTALL.md), plus SDL2 for the
window (`libsdl2-dev` on Debian/Ubuntu). No ROM is needed to build the
game itself.

```sh
# Linux
make PLATFORM=pc                      # build/pc/crashbandicootxs_pc

# Windows (from Linux, with SDL2's MinGW development files)
make PLATFORM=pc OBJ_DIR=build/win/crashbandicootxs \
    HOST_CC=x86_64-w64-mingw32-gcc HOST_CXX=x86_64-w64-mingw32-g++ \
    HOST_NM=x86_64-w64-mingw32-nm HOST_CXXFILT=x86_64-w64-mingw32-c++filt \
    HOST_OBJCOPY=x86_64-w64-mingw32-objcopy \
    SDL2_PREFIX=path/to/SDL2-2.30.x/x86_64-w64-mingw32
```

The launcher needs the ROM at build time, because it records where each
part of the game comes from in the ROM. The resulting launcher contains
no ROM data and can be shared:

```sh
platform/pc/launcher/build.sh path/to/rom.gba path/to/SDL2-2.30.x/x86_64-w64-mingw32
# -> build/launcher/NLargedXSLauncher.exe

# Android (also needs the ROM, for the same reason)
platform/android/build.sh path/to/rom.gba
# -> build/android/NLargedXS-<version>.apk
```

The technical details of the port, including how each feature works and
how it is tested against the original, are in
[docs/platforms.md](docs/platforms.md).

## Credits

- The decompilation this is built on:
  [Almamu/CrashBandicootXS-decomp](https://github.com/Almamu/CrashBandicootXS-decomp)
  and its contributors. Its original README is kept in
  [README_DECOMP.md](README_DECOMP.md).
- [SDL2](https://www.libsdl.org/) for the window, input and audio.
- [xBRZ](https://sourceforge.net/projects/xbrz/) by Zenju for the cartoon
  filters.

## License and disclaimer

GPLv3, see [LICENSE](LICENSE).

N. Larged XS is a fan project and isn't affiliated with or endorsed by
Activision, Vicarious Visions or Naughty Dog. Crash Bandicoot is a
trademark of Activision Publishing, Inc. Please support the official
releases.
