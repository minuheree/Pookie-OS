# Pookie Update

Pookie OS updates online from this repository's Releases.

- GUI: Settings > Pookie Update > Check for updates
- Command: `pookie-update check` then `pookie-update install`
- Update server: https://github.com/minuheree/Pookie-OS/releases/latest/download
- The OS reads `manifest.json`, downloads the update package, verifies its SHA256 checksum, and only then installs.
- No forced restart. You choose when to restart.

## For maintainers
1. Build and test the update package (.deb).
2. Generate manifest.json and SHA256SUMS.txt.
3. Create a GitHub Release (tag like v1.0.1) and upload manifest.json, the .deb, and SHA256SUMS.txt as separate assets.
4. Publish. Users on the stable channel receive it automatically on next check.
