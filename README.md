
Anime crossover fighting game built on Ikemen GO (modern-input), featuring Z-axis movement, multi-page movelists, custom characters, and launcher-ready updates.

## Features
- **Modernized Input & Controller Support:** Built on the `modern-input` branch with virtual XInput mapping, per-device setups, dynamic button hints, and in-game remapping.
- **Z-Axis & Custom Mechanics:** Expanded movement and scripting support (CNS/ZSS), including Z-axis displacement states (`StateWalkZ`) and custom character routines.
- **Multi-Page Movelists:** Leverages `movelist.*` pages and `ChangeMovelist` so players can inspect command sets, transformations, and specials cleanly during matches.
- **Expanded Match Modes:** Ready for side selection, co-op/team configurations, rematch flow, and custom screenpack presentation.
- **Launcher-Friendly Distribution:** Structured for GitHub-based launcher downloads and updates (with la

## Installing
Ready-to-use builds are available in the [releases section].

### System requirements..
| Platform | Minimum |||
|---|---|
| Windows | Windows 10 (64-bit) |

A GPU supporting OpenGL 3.3, OpenGL ES 3.2 or Vulkan is required.

> Windows 7/8 and 32-bit Windows are no longer supported; use an older release if

## Running
Download the ZIP archive that matches your operating system and extract its contents to your preferred location.

Double-click `AnimeHeroes.exe`.

## Developing
These instructions are for those interested in developing the Ikemen GO engine itself. Instructions for creating custom stages, fonts, characters and other resources can be found in the community forum.

### Debugging
In order to run the compiled Ikemen GO executable, you will need to download the [engine dependencies](https://github.com/ikemen-engine/Ikemen-GO-Screenpack) and unpack them into the Ikemen-GO source directory. After that, you can use [Goland](https://www.jetbrains.com/go/) or [Visual Studio Code](https://code.visualstudio.com/) to debug.

## Troubleshooting
If you run into any issues with Ikemen Go, you can report it on our [issue tracker](https://github.com/ikemen-engine/Ikemen-GO/issues). It is recommend to read [this page](https://github.com/ikemen-engine/Ikemen-GO/blob/develop/CONTRIBUTING.md) before submitting a bug report.

## References
- [The original reposity of Ikemen GO.](https://osdn.net/users/supersuehiro/pf/ikemen_go/) This project was forked from this repository due to its original author seemingly abandoning the project.

- [The default motif bundled with the engine.](https://github.com/ikemen-engine/Ikemen-GO-Screenpack) Note that this motif is licensed under CC-BY 3 rather than Ikemen GO's source, which is MIT.

## Name
"Ikemen" is an acronym of:

**い**つまでも **完**成しない **永**遠に **未**完成 **エン**ジン  
**I**tsu made mo **K**ansei shinai **E**ien ni **M**ikansei **EN**gine

## License
Ikemen GO engine is under the MIT License.
Bundled screenpack assets are under Creative Commons licenses.
See [LICENCE.txt](LICENCE.txt) for more details.
This program dynamically links FFmpeg (LGPL v2.1); the iOS build links it statically, and the full source of the engine and the iOS app is public so it can be relinked.

The exact corresponding source for the FFmpeg build is provided on the [release page](https://github.com/ikemen-engine/Ikemen-GO/releases/latest) as `src_ffmpeg.tar.gz`. You may rebuild this application against a modified FFmpeg.
