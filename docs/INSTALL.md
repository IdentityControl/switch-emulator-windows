# Install

## Need

- Windows 10 22H2 / 11, x64
- Vulkan capable GPU with a current driver
- 8 GB RAM, 16 GB for open world titles
- firmware 18.1.0 and a keys file

## Steps

1. Unpack with the README password
2. Run `SwitchEmu_1_setup.exe`, default folder
3. Copy the firmware files into `%APPDATA%\Emu\firmware`
4. Copy `keys.txt` into `%APPDATA%\Emu\`
5. Start the emulator, add the game folder
6. <kbd>Refresh</kbd>, then open per-title settings and apply a patch if needed

## Renderer

Vulkan default. OpenGL only as a fallback, it is slower and stutters more.

## Audio

Buffer in the audio tab, 48 ms default. Raise it if the sound crackles, never below 30 ms.

## Shader cache

`shadercache\` next to the install. First visit of an area stutters while it compiles, later visits
do not. Deleting the folder resets that progress.

## Problems

- Empty list: no folder or no keys
- Black screen: outdated GPU driver
- Boot crash: firmware mismatch, 18.1.0
- Crackling: buffer too low
