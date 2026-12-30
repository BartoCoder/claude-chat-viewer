# Claude Chat Viewer — Public Licenses

This repository hosts the official license documents, Android update manifest, and platform instructions for **Claude Chat Viewer**.

## Contents

- `licenses/LICENSE.txt` — Proprietary license (All Rights Reserved)
- `licenses/THIRD_PARTY_LICENSES.md` — Open-source components
- `licenses/version.json` — License version marker
- `LINUX_INSTRUCTIONS.md` — How to install and run the AppImage on Linux
- `android-latest.json` — Manifest used by the Android build to check for updates
- `README.md` — This file

The application periodically fetches the license files to keep the license text up to date.

## Linux

Linux users should download the `.AppImage` from the latest release and follow `LINUX_INSTRUCTIONS.md` for installation instructions.

## Android — important note about versions 1.1.0 and 1.1.1

Android versions **1.1.0 and 1.1.1 are no longer supported**.

Starting with **v1.2.0**, the Android signing key was changed (the previous key was lost). Because Android does not allow installing an update signed with a different key over an existing installation, you must:

1. Uninstall the old app (1.1.0 / 1.1.1), then
2. Install the new APK (1.2.0 or newer) manually.

This is a one-time requirement. Future updates (1.2.0 → 1.3.0 → …) will install normally, without uninstalling.

Your exported JSON files are safe — only app settings are reset.

---

© 2026 Core Layer. All Rights Reserved.
