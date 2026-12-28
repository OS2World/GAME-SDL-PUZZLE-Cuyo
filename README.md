# GAME-SDL-PUZZLE-Cuyo

## 2.1.0r5 (SDL3)

* **Ctrl+X** quits the game.
* **Alt+Enter** switches between full screen and window.

## 2.1.0 Release 4 (SDL3)

* This version uses SDL 3 instead of SDL 2. The DLLs it needs are in the release zip; the
  kLIBC runtime (`libcn0`, `libgcc1`) must be installed. Where this file still says SDL2
  below, it describes the earlier release.
* SDL3 for OS/2 is still an alpha port. Building needs the SDL3 tree in `LIBs/LIB-SDL3`
  next to this repository (see the makefile, `SDL3DIR`).
* Tried only in an ArcaOS virtual machine.

Cuyo, a Tetris-style puzzle game for up to two players.

![Cuyo ScreenShot](/docs/Cuyo.png)

## LICENSE
* GNU GPL V2

## VERSIONS

### 2.1.0 Release 3 (ArcaOS / OS/2)
* Migrated from SDL 1 to SDL 2
* Added Alt+Enter fullscreen toggle
* Added Ctrl+X to exit immediately
* Minimum resolution enforced to 1024x768
* Sound and music handled via SDL2_mixer
* User configuration stored in XDG_CONFIG_HOME (~/.config/cuyo/)
* Data files located relative to the executable directory
* Added OS/2 module definition file (cuyo.def)
* Added makefile.os2 and compile.cmd for ArcaOS / OS/2 GCC build

### 2.1.0 Release 1 (ArcaOS / OS/2)
* Initial ArcaOS / OS/2 port based on SDL 1
* Port by Dave Yeo

## COMPILE TOOLS (ArcaOS / OS/2)
* GCC 9.2 / EMX / InnoTekLIBC
* SDL2, SDL2_mixer, zlib

## BUILD INSTRUCTIONS (ArcaOS / OS/2)
1. Open a command prompt in the project directory
2. Run `compile.cmd`
3. The executable `cuyo.exe` will be created in the project directory
4. Run `run.cmd` to launch the game (must be run from the project directory)

## RUNTIME REQUIREMENTS (ArcaOS / OS/2)
* SDL2.dll
* SDL2_Mixer.dll
* The `data\` directory must be present alongside `cuyo.exe`

## AUTHORS
* Original game: Immi (cuyo@karimmi.de)
* ArcaOS / OS/2 port: Dave Yeo
* SDL2 migration and ArcaOS enhancements: Martin Iturbide

## LINKS
* https://www.karimmi.de/cuyo/
* https://github.com/OS2World/GAME-SDL-PUZZLE-Cuyo
