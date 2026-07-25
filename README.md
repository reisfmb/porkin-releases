# Porkin — Downloads

Personal money organizer for macOS, Windows and Linux. Import bank statement PDFs, review what
was extracted, categorize, and chart where the money went. Everything is stored locally on your
machine in SQLite.

**➡️ [Download the latest release](https://github.com/reisfmb/porkin-releases/releases/latest)**

| OS | File |
| --- | --- |
| macOS (Apple Silicon) | `Porkin_<version>_aarch64.dmg` |
| macOS (Intel) | `Porkin_<version>_x64.dmg` |
| Windows | `Porkin_<version>_x64-setup.exe` (or `.msi`) |
| Debian / Ubuntu | `Porkin_<version>_amd64.deb` |
| Fedora | `Porkin-<version>-1.x86_64.rpm` |
| Other Linux | `Porkin_<version>_amd64.AppImage` |

## First launch

The builds aren't code-signed yet, so each OS will warn you once:

- **macOS** — after dragging Porkin into Applications:
  ```sh
  xattr -dr com.apple.quarantine /Applications/Porkin.app
  ```
- **Windows** — SmartScreen → *More info* → *Run anyway*.
- **Linux (AppImage)** — `chmod +x Porkin_*.AppImage` first.

## Notes

PDF extraction needs a license key, entered under *Settings*. Everything else — browsing,
editing, categorizing, dashboards and reports — works without one.

This repository only hosts the release binaries; issues and source live elsewhere.
