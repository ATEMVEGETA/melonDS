> [!IMPORTANT]
> This branch is the **unofficial melonDS Wii–DS Link fork**. It adds
> **Config → Wi-Fi settings → Connect to Dolphin** and is intended for use with
> the matching [Dolphin Wii–DS Link fork](https://github.com/ATEMVEGETA/dolphin).
> Downloads, setup instructions, compatibility notes, and matching version
> links are maintained at [Wii-DS-Link](https://github.com/ATEMVEGETA/Wii-DS-Link).
> It has been tested so far with **My Pokémon Ranch** and
> **Pokémon Battle Revolution**, including four DS players in DS Battle Mode,
> and **Driver: San Francisco (PAL)** Download Play connectivity.
> This work is not affiliated with or endorsed by the upstream melonDS project.

## Current LAN Beta: beta.5

**[Windows and native macOS downloads](https://github.com/ATEMVEGETA/melonDS/releases/tag/wii-ds-link-v0.2.0-beta.5)**

This remains the **Wii-only melonDS 1.1 fork**, without the Connectivity nightly
core/IR additions. Use the paired [Dolphin beta.5](https://github.com/ATEMVEGETA/Wii-DS-Link/releases/tag/v0.2.0-beta.5).
For all-in-one IR, Ranger/Event compatibility and Wii support, use the separate
[Connectivity r3 build](https://github.com/ATEMVEGETA/melonDS-Connectivity/releases/tag/v1.1-connectivity-r3).

In Config > Wifi settings, enable **Connect to Dolphin** and enter the Dolphin
PC's IPv4 address. Leave it empty for same-PC mode. In Dolphin's Wii settings,
list the DS PCs' addresses, separated by commas. No launcher is needed; see
[WII-DS-LAN.md](WII-DS-LAN.md). Existing settings remain per DS instance.

Two-PC Wii-DS LAN was confirmed by an external tester. Simultaneous DS clients
on several PCs is not yet retail-game verified. The native 15-client and each
game's player limits remain. Mac downloads require macOS 15+, are ad-hoc signed,
not notarized, and must be extracted on the Mac. The earlier arm64 RC1 local
test result does not certify every updated asset or Intel gameplay combination.

## Previous Wii-DS Link beta.4 Download

**[Download melonDS 1.1 Wii–DS Link for Windows x64](https://github.com/ATEMVEGETA/melonDS/releases/download/wii-ds-link-v0.2.0-beta.4/melonDS-1.1-WiiDS-Link-Windows-x64-v0.2.0-beta.4.zip)**

See the [v0.2.0-beta.4 release page](https://github.com/ATEMVEGETA/melonDS/releases/tag/wii-ds-link-v0.2.0-beta.4)
for its SHA-256 checksum and source snapshot links. The
[combined package](https://github.com/ATEMVEGETA/Wii-DS-Link/releases/tag/v0.2.0-beta.4)
also includes the matching Dolphin build.

This update fixes the advertised Nintendo GameInfo length when a downloaded
DS application reconnects. Previously a short post-download record was padded
to the multiboot record size and rejected by Driver's DS client. The generic
length fix has no game-ID special case; Driver: San Francisco (PAL) connectivity
was confirmed by the tester. **Update both emulators to v0.2.0-beta.4**, including
Dolphin's supplied runtime files and upstream Driver speed-hack removal.

The Mystery Gift parent-identity fix, per-instance Wi-Fi settings and multi-DS
support are retained. Optional diagnostics are bounded and buffered.
Automated checks exercised eight clients with a non-default parent address.
Four-player Battle Revolution and Ranch retail results are from beta.1;
those complete flows were not freshly retested for beta.4. Mystery Gift
receipt and a repeated attempt were confirmed on beta.3.
The upstream bases remain melonDS 1.1 and Dolphin 2609a.

### Experimental macOS downloads

Native **Apple Silicon (arm64)** and **Intel (x86_64)** builds with the beta.4
Driver fix are available in the [macOS tester prerelease](https://github.com/ATEMVEGETA/melonDS/releases/tag/wii-ds-link-v0.2.0-beta.4-macos.1).
Both require **macOS 15 or newer**. Use the matching Dolphin from the
[combined macOS package](https://github.com/ATEMVEGETA/Wii-DS-Link/releases/tag/v0.2.0-beta.4-macos.1).
Compilation, native startup and automated link checks passed; actual Mac
gameplay and transfers are **not yet verified**. Both architectures passed
13 transport, 6 multiclient, 8 identity and 8 native-beacon test groups.
These are ad-hoc signed,
not Developer-ID signed or notarized. Intel melonDS is interpreter-only in
this source base. See the [Mac testing guide](https://github.com/ATEMVEGETA/Wii-DS-Link/blob/main/MACOS-TESTING.md)
for setup, limitations and reporting results. Windows remains the recommended
game-tested download above.

See [WII-DS.md](WII-DS.md) for implementation details, limitations, and local
build information, and [WII-DS-BUILD.md](WII-DS-BUILD.md) for this Windows build.
Games, BIOS, firmware, and saves are not included.

<p align="center"><img src="https://raw.githubusercontent.com/melonDS-emu/melonDS/master/res/icon/melon_128x128.png"></p>
<h2 align="center"><b>melonDS</b></h2>
<p align="center">
<a href="http://melonds.kuribo64.net/" alt="melonDS website"><img src="https://img.shields.io/badge/website-melonds.kuribo64.net-%2331352e.svg"></a>
<a href="http://melonds.kuribo64.net/downloads.php" alt="Release: 1.1"><img src="https://img.shields.io/badge/release-1.1-%235c913b.svg"></a>
<a href="https://www.gnu.org/licenses/gpl-3.0" alt="License: GPLv3"><img src="https://img.shields.io/badge/License-GPL%20v3-%23ff554d.svg"></a>
<a href="https://kiwiirc.com/client/irc.badnik.net/?nick=IRC-Source_?#melonds" alt="IRC channel: #melonds"><img src="https://img.shields.io/badge/IRC%20chat-%23melonds-%23dd2e44.svg"></a>
<a href="https://discord.gg/pAMAtExcqV" alt="Discord"><img src="https://img.shields.io/badge/Discord-Kuribo64-7289da?logo=discord&logoColor=white"></a>
<br>
<a href="https://github.com/melonDS-emu/melonDS/actions/workflows/build-windows.yml?query=event%3Apush"><img src="https://github.com/melonDS-emu/melonDS/actions/workflows/build-windows.yml/badge.svg" /></a>
<a href="https://github.com/melonDS-emu/melonDS/actions/workflows/build-ubuntu.yml?query=event%3Apush"><img src="https://github.com/melonDS-emu/melonDS/actions/workflows/build-ubuntu.yml/badge.svg" /></a>
<a href="https://github.com/melonDS-emu/melonDS/actions/workflows/build-macos.yml?query=event%3Apush"><img src="https://github.com/melonDS-emu/melonDS/actions/workflows/build-macos.yml/badge.svg" /></a>
<a href="https://github.com/melonDS-emu/melonDS/actions/workflows/build-bsd.yml?query=event%3Apush"><img src="https://github.com/melonDS-emu/melonDS/actions/workflows/build-bsd.yml/badge.svg" /></a>
</p>
DS emulator, sorta

The goal is to do things right and fast, akin to blargSNES (but hopefully better). But also to, you know, have a fun challenge :)
<hr>

## How to use

Firmware boot (not direct boot) requires a BIOS/firmware dump from an original DS or DS Lite.
DS firmwares dumped from a DSi or 3DS aren't bootable and only contain configuration data, thus they are only suitable when booting games directly.

### Possible firmware sizes

 * 128KB: DSi/3DS DS-mode firmware (reduced size due to lacking bootcode)
 * 256KB: regular DS firmware
 * 512KB: iQue DS firmware

DS BIOS dumps from a DSi or 3DS can be used with no compatibility issues. DSi BIOS dumps (in DSi mode) are not compatible. Or maybe they are. I don't know.

As for the rest, the interface should be pretty straightforward. If you have a question, don't hesitate to ask, though!

## How to build
See [BUILD.md](./BUILD.md) for build instructions.

## Credits
 * Martin for GBAtek, a good piece of documentation
 * Cydrak for the extra 3D GPU research
 * limittox for the icon
 * All of you comrades who have been testing melonDS, reporting issues, suggesting shit, etc

## Licenses

[![GNU GPLv3 Image](https://www.gnu.org/graphics/gplv3-127x51.png)](http://www.gnu.org/licenses/gpl-3.0.en.html)

melonDS is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

### External
* Images used in the Input Config Dialog - see `src/frontend/qt_sdl/InputConfig/resources/LICENSE.md`

## Development Note
This project was developed with the assistance of OpenAI Codex (AI), which helped with coding, debugging, and implementing new features. I provided the ideas, requirements, and direction for the project, along with testing and feedback throughout development.
