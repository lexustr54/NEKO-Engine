# NEKO Engine — desktop companions (voices by elevenlabs.io)

**Three little personalities that live on your Windows desktop.** A free, offline desktop companion engine with expressive chibi animation, independent affinity, Japanese dialogue and a local character Workshop.

[English](README.md) · [Türkçe](README.tr.md) · [Asset credits](ASSET_CREDITS.md)

![NEKO Engine — Mika, Rin and Yuki in motion](neko-showcase.gif)

## Meet your companions

| Mika · Tsundere | Rin · Yandere | Yuki · Dandere |
| --- | --- | --- |
| Pink-haired, lively and stubborn. | Watches the cursor and reacts to attention. | Shy, gentle and fond of books. |
| 30 Japanese lines | 17 Japanese lines | 15 Japanese lines |

## What's inside

- **Real desktop companions:** walking, dragging, falling, sitting on window ledges, climbing and exploring visible shortcuts.
- **Individual personalities:** affectionate, shy or jealous reactions, rate-limited interactions and independent affinity.
- **Life beyond clicking:** sleep with a blanket, read, drink, draw, find gifts, change outfits and visit an optional mini-home.
- **62 Japanese voice clips:** English and Turkish subtitles, adjustable voice volume and locally importable voice packs.
- **Local Workshop:** import/export data-only character packs, remix names and personalities, and share packs manually.
- **Privacy first:** no AI subscription, cloud service, telemetry or API key required for regular use.

## Getting started

**Requirements:** Windows 10/11 · Python 3.11–3.13 (64-bit). Initial dependency installation needs internet; regular use is offline.

1. Download the latest ZIP from [Releases](https://github.com/lexustr54/NEKO-Engine/releases).
2. Extract to a folder and run KURULUM.bat. This installs dependencies and runs setup tests.
3. Run CALISTIR.bat. Choose a companion in Studio and show them on your desktop.
4. Use the tray or Studio to hide, restore or exit NEKO.

| Action | Control |
| --- | --- |
| Show/hide companions | Ctrl + Alt + H |
| Open Studio | Ctrl + Alt + N |
| Touch or claim a gift | Left-click |
| Lift a companion | Drag the collar |
| Sit / stand | Right-click |
| Pin to a place | Shift + release |
| Restore Windows cursor | Studio → Restore cursor, or RESTORE_CURSOR.bat |

## How it works

A Python/PySide6 application with transparent companion windows, a deterministic behavior simulation, local sprite animation, offline WAV playback and JSON profile storage. NEKO reads desktop icon geometry where the Windows shell permits it; it does **not** read the files, open shortcuts, rename them or modify them. Manual shortcut markers are available if shell icon discovery fails.

All profile and affinity data is stored locally under %LOCALAPPDATA%/NekoEngine. Existing profile data remains compatible. Workshop packs contain only validated image and metadata files; no executable code or automatic downloads.

## Test status

66 automated tests pass in the Qt offscreen environment. The project owner has successfully tested the previous 0.5.4 build on Windows. Native icon discovery, system cursor behavior, multi-monitor DPI and new public cursor animation can vary across Windows installations.

## Credits and usage

NEKO Engine is free for personal, non-commercial use. Character art and cursors were made for the project. **Japanese voice audio generated with [elevenlabs.io](https://elevenlabs.io/)** is included for non-commercial use only. Read [asset credits and usage](ASSET_CREDITS.md) before reusing or distributing assets. No separate permissive source-code redistribution license has been selected.

If you find a bug or have an idea, open an issue. Contributions and feedback are welcome.
