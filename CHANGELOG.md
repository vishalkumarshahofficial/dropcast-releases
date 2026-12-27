# Changelog

## [1.0.0-beta.1] - 2026-12-27
### Added
- Menu bar app (`LSUIElement`) with drag-and-drop onto the menu bar icon, floating drop beacon, and **Open File…** picker.
- Local `_googlecast._tcp` discovery for Android TV & Chromecast devices, plus manual IP fallback and remembered TV selection.
- Direct CastV2 playback controls: Play, Pause, Seek/Scrubber, Volume, Mute, Stop, and `.srt`/`.vtt` subtitles.
- Per-session unguessable local HTTP range server that serves only the chosen file and shuts down when casting ends.
- First-run Local Network permission notice, Launch at Login toggle (off by default), About window (`1.0.0 Beta 1`), Send Feedback, and Sparkle beta updates.
- Universal macOS 13.0+ binary (`arm64` + `x86_64`) with Hardened Runtime.
