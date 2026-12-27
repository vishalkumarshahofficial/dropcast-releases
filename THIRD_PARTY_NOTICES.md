# Third-Party Notices

Dropcast includes or links against the following open-source software:

## Sparkle (v2.11.1)
- **License**: MIT License
- **Copyright**: Copyright (c) 2006-2013 Andy Matuschak, Elgato Systems GmbH, Kornel Lesiński, Mayur Pawashe, C.W. Betts, Petroules Corporation, Big Nerd Ranch, and contributors.
- **URL**: https://github.com/sparkle-project/Sparkle
- **Usage**: Software update framework (EdDSA-signed beta update channel).

## System Tools & Runtime
- **macOS System Frameworks**: SwiftUI, AppKit, AVFoundation, Network, ServiceManagement, UniformTypeIdentifiers (Apple Inc.).
- **Python 3 Standard Library** (`/usr/bin/python3`) & **macOS `dns-sd`**: Used locally for `_googlecast._tcp` discovery, CastV2 TLS control, and the per-session local HTTP range server. No third-party Python packages are bundled.
