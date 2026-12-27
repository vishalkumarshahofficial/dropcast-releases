# Manual Test Checklist — Dropcast 1.0.0 Beta 1

Run through these checks before publishing a release:

- [ ] **Clean Mac Install**: Download `Dropcast-1.0.0-beta.1.dmg`, mount it, drag `Dropcast.app` to `Applications`, eject DMG, and open via **System Settings > Privacy & Security > Open Anyway**.
- [ ] **Apple Silicon (`arm64`)**: Verify Activity Monitor shows Kind = `Apple` (universal binary running natively).
- [ ] **Intel (`x86_64`)**: Launch on an Intel Mac (or verify `arch -x86_64` / Rosetta) and confirm UI, `cast_engine.py`, and Sparkle load without errors.
- [ ] **Local Network Permission**: On first launch, verify the in-app Local Network notice appears, click **Allow** on the macOS Local Network prompt, and confirm TVs are discovered.
- [ ] **First-Run Intro Screen**:
  - [ ] First launch opens the 4-step intro window; **Skip** closes it and leaves the menu bar app fully usable.
  - [ ] Reopen via `⋯` menu → **How to use Dropcast**.
  - [ ] Test **Local Network Permission Denied** state → **Privacy Settings…** button opens System Settings and **Search again** retries.
  - [ ] Test **No TV Found** state and Light/Dark mode + VoiceOver + Reduce Motion.
- [ ] **Local Network Permission After Update**: Install a newer build (or Sparkle update) over the existing app and confirm Local Network access still works (or re-prompts cleanly if ad-hoc signature changed).
- [ ] **Real Android TV Playback**:
  - [ ] Cast an MP4 (H.264/AAC) movie via drag-and-drop onto the menu bar icon.
  - [ ] Cast via **Open File…** and verify `.srt` / `.vtt` subtitles toggle on/off.
  - [ ] Test Play, Pause, Seek (forward/back + scrubber), Volume, Mute, and Stop.
  - [ ] Verify the TV selection is remembered after quitting and relaunching Dropcast.
- [ ] **Large Files (>4 GB)**: Cast a 4+ GB MP4/MKV and seek near the end to verify 64-bit HTTP `Range` requests work smoothly without memory spikes.
- [ ] **Sleep & Wake**: Put the Mac to sleep while casting; verify Dropcast cleans up on sleep and re-discovers TVs on wake with a clear status message.
- [ ] **Error States**: Test casting with Wi-Fi off, moving/deleting the file mid-cast, and dropping an unsupported `.avi` file.
- [ ] **Sparkle Beta Update**: Point `SUFeedURL` to a test `appcast.xml` with a higher `CFBundleVersion`, click **Check for Updates…**, and confirm the EdDSA-signed update downloads and installs cleanly on an ad-hoc signed build.
