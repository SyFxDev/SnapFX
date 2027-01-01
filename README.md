<h1 align="center"><img src="media/header.png" width="390" alt="SnapFX"></h1>

<p align="center"><strong>Capture a screenshot, record an MP4 or make a looping GIF on Windows.</strong><br>One portable app. No account needed. Your captures stay on your PC.</p>

<p align="center"><a href="https://github.com/SyFxDev/SnapFX/releases/latest/download/SnapFX.exe"><strong>↓ Download SnapFX for Windows x64</strong></a> &nbsp; · &nbsp; <a href="https://github.com/SyFxDev/SnapFX/releases/latest/download/SnapFX-Windows-x64.zip">Portable ZIP</a> &nbsp; · &nbsp; <a href="https://github.com/SyFxDev/SnapFX/releases/latest">Release notes</a></p>

## Watch SnapFX in action

| Preview | Play an intro |
| :---: | :--- |
| [![Meet SnapFX](media/snapfx.jpg)](https://syfx.dev/snapfx/#demo) | [**Meet SnapFX**](https://syfx.dev/snapfx/#demo) · 0:19<br>Capture a long page, copy text and pin a screenshot above your notes.<br>[Widescreen](media/snapfx.mp4) · [Vertical](media/snapfx-vertical.mp4) |
| [![Hide a location](media/snapfx-redact.jpg)](https://syfx.dev/snapfx/#redact) | [**Hide a location**](https://syfx.dev/snapfx/#redact) · 0:17<br>Point out the cabin, cover the coordinates and paste the edited shot.<br>[Widescreen](media/snapfx-redact.mp4) · [Vertical](media/snapfx-redact-vertical.mp4) |
| [![Separate audio tracks · Preview](media/snapfx-audio.jpg)](https://syfx.dev/snapfx/#audio) | [**Separate audio tracks · Preview**](https://syfx.dev/snapfx/#audio) · 0:17<br>Record the mic and screen separately, then lower the music in an editor.<br>[Widescreen](media/snapfx-audio.mp4) · [Vertical](media/snapfx-audio-vertical.mp4) |

Separate audio tracks are a preview. In v0.3.3, SnapFX mixes system sound and your microphone into one track.

## Quick start

1. Download **SnapFX.exe** to a folder you can write to. For the illustrated guide, download and extract the ZIP.
2. Run **SnapFX.exe**, press **Ctrl + Shift + 7** and drag across part of your screen.
3. Add an arrow or hide private details, then select **Copy** or **Save**. Choose **Pin** to keep the image above your work.

| Region screenshot | Start or stop video | Start or stop GIF |
| :---: | :---: | :---: |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>7</kbd> | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>8</kbd> | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>9</kbd> |

Use the number row. Click a shortcut on its tab to change it. **Minimize** keeps shortcuts active in the tray. **Quit** closes SnapFX.

## Updates

**Coming from v0.3.2 or earlier?** Quit SnapFX and replace the old EXE once. Starting with v0.3.3, SnapFX checks GitHub for stable releases after launch and every six hours while running.

Open **Screenshot → ⚙ → Check for updates** any time. Use the same menu to turn off automatic checks. When an update appears, choose **Update** to download it. SnapFX verifies the file size and SHA-256 against GitHub. Save any open edits or pins, then choose **Restart to update**. Settings and saved captures stay in place.

## Capture and edit

<p align="center"><img src="media/editor.png" width="940" alt="SnapFX editor with an arrow pointing to a cabin beside a mountain lake"></p>

- **Capture** a region, a visible window or all connected screens. For a long page, select **Scrolling**, scroll down about half a screen at a time and choose **Add frame** after each step.
- **Annotate** with arrows, text and numbered steps. Check redactions before sharing. If you enable **Auto-save PNGs**, the original is saved before edits.
- **Copy text** from an image with offline Windows OCR, or press **C** during region selection to copy a pixel’s hex color.

| Screenshot | Video | GIF |
| :---: | :---: | :---: |
| [![Screenshot controls](media/preview.png)](media/preview.png) | [![Video and audio settings](media/video.png)](media/video.png) | [![GIF settings](media/gif.png)](media/gif.png) |

## Record your screen

Choose **Video** or **GIF**, then select a region, a window or the full desktop. Keep the area visible while recording. Use the floating controls to pause or resume. Press the same shortcut again to stop and save. Select **Open captures** to find your files.

- **MP4** supports H.264 video at 24, 30 or 60 fps. Enable system sound and the microphone independently or together. Both start off.
- **GIF** records silent loops. Choose the width, frame rate and duration, or stop manually.

## Requirements and feedback

SnapFX runs on 64-bit Windows 10 and 11. Windows N needs the Media Feature Pack for MP4. Offline text recognition needs the relevant Windows OCR language pack. This build is unsigned, so Windows may show an unknown publisher warning. [Download SHA-256 checksums](https://github.com/SyFxDev/SnapFX/releases/latest/download/SnapFX-SHA256.txt).

I build SnapFX as part of [SyFx](https://syfx.dev/). If you run into a problem, [open an issue](https://github.com/SyFxDev/SnapFX/issues) with your Windows version, capture mode and the steps that led to it. Leave private details out of screenshots.

This repository hosts downloads, documentation and demos. The app source is private. [Third-party notices](THIRD-PARTY-NOTICES.txt)

