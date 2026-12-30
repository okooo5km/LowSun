<p align="center"><img src="images/icon.png" width="128" alt="Low Sun"></p>
<h1 align="center">Low Sun for Mac and Windows</h1>
<p align="center">Native editions of the downhill longboard game <a href="https://claude.ai/artifact/Ad1AgixsAzWAp4y6p6zkCA">Low Sun</a>.</p>
<p align="center"><a href="https://github.com/okooo5km/LowSun/releases/latest"><b>Download the latest release</b></a></p>
<p align="center">English · <a href="README.zh-CN.md">简体中文</a></p>

![Low Sun](images/screenshot.webp)

## Credits

**The original game is by [Brandon Galang (@brandongalang)](https://x.com/brandongalang).** It was built with Claude Opus 5.6 as a WebGPU game and published as a public Claude Artifact that runs in the browser.

- Play the original in your browser: [claude.ai/artifact/Ad1AgixsAzWAp4y6p6zkCA](https://claude.ai/artifact/Ad1AgixsAzWAp4y6p6zkCA)
- The original post: [x.com/brandongalang/status/2135105706399613052](https://x.com/brandongalang/status/2135105706399613052)

The Mac and Windows editions are by [@okooo5km](https://x.com/okooo5km). They are unofficial fan ports: the Mac edition is written in Swift and Metal, the Windows edition in C++ and Direct3D 12. The Coast, Canyon and Forest courses, the characters and the sounds come from the original and belong to its author. Twenty-Two Bends is a course we added, built partly with the original's materials. This project is not affiliated with or endorsed by Brandon Galang or Anthropic. If you are the author and would like anything changed or taken down, please open an issue.

## What the native editions add

- Twenty-Two Bends, a new course through a stone forest in Gansu, China
- Ghost race: chase a see-through version of your own fastest run
- Sign in to sync your best time, top score and fastest ghost for each course across Mac and Windows
- Updates inside the game: download while you ride, restart when you like
- An optional online leaderboard, also at [lowsun.5km.tech](https://lowsun.5km.tech)
- 4K and high refresh rate displays, with upscaling and dynamic resolution
- Windowed and full screen, plus a borderless mode on Mac
- Graphics, sound and control settings, and a performance overlay
- Keyboard and game controllers, with button icons that match your controller
- English and Simplified Chinese

## Install

**Mac** — Open [LowSun.dmg](https://github.com/okooo5km/LowSun/releases/latest/download/LowSun.dmg) and drag the app to Applications. The app is signed and notarized.

**Windows**

- **Installer (recommended)** — Run [LowSun-Setup.exe](https://github.com/okooo5km/LowSun/releases/latest/download/LowSun-Setup.exe), then launch Low Sun from the Start menu. The default location, `%LOCALAPPDATA%\Programs\Low Sun`, needs no administrator rights. Uninstall from Settings → Apps. Your records, ghost recordings and settings are kept by default.
- **Portable ZIP** — Extract [LowSun-Windows-x64.zip](https://github.com/okooo5km/LowSun/releases/latest/download/LowSun-Windows-x64.zip) to a folder you can write to, then run `LowSun.exe`. Keep the whole folder together so in-game updates work.

Both versions use the same saves. Close the game before reinstalling. The installer and game are unsigned. If Windows shows “Windows protected your PC”, verify the file’s SHA-256 against the [release page](https://github.com/okooo5km/LowSun/releases/latest) before choosing **More info → Run anyway**.

## Requirements

| | Mac | Windows |
|---|---|---|
| System | macOS 26 or later | Windows 10 21H2 or later, 64-bit |
| Hardware | Apple silicon | DirectX 12 graphics card (feature level 12_0) |
| Tested on | M5 Pro, M1 Pro | RTX 3070, RX 7900 XT |

These are the machines we tested on, not limits of the game. Both PCs reached the refresh rate of their displays, so they may well run faster on a higher-refresh one. The picture is upscaled to the output resolution.

| Our test machine | Output | Average |
|---|---|---|
| MacBook Pro 14-inch, M1 Pro (Medium preset) | 3024×1964, 120 Hz | 103–117 fps |
| RTX 3070 (default settings) | 3840×2400, 60 Hz | 60 fps |
| RX 7900 XT (default settings) | 3840×2160, 120 Hz | 120 fps |

For a sharper picture on M1 and M2, pick the High preset or limit the frame rate to 60.

## Controls

| Action | Keys |
|---|---|
| Steer | ← → or A D |
| Tuck for speed | ↑ or W |
| Slide | Space, Shift, ↓ or S |
| Ghost race on or off | G |
| See the update, when there is one | U |
| Restart | R |
| Pause | Esc or P |
| Hide the HUD | H |
| Performance overlay | F |
| Full screen | Mac: ⌃⌘F or ⌥Return · Windows: Alt+Enter |

Keys can be changed in Settings. On the course screen, ← → changes course, Q and E change map, Space always starts the ride and Return presses the highlighted button.

Game controllers work on both. The game recognizes Xbox, PlayStation and Nintendo controllers and shows matching button icons; if it guesses wrong, pick yours in Settings → Controls. With Nintendo icons, the right A confirms and the lower B goes back.

The only controller we have played with is a GameSir Nova 2 Lite in Xbox mode over its wireless receiver. Since 1.2 the Windows edition also reads PS4, PS5 and Switch Pro controllers directly, but we have only tested that in simulation. If a controller misbehaves on Windows, run `LowSun.exe --no-hid` to use Xbox-style controllers only, and please open an issue.

## Notes for Windows

- No frame generation and no borderless mode.
- The first ride on each course takes a few seconds longer to load while the graphics driver prepares its shaders.
- Not tested yet: HDR displays, plugging displays in and out, sleep and wake, Intel graphics and older AMD cards.
- Settings and best times are in `%APPDATA%\LowSun`; logs and crash reports are in `%LOCALAPPDATA%\LowSun` and stay on your PC.

## Leaderboard and privacy

Signing in is optional. The code is sent by email, and our database keeps only a salted hash of the address. Your nickname, avatar, platform and best results are public. Starting with 1.3.1, signing in uploads your fastest valid ghost for each course to your account so you can race it on other devices. Only you can access these recordings. Guest recordings stay on the device.

The source code is not published yet.
