# Security Policy

## Reporting a Vulnerability
If you discover a security issue in Dropcast, please email **vishalkumarshahofficial@gmail.com** with steps to reproduce. Do not open a public GitHub issue for undisclosed security vulnerabilities.

## Security Model
- **Per-Session Unguessable URLs**: Each cast session generates a 24-byte URL-safe random token (`secrets.token_urlsafe(24)`). Only `/s/<token>/media.<ext>` (and `/s/<token>/subs.vtt` if selected) are served.
- **Automatic Shutdown**: The local HTTP server shuts down and clears all file paths immediately when casting stops, disconnects, or fails.
- **Hardened Runtime & Minimal Entitlements**: Release builds enable macOS Hardened Runtime with only `com.apple.security.network.client` and `com.apple.security.network.server` (no `get-task-allow`).
- **Signed Updates**: Sparkle updates are verified using EdDSA (`SUPublicEDKey`).
