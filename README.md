# Dropcast

**Drop it. Watch it. Keep working.**

Dropcast is a lightweight macOS menu bar app (`LSUIElement`) for casting local movies and audio directly to your Android TV or Chromecast while you keep working.

> **Public Beta Limit**: Each movie can be cast for **10 minutes of active playback per 24 hours** (pausing and buffering do not count). Your playback position is saved automatically. Full-length casting will require a paid license when 1.0 ships (payment is not available in the beta).

---

## Features
- **Menu Bar Only**: Lives cleanly in your macOS menu bar with zero Dock clutter.
- **Drag & Drop or Open File…**: Drop a video/audio file onto the menu bar icon (or the floating drop beacon), or pick one with **Open File…**.
- **Automatic TV Discovery**: Discovers Android TV and Chromecast devices on your local Wi-Fi (`_googlecast._tcp`), remembers your last selected TV, and supports manual IP entry.
- **Full Playback Controls**: Play, pause, seek/scrub, volume, mute, stop, and `.srt` / `.vtt` subtitle support.
- **Private & Session-Scoped**: Streams only the chosen file over an unguessable per-session local HTTP range URL and shuts down the server immediately when casting stops. Zero analytics or tracking.
- **Beta Auto-Updates**: Built-in Sparkle 2 updater on the `beta` channel with EdDSA-signed updates.

---

## Screenshots
_Add screenshots of the menu bar popover, floating drop beacon, and About window here before release:_
- `docs/screenshots/popover.png` — Menu bar playback & device controls
- `docs/screenshots/beacon.png` — Floating drag-and-drop beacon

---

## Install

### Option 1: Download DMG
1. Download `Dropcast-1.0.0-beta.1.dmg` from [GitHub Releases](https://github.com/vishalkumarshahofficial/dropcast-releases/releases).
2. Open the DMG and drag **Dropcast.app** into **Applications**.

### Option 2: Homebrew Cask (Personal Tap)
```bash
brew tap vishalkumarshahofficial/tap
brew install --cask dropcast@beta
```

### Important: First-Time Launch (Not Notarized)
Dropcast `1.0.0-beta.1` is ad-hoc signed and **not notarized by Apple**. On first launch, macOS Gatekeeper will block it:
1. Click **Done** (or **Cancel**) on the Gatekeeper dialog.
2. Open **System Settings > Privacy & Security**.
3. Scroll down to **Security** and click **Open Anyway** next to **Dropcast**.

*(Never disable Gatekeeper globally.)*

---

## Requirements
- **macOS 13.0 (Ventura)** or later (Universal binary: Apple Silicon `arm64` & Intel `x86_64`)
- Android TV or Chromecast on the **same local Wi-Fi network** as your Mac

---

## Troubleshooting
- **No TVs Found**:
  - Make sure your Mac and TV are on the same Wi-Fi network (not a guest/isolated network).
  - Verify **Local Network** permission is enabled for Dropcast in **System Settings > Privacy & Security > Local Network**.
  - Try clicking the refresh button or entering your TV's IP address manually.
- **Unsupported File / Codec**:
  - Android TV / Chromecast natively plays **MP4 / M4V (H.264 video + AAC audio)**, **WebM**, **MP3**, **M4A**, **FLAC**, and **WAV** best. Some **MKV** or **MOV** files with unsupported codecs (e.g. DTS audio or 10-bit HEVC on older devices) may be rejected by the TV.

## Known Limitations
- Public beta is ad-hoc signed (not notarized), so Gatekeeper requires clicking **Open Anyway** on first launch.
- Does not transcode incompatible video/audio codecs on the fly (FFmpeg is intentionally not bundled).
- Requires macOS `/usr/bin/python3` (available via macOS Command Line Tools or system Python 3).

---

## Build & Test From Source
```bash
./scripts/test.sh       # Run Python & Swift unit tests
./build_mac.sh          # Build Dropcast Dev.app
./scripts/release.sh    # Build universal Dropcast.app, ad-hoc sign, DMG & SHA-256
```

### Sparkle EdDSA Key Backup
The Sparkle private signing key is stored in your macOS Keychain (never in this repository). Back it up securely:
```bash
.cache/Sparkle/bin/generate_keys -x ~/Desktop/dropcast-sparkle-private.key
```
Store that backup in a password manager (e.g. 1Password/Bitwarden) and delete the plain file from Desktop.

---

## License
Proprietary EULA — © 2026 Vishal Kumar Shah. All rights reserved. See [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
