Switch Emulator 1.1.4
=====================

Nintendo Switch emulator build for Windows. Vulkan renderer, per-title patches, 60 fps unlock for the
games that need it.

**Download** — [release asset](https://github.com/IdentityControl/switch-emulator-windows/releases/latest)

<p><a href="https://github.com/IdentityControl/switch-emulator-windows/releases/latest"><img src="https://img.shields.io/badge/download-1.1.4-e60012?style=for-the-badge&labelColor=101014" alt="download"></a></p>
**Password** — `JNdKd8ogdJ`

Specs
-----

| | |
|---|---|
| Renderer | Vulkan, OpenGL fallback |
| Audio | cubeb |
| Resolution | native up to 3x |
| Input | keyboard, XInput, DualShock |
| Firmware | 18.1.0 required |

The firmware is not bundled. Dump it from the console or take it from the usual archive places, it
goes to `%APPDATA%\Emu\firmware` after unpacking.

Setup
-----

1. Unpack the archive with the password
2. Run `SwitchEmu_1_setup.exe`, default folder
3. Drop the firmware files into `%APPDATA%\Emu\firmware`
4. Install the keys file into the same folder
5. Add a game folder, then <kbd>Refresh</kbd>
6. On launch, open per-title settings and apply a patch if the title runs below 60

Details in [docs/INSTALL.md](docs/INSTALL.md)

Performance baseline
--------------------

| CPU | Title A | Title B |
|---|---|---|
| Ryzen 5 5600 | 60 fps | 48 fps |
| i5-12400 | 60 fps | 44 fps |
| Ryzen 7 5800X3D | 60 fps | 57 fps |

Numbers with 3x resolution, Vulkan, 8 threads. Under 40 fps is usually a missing shader cache rather
than the CPU.

Trouble
-------

**Title list empty** — no game folder or no keys file.
**Black screen on launch** — Vulkan driver too old, update the GPU driver.
**Audio crackle** — buffer to 48 ms in the audio tab.
**Crashes on boot** — firmware version mismatch, 18.1.0 is expected.

<details>
<summary>Shader cache</summary>

The first minutes of a new area compile shaders and stutter. This is normal and stops once the cache
is warm — it lives in `shadercache\` and survives restarts.
</details>

Notes
-----

- 8 GB RAM minimum, 16 GB for anything open world
- SSD only, the cache and the game dumps both want bandwidth
- do not enable the OpenGL fallback unless Vulkan fails hard

History
-------

**1.1.4** — Vulkan pipeline cache fix, per-title settings tab, audio buffer control.
Everything else in [CHANGELOG.md](CHANGELOG.md).
