<div align="center">

# ❄️ BlackIce Router Viewer & Editor

### View · Analyze · Edit · Export

**A Windows desktop application for managing FRITZ!Box router configurations and backups.**

[![Platform](https://img.shields.io/badge/Platform-Windows-0078D4?style=for-the-badge&logo=windows)](https://github.com/JeromeX/BlackIce-Router-Viewer-Editor)
[![License](https://img.shields.io/badge/License-Proprietary-111827?style=for-the-badge)](LICENSE)
[![Releases](https://img.shields.io/badge/Downloads-Releases-16A34A?style=for-the-badge&logo=github)](https://github.com/JeromeX/BlackIce-Router-Viewer-Editor/releases)
[![Languages](https://img.shields.io/badge/Languages-EN%20%7C%20DE-0891B2?style=for-the-badge)](#language-support)

[Download / Releases](https://github.com/JeromeX/BlackIce-Router-Viewer-Editor/releases) · [Features](#features) · [Getting started](#getting-started) · [Support](#support)

</div>

---

## Overview

BlackIce Router Viewer & Editor provides a graphical environment for inspecting FRITZ!Box configuration backups, reviewing network settings and modifying supported configuration entries. It also offers a direct router connection and PDF reporting.

Designed for router owners, IT administrators and technically interested end users, the application makes complex configuration data easier to navigate without manually searching through raw backup files.

> [!IMPORTANT]
> This is a **closed-source, proprietary application**. This public repository is intended for product documentation, official downloads (when published), announcements and user support. Source code is not provided.

## Features

| Feature | Description |
| :--- | :--- |
| 📂 **Backup viewer** | Open existing FRITZ!Box configuration backups, including password-protected backups using their correct password. |
| ✏️ **Configuration editor** | Switch from Viewer to Editor mode and modify supported configuration values. |
| 🔍 **Search** | Locate relevant configuration entries in the structured settings overview. |
| 🌐 **Internet settings** | Inspect available internet connection and related configuration information. |
| 🔀 **Port forwarding** | Review configured forwarding rules, protocols, network addresses and device information. |
| 🖥️ **Home network** | Inspect network devices and edit supported properties, such as device names. |
| 📶 **Wireless settings** | Review available WLAN and network information. |
| ☎️ **Telephony** | Inspect telephony-related configuration entries where available. |
| 🔐 **VPN overview** | Review available VPN-related configuration information. |
| 💾 **USB / WebDAV** | Inspect USB storage and WebDAV settings and edit supported values. |
| 📝 **Change log** | Review recorded configuration changes, including previous and updated values. |
| ✅ **Checksum status** | Review the displayed backup checksum status where available. |
| 💽 **Save new backup** | Export a modified configuration to a separate backup file. |
| 🔌 **Direct router connection** | Connect to an authorized FRITZ!Box and retrieve supported router and configuration information. |
| 📄 **PDF reports** | Generate structured configuration reports for documentation and review. |
| 👁️ **Sensitive-value visibility** | Show or hide supported confidential values in the application interface. |
| 🔑 **License manager** | Generate license requests, load license files and activate an issued license. |
| 🌍 **Bilingual interface** | Choose English or German. |

Feature availability depends on the router model, FRITZ!OS version, backup format, granted permissions and application version. Not every configuration value is editable.

## Operating modes

| Viewer mode | Editor mode |
| :--- | :--- |
| Inspect backup information | Modify supported configuration values |
| Browse and search configuration entries | Apply changes and review the change log |
| Review settings without intentionally editing them | Save a separate modified backup |

## Getting started

### 1. Download

Visit the [GitHub Releases page](https://github.com/JeromeX/BlackIce-Router-Viewer-Editor/releases) and choose an official Windows release when one is available. Follow any instructions included with that release.

No source code, SDK or development tools are required for end users.

### 2. Activate your license

1. Start BlackIce Router Viewer & Editor.
2. Select your preferred language.
3. Open the license manager.
4. To request a license, enter the required information and choose an offered license duration.
5. Generate the license request and follow the instructions provided by the publisher.
6. Once you receive your license file, open it in the license manager and select **Activate License**.
7. Review the license status and validity period.

License availability, duration and any applicable pricing are determined by the license offer.

### 3. Open and inspect a router backup

1. Create a configuration backup using your FRITZ!Box's own backup functionality.
2. In BlackIce Router Viewer & Editor, select **Open Backup**.
3. Choose your backup file and enter its correct password if requested.
4. Browse configuration categories or use the search function.

### 4. Edit and save

1. Keep an untouched copy of your original router backup.
2. Switch to **Editor** mode.
3. Select a supported configuration value, enter the desired value and apply the change.
4. Review the change log.
5. Select **Save New Backup** and choose a different destination.
6. Reopen the saved backup to verify the intended changes.

> [!WARNING]
> Editing router configurations can interrupt connectivity or introduce security problems. Do not overwrite your original backup. A successfully exported file does not guarantee that a particular router or firmware will accept it. Follow the router manufacturer's instructions when restoring a backup.

### 5. Connect directly to your router

1. Select the FRITZ!Box connection function.
2. Enter the address of a router you own or are authorized to administer and the required account credentials.
3. Connect and review the information made available by the router.
4. Disconnect when finished.

Direct access depends on router settings, permissions and supported interfaces. This feature is not intended to bypass authentication or access restrictions.

### 6. Export a PDF report

Open a supported configuration, select the PDF report feature and save the generated document. Review the report before sharing it with anyone else.

## Privacy and security

Router backups, application screens and exported reports can contain private information, including passwords, account names, IP addresses, network identifiers, device details and license information.

- Keep backups, credentials, licenses and reports in a secure location.
- Use only routers and configuration files you own or are authorized to manage.
- Never submit confidential backup files, login credentials or license keys in public GitHub issues.
- Review every screenshot and PDF before sharing; hidden interface values do not guarantee that exported files are anonymized.
- Preserve the original backup and use secure passwords.

## Language support

| Language | Availability |
| :--- | :--- |
| 🇬🇧 English | Supported |
| 🇩🇪 Deutsch | Unterstützt |

## Compatibility

- **Operating system:** Windows desktop.
- **Router family:** FRITZ!Box.
- **Backup files:** Supported FRITZ!Box configuration exports.
- **Direct connection:** Requires an accessible, compatible router and authorized credentials.
- **License:** A valid application license may be required.

Consult the release notes for exact system requirements, supported versions and known limitations.

## Support

[![Issues](https://img.shields.io/badge/Report%20an%20Issue-GitHub-181717?style=flat-square&logo=github)](https://github.com/JeromeX/BlackIce-Router-Viewer-Editor/issues)
[![Releases](https://img.shields.io/badge/Check%20for%20Updates-Releases-16A34A?style=flat-square)](https://github.com/JeromeX/BlackIce-Router-Viewer-Editor/releases)

When reporting a problem, include the application version, Windows version, router model, FRITZ!OS version, steps to reproduce the issue and any sanitized error messages.

Feature requests and feedback are welcome. This repository does not accept source-code contributions because the application is closed source.

## License

**Proprietary software — All rights reserved.**

Use of the application is governed by the [LICENSE](LICENSE) and applicable license terms supplied with the software. Public access to this repository does not grant access to the application source code or permission to redistribute the software.

## Disclaimer

BlackIce Router Viewer & Editor is an independent third-party application. It is not affiliated with, endorsed by or an official product of the FRITZ!Box manufacturer. FRITZ!Box, FRITZ!OS and other third-party names and marks belong to their respective owners.

---

<div align="center">

**BlackIce Router Viewer & Editor**

Developed by [JeromeX](https://github.com/JeromeX)

© 2026 JeromeX. All rights reserved.

</div>
