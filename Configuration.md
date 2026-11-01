# Configuration

## Where MARIHAR stores things

| What | Where |
|---|---|
| Settings (custom yt-dlp path) | `%LOCALAPPDATA%\MARIHAR\config.json` |
| Download history (max 100) | `%LOCALAPPDATA%\MARIHAR\history.json` |
| Downloaded files | your `Downloads` / `Téléchargements` folder (or folder picked per download) |
| Bundled binaries | `Binaries/` in the installation |

## Environment variables (running from source)

| Variable | Effect |
|---|---|
| `YTDLP_PATH` | Use a specific yt-dlp executable (otherwise the bundled one) |
| `DENO_PATH` | Use a specific deno executable |
| `LOCALAPPDATA` | Relocates the `MARIHAR` data folder |

> ⚠️ `.env.example` also lists `FLASK_PORT`, `FLASK_DEBUG` and `DOWNLOADS_DIR`. These are **not implemented yet** — the server port is currently fixed to 5000 and the downloads folder is auto-detected. Making `.env` fully functional is on the [project Roadmap](https://github.com/MariharRM/MARIHAR#roadmap).

## Interface preferences

Theme (Dark/Light) and language (fr/en/it/mg) are stored by the interface itself — clearing browser/WebView data resets them.

## Network behavior (why some flags are hard-coded)

For maximum compatibility on Windows machines, downloads force **IPv4**, use generous timeouts, infinite retries for fragments, and skip unavailable fragments. This is why MARIHAR survives unstable connections — and explains the TLS note in the FAQ.
