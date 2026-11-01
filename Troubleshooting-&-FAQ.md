# Troubleshooting & FAQ

## Downloads suddenly fail on a site that worked before

**Cause:** outdated yt-dlp. **Fix:** [Update Manager](Update-Manager) → auto-update. This is the #1 issue with video downloaders.

## "yt-dlp not found" / app does not start (manual install)

Place `yt-dlp.exe` in `Binaries/` or set `YTDLP_PATH`. No yt-dlp, no download — by design.

## Installer flagged as corrupted / blocked

Place the .exe file inside a compressed archive, then run the installer directly from the archive without extracting it.(see [Installation](Installation)). Always keep the official release source.

## Port 5000 already in use

The server is fixed to `127.0.0.1:5000` (automatic port fallback is on the Roadmap). Close the conflicting app or free port 5000, then relaunch.

## Very slow downloads / connection drops

MARIHAR already forces IPv4, long timeouts and infinite fragment retries. If still slow, check firewall/antivirus interference with the `Binaries/` executables and allow them on private networks.

## Audio-only MP3 not produced

FFmpeg must be present in `Binaries/` (audio extraction/merging needs it).

## Why does MARIHAR not verify TLS certificates for media hosts?

The download calls use yt-dlp with certificate-check disabled to work on machines with minimal/enterprise certificate stores. It is consciously documented and listed on the [Roadmap](https://github.com/MariharRM/MARIHAR#roadmap) for review.

## Where do my files go?

`Downloads` (`Téléchargements` on French Windows) unless another folder was picked. History & settings live in `%LOCALAPPDATA%\MARIHAR\`.

## Still stuck?

Search then open an issue: https://github.com/MariharRM/MARIHAR/issues/new/choose
(Bug Report / Question forms exist — please include MARIHAR & Windows versions and console log excerpts.)
