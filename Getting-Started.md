# Getting Started

## First launch

1. Start MARIHAR. A splash screen (logo + animated title) appears while the local Flask server boots.
2. The main window (desktop WebView) opens on the home screen with the animated intro. Click to enter the application.
3. The app runs entirely on your machine — the interface is served by a local web server bound to `127.0.0.1:5000`. No account, no phone-home.

## The interface

- **Input bar** — paste a video/playlist URL, or type search keywords.
- **Search mode** — choose how titles are searched (YouTube, etc.).
- **Results panel** — detected videos/formats appear here.
- **Downloads panel** — live cards with progress bar, speed and ETA, pause and cancel buttons, plus a console log of yt-dlp output.
- **User Guide (in-app)** — a built-in step-by-step tutorial (5 steps) with an FAQ section, available in 4 languages: French, English, Italian and Malagasy.
- **Theme** — Dark / Light toggle, choice is remembered.

## Your first download in 4 steps

1. Paste a URL (or type a title and pick a search mode).
2. Click **Analyze** — wait for formats to be listed.
3. Select a format (video quality or audio only); optionally subtitles.
4. Click **Download** and watch progress in the Downloads panel.

Files land in your **Downloads** folder by default (`Downloads` or `Téléchargements`) — changeable per download via the folder picker. See [User Guide](User-Guide) for everything else.
