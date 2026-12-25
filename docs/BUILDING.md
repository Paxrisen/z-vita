# Building from source

You need Linux, [VitaSDK](https://vitasdk.org) with the packages vitaGL, vitaShaRK, SceShaccCgExt, math-neon, libvorbis and libogg,
Python 3 with `capstone` and `pefile`, and your own GOG `Z.exe`.

```sh
export VITASDK=/usr/local/vitasdk PATH=$VITASDK/bin:$PATH

# game VPK for your own use (contains translated game code: never share it, never commit gen/)
python3 tools/recomp_z.py /path/to/Z.exe gen
cmake -S . -B build/vita -DZ_VER=1.0 && cmake --build build/vita

# patcher ZIP (contains no game code; needs build/vita)
tools/make_patcher.sh

# setup guide VPK (contains no game code)
cmake -S info -B build/info && cmake --build build/info
```

`info/make_screens.py` redraws the screens of the setup guide (needs google-chrome, Pillow and qrcode).

## Overview

| Path | Content |
|---|---|
| `tools/recomp_z.py` | static recompiler x86 → C |
| `src/z_core.c`, `z_libc.c`, `z_sdl.c`, `z_gl.c` | replacements for the C library, SDL and OpenGL as used by the game |
| `src/z_port.c`, `z_input.c`, `z_menu.c`, `z_ui.c` | zoom, controls, Vita menu, original interface |
| `src/z_net.c`, `z_vnet.c`, `z_chat.c` | multiplayer, connection, text and voice chat |
| `patcher/` | Windows patcher |
| `info/` | setup guide VPK |

Development notes (German): [Paxrisen/ZProjectVita](https://github.com/Paxrisen/ZProjectVita).
