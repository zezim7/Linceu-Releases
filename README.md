# Linceu Performance Monitor

English · [Português (Brasil)](README.pt-BR.md)

Linceu is a Windows desktop app for tracking how games run on your PC. Watch frame times and hardware temperatures while you play, record a session to investigate stutter, or tune the fan curves on supported hardware.

**[Download for Windows x64](https://github.com/zezim7/Linceu-Releases/releases/latest/download/Linceu-Setup-win-x64.exe)** · [Portable ZIP](https://github.com/zezim7/Linceu-Releases/releases/latest/download/Linceu-Performance-Monitor-win-x64.zip) · [All releases](https://github.com/zezim7/Linceu-Releases/releases)

![Linceu dashboard showing FPS, frame times and GPU readings as live graphs](images/dashboard-en.png)

*The dashboard shows a session in demo mode.*

## While you play

- **See when a game stutters.** Follow the frame-time graph alongside average FPS, 1% lows and 0.1% lows. Press `Ctrl + Shift + O` to show or hide your selected metrics over a borderless game window. [View the in-game overlay](images/overlay.png)
- **Find what changed between runs.** Press `Ctrl + Shift + L` to start or stop a CSV recording. Enable session history to compare two runs after changing a graphics setting.
- **Track hardware load.** Watch CPU and GPU usage, temperatures, RAM and VRAM. The optional Processes view breaks down GPU usage and video memory by application. Available readings depend on your hardware.
- **Tune the cooling.** Set a temperature curve for the GPU or supported motherboard fan headers. Fan control is off by default. Save your curves and overlay settings together in a profile. [View the fan curve editor](images/fans-en.png)

## Getting started

1. On **Windows 10 version 2004 or later, or Windows 11 (x64)**, run the installer linked above. For the portable edition, extract the entire ZIP and open `Linceu.exe`. Keep the `PresentMon` folder beside it. The .NET runtime is included.
2. Windows asks for administrator access so Linceu can capture frame data and read hardware sensors. Open a game and choose which metrics to show under **Tracking**.
3. For CPU temperature and power readings or motherboard fan control on supported systems, install the optional PawnIO driver from Linceu’s hardware settings.

The desktop app can check this repository for updates and asks for confirmation before downloading and running an installer. The latest release includes [SHA-256 checksums](https://github.com/zezim7/Linceu-Releases/releases/latest/download/SHA256SUMS.txt) for the installer and the portable ZIP.

Created by Gabriel Lau.
