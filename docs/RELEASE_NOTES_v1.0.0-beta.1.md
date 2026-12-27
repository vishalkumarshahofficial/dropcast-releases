# Dropcast 1.0.0 Beta 1 (`v1.0.0-beta.1`)

**Drop it. Watch it. Keep working.**

First public beta of Dropcast — a lightweight macOS menu bar app that casts local movies and audio directly to your Android TV or Chromecast.

> **Beta Playback Limit**: Each movie can be cast for **10 minutes of active playback per 24 hours** (pausing and buffering do not count). Your playback position is saved when the limit is reached. Full-length casting will require a paid license once version 1.0 ships (payments are not available in this beta).

## What's Included
- **Drag & Drop to Menu Bar**: Drag a video/audio file onto the Dropcast menu bar icon (or the floating drop beacon), or click **Open File…**.
- **Automatic TV Discovery**: Finds Android TV & Chromecast devices on your Wi-Fi network (`_googlecast._tcp`) and remembers your last selected TV.
- **Full Playback Controls**: Play, pause, scrub/seek, volume, mute, stop, and `.srt`/`.vtt` subtitles.
- **Private & Local**: Serves only your chosen file over an unguessable per-session local URL and shuts down the server immediately when casting stops. Zero analytics or tracking.
- **Universal Binary**: Runs natively on Apple Silicon (`arm64`) and Intel (`x86_64`), macOS 13.0+.

## Important: First-Time Launch (Not Notarized Yet)
This public beta is ad-hoc signed and **not notarized by Apple**. On first launch, macOS Gatekeeper will show a warning:
1. Click **Done** (or **Cancel**) on the Gatekeeper dialog.
2. Open **System Settings > Privacy & Security**.
3. Scroll down to **Security** and click **Open Anyway** next to **Dropcast**.

*(Never disable Gatekeeper globally.)*
