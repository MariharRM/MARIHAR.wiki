# Update Manager

Video platforms change constantly. **When downloads suddenly fail, in most cases yt-dlp is outdated** — updating it takes seconds.

## Updating yt-dlp

### Automatic (recommended)

Open **Update Manager** in the app and trigger the auto-update: MARIHAR runs the built-in `yt-dlp -U` self-update on the bundled binary. No download from the browser needed.

### Manual

1. Download the latest `yt-dlp.exe` from [yt-dlp releases](https://github.com/yt-dlp/yt-dlp/releases).
2. Replace `yt-dlp.exe` inside the installation's `Binaries/` folder.
3. Restart MARIHAR.

> The application **does not work at all** if yt-dlp is missing.

## Custom yt-dlp path

If you prefer to use your own yt-dlp binary (e.g., the `yt-dlp` Python package or a nightly build), set its path in the Update Manager — stored in `%LOCALAPPDATA%\MARIHAR\config.json` under `custom_ytdlp_path`. **Reset to default** puts back the bundled binary.

## Technical note

Under the hood the app exposes these endpoints for the Update Manager: `POST /api/ytdlp/update-auto`, `POST /api/ytdlp/custom-ytdlp-path`, `POST /api/ytdlp/reset-to-default`, `GET /api/ytdlp/config`.
