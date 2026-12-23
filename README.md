**English** | [Русский](README.ru.md) | [Қазақша](README.kk.md)

# Screen Recorder DTL — your computer screen as an IP camera

A camera above the cash register or behind an operator can't clearly see what's on the monitor. **Screen Recorder DTL** solves this differently: the computer becomes a regular IP camera, and the screen image is recorded on the NVR together with all your other cameras.

**Free, for any number of computers, including use in organizations.**

**What it's for:** cash registers (was the receipt issued, voids, discounts), operators and call centers, warehouse and shipping, resolving disputes with customers.

**Why it's more convenient than other methods:** the screen and cameras are in one archive on one timeline, with no cloud or subscriptions and nothing extra to buy.

**Warning:** employees must be notified in advance that their screens are being recorded.

## Download

**[⬇ ScreenRecorderDTL-0.7.0.msi](https://github.com/dtl-kz/screen-recorder-dtl/releases/download/v0.7.0/ScreenRecorderDTL-0.7.0.msi)** (110 MB, Windows 10/11, 64-bit)

Get the latest version from [Releases](https://github.com/dtl-kz/screen-recorder-dtl/releases).

Official website: https://dtl.kz/screenrecorderdtl.html

## Features

- **Connects like a regular camera.** Works over ONVIF: Hikvision, HiWatch and other NVRs find the computer when searching for cameras. If your NVR doesn't support ONVIF, add the camera via RTSP.
- **Up to two monitors.** Each monitor appears as a separate camera on the NVR.
- **Runs on its own.** Starts with Windows as a service, even when no one is logged in.
- **Username and password access.**
- **Date, time and PC name** overlaid on the image; the mouse pointer is visible.
- **Motion recording.** The NVR receives an event whenever something changes on the screen.
- **Privacy masking.** Hide areas of the screen that shouldn't be recorded, such as personal data.
- **Screen lock.** Recording is not interrupted when the computer is locked and someone signs in to Windows again. A black "STREAM IS OFFLINE" frame may appear for 1–3 seconds at that moment. Optionally, a "Screen locked" caption and the PC name are shown instead of the lock screen.
- **Audio** from the computer or a microphone, optional.
- **Saves NVR storage.** While the picture is static, a 2560×1440 monitor takes about 3 GB per day. A second, lightweight stream is available for grid view; the size and quality of each stream are set separately.
- **Light on the computer.** Encodes video on the graphics card, or on the CPU if there isn't one.
- **Tray icon** shows the status and warns you if the picture is lost or the NVR stops pulling video.
- **Easy installation.** One installer, nothing else to install. Settings window in Russian, Kazakh and English.
- **Settings transfer.** Copy the settings to other computers with a single file, including during silent installation.
- **Random password on first install.** Each new installation gets its own password instead of one shared by everyone.
- **Manual updates only.** Check for updates from the tray icon menu; the program does not access the internet on its own.

## Screenshots

**Settings**

![Settings window](screenshots/settings-en.png)

**Status**

![Status window](screenshots/status-en.png)

**Help**

![Help window](screenshots/help-en.png)

**About**

![About window](screenshots/about-en.png)

## Installation

1. Download `ScreenRecorderDTL-<version>.msi` from [Releases](https://github.com/dtl-kz/screen-recorder-dtl/releases/latest).
2. Run it as administrator and follow the installer steps.
3. An icon appears next to the clock. Double-click it to open the Status window with the addresses for the NVR.
4. A random password for the NVR is created on installation. To see or change it, open Settings from the icon menu and tick "show".

Install a new version over the old one: your settings are kept.

**On many computers** — silently, as administrator. Save the settings file in the Settings window with the "Transfer settings" button.

```
start /wait msiexec /i ScreenRecorderDTL-<version>.msi /qn
"C:\Program Files\ScreenRecorderDTL\ScreenRecorderDTL.exe" import ScreenRecorderDTL-settings.json
```

## Adding it to an NVR

**Via ONVIF.** On the NVR: Camera → Add, protocol ONVIF, the computer's IP address, port 8080, the user name and password from the program's settings. Second monitor — same address and port, Channel No. 2.

**Via RTSP**, if the NVR does not connect over ONVIF (the menu may call it "RTSP", "Custom Protocol", "Generic" or "User-defined"):

```
rtsp://PC-IP-address:8554/screen1        first monitor
rtsp://PC-IP-address:8554/screen2        second monitor
rtsp://PC-IP-address:8554/screen1_sub    reduced stream
```

Same user name and password. Motion events and snapshots do not work over RTSP. Ready-made addresses are in the Status window.

## License

The program is free for any number of computers, including in organizations. It may be redistributed only free of charge and unmodified. The full text is in the license file installed with the program (Start → "Screen Recorder DTL — licenses").

**Important:** whoever installs the program is responsible for complying with personal data laws and employees' rights. Employees must be told in advance that their screen is being recorded.

## System requirements

| | Minimum | Recommended |
|---|---|---|
| Operating system | Windows 10 (version 1607 or later), 64-bit | Windows 10 22H2 or Windows 11, 64-bit |
| CPU | 2 cores | 4 cores |
| RAM | 4 GB | 8 GB |
| Graphics | Any, including integrated, with a driver installed | With H.264 hardware encoding (Intel HD Graphics 4th gen or newer, NVIDIA GeForce GTX 600 or newer, AMD Radeon HD 7000 or newer) |
| Disk space | 400 MB | 400 MB |
| Network | 100 Mbps to the NVR | 100 Mbps to the NVR |
| NVR | With ONVIF or RTSP support | Hikvision or HiWatch with ONVIF support |

## Third-party components

The program includes [FFmpeg](https://ffmpeg.org) (LGPL-3.0-or-later, [BtbN FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds), win64-lgpl variant, unmodified), [OpenH264](https://github.com/cisco/openh264) (BSD 2-Clause), [MediaMTX](https://github.com/bluenviron/mediamtx) (MIT) and [.NET 10](https://github.com/dotnet/runtime) (MIT). License texts are in the program's `licenses` folder. We will provide the complete source code of the included FFmpeg build free of charge on request for three years from the date you received the program.

## Contact

Suggestions and feedback: optdtlcam@gmail.com · [dtl.kz](https://dtl.kz) · Astana, Kazakhstan

---

© [DTL](https://dtl.kz)
