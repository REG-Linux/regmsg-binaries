# regmsg binaries

Prebuilt releases of **regmsg**, the REG-Linux system daemon (`regmsgd`)
and its clients (`regmsg`, `regmsg_shell`). regmsgd handles display,
audio, Wi-Fi, Bluetooth, system configuration, the game library, the
scraper and the emulator launcher.

regmsg was written for REG-Linux. It is **not open source**. Only the
binaries are published here. They are built for specific REG-Linux
versions and will not work anywhere else.

## What is open and what is not

| Component | Licence |
|-----------|---------|
| `regmsgd`, `regmsg`, `regmsg_shell` | Proprietary (`LicenseRef-regmsg`). See [LICENSE.md](LICENSE.md) |
| Lua launch generators and controller action tables (readable in each archive) | Proprietary. You may change them on your own device but not distribute modified copies. See [LICENSE.md](LICENSE.md) |
| `libdrmhook.so` (source in [`src/libdrmhook/`](src/libdrmhook/)), `S06regmsgd`, and regmsg's original code inside the programs | MIT |
| Crates, Lua 5.4 and jemalloc compiled into the binaries | Their own permissive licences |

Each archive carries the licence (`/usr/share/regmsg/LICENSE`) and the
notices of every open-source part (`/usr/share/regmsg/THIRD_PARTY_LICENSES`).

The rest of REG-Linux (kernel, Buildroot tree, board support, patches) is
GPL-2.0 or another open-source licence. Its source is published at
https://github.com/REG-Linux/REG-Linux.

## Releases

Each release is tagged with the first 7 characters of the regmsg commit it
was built from (e.g. `2a27068`). It holds one archive per ABI family,
`reglinux-msg-<tag>-<cpu>.tar.xz`, which REG-Linux's `reglinux-msg`
package unpacks:

| Archive | Boards |
|---------|--------|
| `arm1176jzf_s` | armv6, musl |
| `cortex_a9` | armv7, musl (Cortex-A7/A9/A15/A17) |
| `cortex_a53` | aarch64, musl (Cortex-A35/A53) |
| `cortex_a72_a53` | aarch64, glibc, 4 KiB pages (Cortex-A55/A57/A72/A73/A75) |
| `cortex_a76_a55` | aarch64, glibc, ARMv8.2+ big cores, 4 or 16 KiB pages (Cortex-A76/X3, Apple) |
| `xburst` | mipsel, musl |
| `riscv` | riscv64, glibc |
| `x86_64` | x86-64, glibc |

They are built in Docker by regmsg's `tools/prebuilt/build.sh`. `xburst`
links against a sysroot built from REG-Linux, published here as the
`sysroot-xburst-*` releases. Older releases have 19 archives, one per CPU.

Older releases may be removed. Use the release your REG-Linux version
pins.

## Customising your system

You may customise your own REG-Linux system in any way, for your own use:
the launch generators and action tables, init scripts, the boot splash,
themes, any other software, and regmsg itself. What you may not do is
redistribute regmsg outside official REG-Linux images and official
REG-Linux repositories, or distribute modified copies. See
[LICENSE.md](LICENSE.md).

## Self-check

regmsgd checks a hash of its own executable when it starts, and that it
runs from `/usr/bin/regmsgd`. If the executable has been modified or runs
from anywhere else, the REG-Linux ScreenScraper and
RetroAchievements application credentials built into it stay locked, and
the daemon logs a warning saying so: scraping from ScreenScraper and the
frontend's RetroAchievements screens stop working. Everything else,
including launching games, other scraping sources and achievements inside
the emulators, works as usual.

Nothing else is checked. Changing the generators, init scripts, the boot
splash or any other file has no effect. regmsgd does not delete, encrypt
or upload anything, and never contacts a server to make this decision.
LICENSE.md section 3 says the same.
