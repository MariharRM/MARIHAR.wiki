# Developer Guide

## Architecture

```
Desktop window (PyWebView)          Browser mode alternative
        │  Backend/desktop_app.py    Backend/desktop_app_browser.py
        │  + splash_screen.py
        ▼
Local Flask server 127.0.0.1:5000   Backend/app.py (~900 lines)
        │  serves Frontend/ (index.html + static css/js/translations)
        ▼
Download engine  Backend/ytdlp_service.py (~2500 lines)
        │  spawns yt-dlp subprocess per task (thread-safe task dict)
        ▼
External binaries in Binaries/:  yt-dlp.exe · ffmpeg.exe/ffprobe.exe · deno.exe
```

- `Backend/ytdlp_wrapper.py` — locates binaries at runtime.
- Analysis and downloads run as **separate tasks** (`task_id`), each with its own progress polling and cancel/pause control.
- The frontend is vanilla JS: `app.js` (~4300 lines), `localization.js`, `theme-toggle.js`.

## REST API (Flask, all local)

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/analyze` | POST | Analyze URL/search (returns task) |
| `/api/analyze/progress/<task_id>` | GET | Poll analysis |
| `/api/analyze/cancel/<task_id>` | POST | Cancel analysis |
| `/api/download` | POST | Start single download |
| `/api/download/playlist` | POST | Start playlist download |
| `/api/progress/<task_id>` | GET | Download progress |
| `/api/pause/<task_id>` · `/api/resume/<task_id>` | POST | Pause / resume |
| `/api/cancel/<task_id>` | POST | Cancel task |
| `/api/downloads` · `/api/download-file` | GET | List / serve downloaded files |
| `/api/select-folder` | GET | Native folder picker |
| `/api/preview_subtitle` | POST | Subtitle preview image |
| `/api/history` (GET/POST/DELETE) | — | History management (100 max) |
| `/api/ytdlp/*` | GET/POST | Update Manager (see [Update Manager](Update-Manager)) |

## Running from source

```bash
git clone https://github.com/MariharRM/MARIHAR.git
cd MARIHAR
python -m venv venv && venv\Scripts\activate
pip install -r Dependencies\requirements.txt
python Backend\app.py          # → http://127.0.0.1:5000
```

Desktop window: `pip install -r Dependencies\requirements_desktop.txt` then `python Backend\desktop_app.py`.

**Animated intro videos are not in Git** (`.gitignore`): to see the intro, place `Left.mp4`, `marihar_title.mp4`, `Right.mp4` in `Frontend/static/` under exactly those names.

## Building the Windows executable

1. **Python 3.12 required** at a known location (hard-coded lookup in `Installation/build_desktop.bat`).
2. Run `Installation\build_desktop.bat` → PyInstaller uses `MARIHAR.spec` and bundles `Binaries/*`.
3. Build the installer with **Inno Setup** compiling `Installation\marihar_installer.iss` → `Installation/installer_output/MARIHAR_Setup_v1.0.0.exe`.

## Code conventions

Python PEP8-ish, comments in French in the backend; UI strings go through `translations/*.json` — **update all 4 language files** when adding user-facing text (see the pull request template checklist).
