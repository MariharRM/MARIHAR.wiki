# Installation

## Option A — Windows Installer (recommended)

1. Download `MARIHAR_Setup_v1.0.0.exe` from the [GitHub Releases page](https://github.com/MariharRM/MARIHAR/releases). The installer is large (≈ 500 MB) because it bundles everything: Python runtime, the app, FFmpeg, Deno and yt-dlp.
2. Run the installer and follow the wizard (Inno Setup).
3. Launch **MARIHAR** from the Start menu or desktop shortcut.

> **No extra tools required.** The only component that must stay fresh over time is **yt-dlp** — see [Update Manager](Update-Manager).

### If the download appears "corrupted"

Some browsers or antivirus tools flag large single-file installers. Workaround (also described in the release notes): put the `.exe` inside a `.zip` archive yourself, transfer/open the archive, extract, then run it.

## Option B — Manual installation (advanced users)

1. Make sure **Python 3.8+** is installed (`python --version`).
2. Clone the repository:
   `git clone https://github.com/MariharRM/MARIHAR.git`
3. Create and activate a virtual environment, then install web deps:
   `pip install -r Dependencies/requirements.txt`
4. Place the external binaries in `Binaries/` (see [`Binaries/README.md`](https://github.com/MariharRM/MARIHAR/blob/master/Binaries/README.md)):
   - `yt-dlp.exe` — yt-dlp GitHub releases
   - `ffmpeg.exe`, `ffplay.exe`, `ffprobe.exe` — ffmpeg.org
   - `deno.exe` — deno.land
5. Start the app: `python Backend/app.py` → open http://127.0.0.1:5000

The application will not work without yt-dlp; FFmpeg is required for audio extraction and format merging; Deno enables extra site extractors.

## Building from source (developers)

See [Developer Guide](Developer-Guide) — building the desktop executable requires **Python 3.12** and Inno Setup.
