# regmsg licence

<!-- SPDX-License-Identifier: LicenseRef-regmsg -->

**Licence identifier:** `LicenseRef-regmsg` (proprietary, with open-source parts listed in section 2). There is no SPDX licence for it, so GitHub lists this file as "Other".

Copyright (c) 2025-2026 the REG-Linux authors (Romain Tisserand,
Carlos Martins), except the parts listed in section 2.

This file covers regmsg as REG-Linux ships it, in REG-Linux images and in
the release archives published at
https://github.com/REG-Linux/regmsg-binaries. It contains parts under
different licences. They are listed below.

## 1. Proprietary components

- `/usr/bin/regmsgd`
- `/usr/bin/regmsg`
- `/usr/bin/regmsg_shell`
- the launch generators and controller action tables,
  `/usr/share/regmsg/launcher/generators/**`

These components are proprietary. The source code of the programs is not
published. The launch generators (Lua scripts) and the action tables (JSON) ship
in readable form, but they are covered by this licence all the same.

You may:

- install and use these components on a device running REG-Linux;
- customise your own system in any way, for your own use: change the
  launch generators and action tables, the init scripts, the boot
  splash, themes and any other software on it, and modify or replace
  these components themselves (see section 3 for the one effect this
  has);
- redistribute these components unmodified, only as part of an official
  REG-Linux image or from an official REG-Linux repository (such as
  https://github.com/REG-Linux/regmsg-binaries), provided this file goes
  with them.

You may not:

- distribute these components in any other way, including inside a
  modified or third-party system image, even unmodified;
- distribute modified copies of them, including modified launch
  generators or action tables;
- sell these components on their own.

This licence does not take away any right you have by law. That includes
the right to observe, study and test how a program works, and to
decompile it for interoperability, under EU Directive 2009/24/EC
(Articles 5(3), 6) and the UK CDPA 1988 (ss. 50B, 50BA).

## 2. Open-source components

| Path | Licence | Notice |
|------|---------|--------|
| `/usr/lib/libdrmhook.so`, and regmsg's original code inside `regmsgd`, `regmsg` and `regmsg_shell` (display management, IPC server, Wi-Fi, command-line client and shell) | MIT | `/usr/share/regmsg/THIRD_PARTY_LICENSES` |
| `/etc/init.d/S06regmsgd` | MIT | The file itself |
| Rust crates and the bundled Lua 5.4 interpreter and jemalloc allocator, statically linked into the binaries | MIT, Apache-2.0, BSD, ISC, Zlib, Unicode-3.0, CDLA-Permissive-2.0 and others | `/usr/share/regmsg/THIRD_PARTY_LICENSES` |

Each of these components is under its own licence. Nothing in section 1
restricts them.

## 3. Self-check

`regmsgd` checks a hash of its own executable when it starts, and that
it runs from `/usr/bin/regmsgd`. If the executable has been modified or
runs from anywhere else, the REG-Linux ScreenScraper and
RetroAchievements application credentials built into it stay locked,
and the daemon logs a warning saying so: scraping from ScreenScraper and
the frontend's RetroAchievements screens stop working. Everything else,
including launching games, other scraping sources and achievements
inside the emulators, works as usual.

Nothing else is checked: changing generators, init scripts, the splash
screen or any other file on the system has no effect. The daemon does
not delete, encrypt or upload anything, and never contacts a server to
make this decision.

## 4. No warranty

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
IN NO EVENT SHALL THE AUTHORS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
DEALINGS IN THE SOFTWARE.
