<p align="center"><img src="pkg/sce_sys/livearea/contents/bg.png" width="640" alt="Z-Vita"></p>

# Z-Vita

**An unofficial native PS Vita port of the PC game *Z* by The Bitmap Brothers (GOG version).**

Z-Vita ships **no game files and no game code**. You need your own copy of the game. A patcher turns
*your own* `Z.exe` into a native Vita version on your PC.

> 🤖 **Made with AI.** This project was created with AI (Claude). Paxrisen only contributed the ideas and tested on real hardware.

> Not affiliated with or endorsed by the rights holders. *Z* is a trademark of its respective owners.

🇩🇪 [Kurzanleitung auf Deutsch](#kurzanleitung-deutsch)

---

## Features

- Runs natively at the original game speed, with all 20 levels and the videos
- Original 1996 interface and modern interface, switchable at any time
- Four zoom steps and a smooth pointer
- Vita menu in English and German: assignable buttons, sticks, D-pad, touch
- 25 medals
- **Multiplayer for two Vitas** (red against blue, five maps): ad-hoc, same Wi-Fi, or Internet with a code
- **Text chat** with its own on-screen keyboard and **voice chat**; neither pauses the game

## Downloads

Everything is on the [Releases](https://github.com/Paxrisen/z-vita/releases) page.

| File | What it is |
|---|---|
| `Z-Vita-Patcher_1.0.zip` | **This is what you need.** Windows tool that builds the game VPK from your own `Z.exe`. |
| `Z-Vita-Info_1.0.vpk` | Optional. A small setup guide for the Vita (this is the VitaDB download). It is **not the game**. |

There is no ready-made game VPK, because it would contain code translated from the game.

## Requirements

**PS Vita**
- Firmware with HENkaku / Ensō, and [VitaShell](https://github.com/TheOfficialFloW/VitaShell)
- *Enable Unsafe Homebrew* switched on in HENkaku Settings
- `libshacccg.suprx` ([how to get it](https://cimmerian.gitbook.io/vita-troubleshooting-guide/shader-compiler/extract-libshacccg.suprx))

**PC (once, for the patcher)**
- Windows 10/11, 64-bit, at least 4 GB RAM, about 1 GB free disk space
- Internet on the first run (Python ~11 MB and VitaSDK ~150 MB are downloaded)
- Windows 11: **Smart App Control must be off** ([details](#smart-app-control-windows-11))

**Game**
- The **GOG version** of *Z*. Other versions are not supported; the patcher checks this.

## Installation

1. Download `Z-Vita-Patcher_1.0.zip` and extract it.
2. Double-click `Z-Vita-Patcher.bat` and select the `Z.exe` from your GOG game folder.
3. Wait 5–20 minutes. `Z-Vita_1.0.vpk` appears next to the `.bat`.
4. Install that VPK with VitaShell.
5. Copy the **complete** game folder to `ux0:data/Z/`, so that `ux0:data/Z/Z.exe` exists.
6. Start **Z-Vita**.

The VPK you built contains code from **your** `Z.exe`. It is for your own use only. **Please do not share it.**

## Controls (default)

| Input | Action |
|---|---|
| Left stick | Pointer |
| D-pad | Pointer, slow |
| Right stick | Scroll the map |
| Cross or L | Left mouse button |
| Circle or R | Right mouse button (short press deselects) |
| Triangle / Square | Zoom in / out |
| SELECT | Switch between original and modern interface |
| START | Pause menu |
| START + SELECT | Vita menu |
| Touchscreen | Tap = left click |
| SELECT + R | Multiplayer: text chat |
| SELECT + L | Multiplayer: microphone on/off |

All buttons can be changed in the Vita menu.

## Multiplayer

Both players need Z-Vita and their own game files, in the same version.

1. Main menu → **Vita Menu** → **Multiplayer**.
2. Choose the connection: **Ad-hoc**, **Same Wi-Fi** or **Internet**.
3. One player hosts, the other one searches (Internet: enters the host's code).
4. The host plays red and picks the map.

For Internet games the code contains your Internet address, so give it only to the person you play with.
If your router port is closed, both players exchange their codes. Mobile connections often do not work.

## Troubleshooting

- **The bubble only shows a guide:** that is `Z-Vita-Info`, not the game. Use the patcher.
- **"Z.exe not found or wrong version":** the game folder is not in `ux0:data/Z/`, or it is not the GOG version.
- **Patcher fails at "Building the VPK":** turn off Smart App Control, see below.
- **Anything else:** please attach `ux0:data/Z/z-vita.log` when you report a problem.

### Smart App Control (Windows 11)

Smart App Control blocks the unsigned VitaSDK tools.

- **Turn it off:** Windows Security → App & browser control → Smart App Control settings → **Off**
- **Turn it back on without reinstalling Windows** (unofficial, at your own risk): open Command Prompt as administrator, run the
  command and restart the PC

  ```bat
  reg add "HKLM\SYSTEM\CurrentControlSet\Control\CI\Policy" /v VerifiedAndReputablePolicyState /t REG_DWORD /d 1 /f
  ```

## Kurzanleitung (Deutsch)

1. `Z-Vita-Patcher_1.0.zip` von der [Release-Seite](https://github.com/Paxrisen/z-vita/releases) laden und entpacken (Windows 10/11, Smart App Control muss aus sein).
2. `Z-Vita-Patcher.bat` starten und die `Z.exe` deiner GOG-Fassung auswählen. Das dauert 5–20 Minuten.
3. Die erzeugte `Z-Vita_1.0.vpk` mit VitaShell installieren. Sie ist nur für dich, bitte nicht weitergeben.
4. Den kompletten Spielordner nach `ux0:data/Z/` kopieren. Auf der Vita wird außerdem `libshacccg.suprx` benötigt.

`Z-Vita-Info_1.0.vpk` ist nur eine Anleitung für die Vita, nicht das Spiel. Die Menüs in Z-Vita gibt es auf Deutsch.
Dieses Projekt wurde mit KI (Claude) erstellt; Paxrisen hat nur die Ideen beigesteuert und auf dem Gerät getestet.

## How it works

The patcher contains a static recompiler (`tools/recomp_z.py`). It translates the x86 code of your `Z.exe` into C and compiles it for
the Vita. Graphics run through vitaGL; sound, input, menus and networking are this project's own code. There is no emulator.
The multiplayer mode is the game's own network mode, which is disabled in the GOG version. See [docs/BUILDING.md](docs/BUILDING.md).

## Community

👉 **[Join the GameNexum Discord server](https://discord.gg/xkSFYMCgHH)**

## License

Z-Vita's own code: [MIT License](LICENSE). Third-party components: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

This repository contains no part of *Z*: no game data, no executable and no code generated from it. Please do not post such material
in issues or pull requests.
