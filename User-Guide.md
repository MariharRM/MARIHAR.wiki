# User Guide

## 1. Finding content

### By URL
Paste a direct link to a video, audio page or playlist. Supported: any site handled by yt-dlp (see [Supported Platforms](Supported-Platforms)).

### By title (search)
You don't need a URL — type keywords. MARIHAR detects non-URL input and runs a **yt-dlp search** (top 20 results by default) on the selected platform. The **Search mode** dropdown lets you choose the target.

### Playlists
When the URL is a playlist, MARIHAR lists the entries so you can select which videos to download, instead of taking everything.

## 2. Formats

After analysis, a table shows available formats (resolution, codec, file size when known). Choose video quality, or **audio only** (MP3/M4A extraction thanks to FFmpeg).

## 3. Subtitles

- Enable subtitle embedding/selection per download.
- MARIHAR can generate a subtitle preview image before downloading.

## 4. Advanced options

- **Section download** — download only a time range of a long video (`--download-sections`).
- **Thumbnail embedding** — keep the video thumbnail inside the file.

## 5. Managing downloads

- Each download is a **card** with live progress, speed, ETA.
- **Pause / Resume** — interrupt a download and continue later (partial files are kept, yt-dlp resumes them).
- **Cancel** — stop a download; **Cancel all** stops everything.
- Completed files are reachable from the interface (open folder / get file).

## 6. History

The app keeps the last **100** operations in a local history (`%LOCALAPPDATA%\MARIHAR\history.json`). Entries can be removed individually or all at once. History never leaves your machine.

## 7. Built-in guide & languages

The in-app guide (button in the interface) walks through 5 steps and includes an FAQ; the whole UI is localized in **fr, en, it, mg**.
