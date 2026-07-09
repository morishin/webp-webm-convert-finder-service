# webp-webm-convert-finder-service

A macOS Finder Service that converts images and videos to WebP / WebM
directly from the right-click menu — no app to open, no terminal required.

- Images (`jpg` `jpeg` `png` `tiff` `bmp`) and animated GIFs → **WebP**
- Videos (`mov` `mp4` `m4v` `avi` `mkv` `webm`) → **WebM** (VP9 + Opus), with a size
  prompt (`normal` / `small` (720p) / `tiny` (480p))
- Only shows up for image/video files — not for every file in Finder
- Output is written next to the source file with the same basename; the
  source file is never modified or deleted
- Shows a notification with each file's before → after size when done
- Supports converting multiple selected files at once

<img width="523" height="436" alt="スクリーンショット 2026-07-09 14 36 11" src="https://github.com/user-attachments/assets/cc4ecd1c-0519-478f-a540-fc2da5adcab1" /> <img width="452" height="311" alt="スクリーンショット 2026-07-09 14 36 28" src="https://github.com/user-attachments/assets/ffdc6acb-f981-4c7d-8416-257c1c9858dd" />

## Requirements


`cwebp`, `gif2webp`, and `ffmpeg` must be installed somewhere on `PATH`.
Finder runs Services in a shell that doesn't source `~/.zshrc` or
`~/.zprofile`, so the Service's script sets its own `PATH` covering the
usual install locations. If yours are somewhere else, add that directory to
the `export PATH=...` line in
`convert-to-webp-webm.workflow/Contents/document.wflow`. If a required tool
can't be found, the Service shows a notification telling you what's missing
instead of silently failing.

## Install

1. Download or clone this repository.
2. Copy `convert-to-webp-webm.workflow` into `~/Library/Services/`:

   ```sh
   cp -R convert-to-webp-webm.workflow ~/Library/Services/
   ```
3. If it doesn't show up in Finder's right-click menu right away, restart
   Finder:

   ```sh
   killall Finder
   ```
4. If it's still hidden, check System Settings → Keyboard → Keyboard
   Shortcuts → Services and make sure it's enabled there.

## Usage

Right-click one or more image/video files in Finder and choose **Convert to
WebP & WebM**. It shows up directly in the context menu, or — if you have
many Services installed — under the "Services" submenu instead. If any
selected file is a video, you'll be asked to pick an output size before
conversion starts.

If it ends up buried under "Services", you can disable Services you don't
need in System Settings → Keyboard → Keyboard Shortcuts → Services to keep
this one visible at the top level.

## Uninstall

```sh
rm -rf ~/Library/Services/convert-to-webp-webm.workflow
killall Finder
```
