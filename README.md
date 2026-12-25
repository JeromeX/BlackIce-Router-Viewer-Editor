<!-- JEROMEX-LICENSE-START -->
<div align="center">

![Closed Source](https://img.shields.io/badge/Source-Closed-e11d48?style=for-the-badge)
![Private Use](https://img.shields.io/badge/License-Private_Use_Only-0891b2?style=for-the-badge)
![Freeware](https://img.shields.io/badge/Price-Freeware-16a34a?style=for-the-badge)
![Commercial Use](https://img.shields.io/badge/Commercial_Use-Prohibited-dc2626?style=for-the-badge)

**Proprietary Software · Free for private use only**

Kostenlose Privatnutzung · Keine kommerzielle Nutzung · Closed Source

[License / Lizenz](LICENSE)

Copyright © 2026 Malte Speck (JeromeX)

</div>

<!-- JEROMEX-LICENSE-END -->

<div align="center">

# ❄️ BlackIce Router Viewer & Editor

### View · Analyze · Edit · Export

**English** · [Deutsch 🇩🇪](README.de.md)

![Version](https://img.shields.io/badge/Version-1.9.3-15803D?style=for-the-badge)
![Free for private use](https://img.shields.io/badge/Private%20Use-100%25%20Free-16A34A?style=for-the-badge)
![Non-commercial](https://img.shields.io/badge/Commercial%20Use-Not%20Permitted-B91C1C?style=for-the-badge)

**A Windows desktop application for managing FRITZ!Box router configurations and backups.**

[![Platform](https://img.shields.io/badge/Platform-Windows-0078D4?style=for-the-badge&logo=windows)](https://github.com/JeromeX/BlackIce-Router-Viewer-Editor)
[![License](https://img.shields.io/badge/License-Proprietary-111827?style=for-the-badge)](LICENSE)
[![Releases](https://img.shields.io/badge/Downloads-Releases-16A34A?style=for-the-badge&logo=github)](https://github.com/JeromeX/BlackIce-Router-Viewer-Editor/releases)
[![Languages](https://img.shields.io/badge/Languages-EN%20%7C%20DE-0891B2?style=for-the-badge)](#language-support)

[Download / Releases](https://github.com/JeromeX/BlackIce-Router-Viewer-Editor/releases) · [Features](#features) · [Getting started](#getting-started) · [Support](#support)

</div>

---

> [!IMPORTANT]
> **100% free for private individuals for personal, non-commercial use.** Commercial, business and professional use is not permitted under this license. The software remains proprietary and closed source. German law applies, without prejudice to mandatory consumer protection provisions. See the [license terms](LICENSE).

## Overview

BlackIce Router Viewer & Editor provides a graphical environment for inspecting FRITZ!Box configuration backups, reviewing network settings and modifying supported configuration entries. It also offers a direct router connection and PDF reporting.

Designed for private router owners and technically interested home users, the application makes complex configuration data easier to navigate without manually searching through raw backup files.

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
| 🔑 **License manager** | Request a free lifetime license for private use, verify your email address and activate the signed license locally. |
| 🌍 **Bilingual interface** | Choose English or German. |

| 🔄 **Router restart** | Restart an authorized connected router after confirmation. |
| 🔒 **HTTPS / TR-064** | Local or remote connections using an authorized account, a trusted router certificate or a verified SHA-256 fingerprint. |
| 📋 **Copy settings** | Copy selected configuration information using the interface. |
| 📖 **Integrated manual** | Access the built-in user guide directly from the navigation. |
| 📡 **Connection status** | Display online/offline status and available local and public IP information. |

Feature availability depends on the router model, FRITZ!OS version, backup format, granted permissions and application version. Not every configuration value is editable.

## Additional behavior confirmed in version 1.9.3

- Password-protected .export files are processed locally; checksum mismatches are indicated.
- Viewer is read-only by default; double-click or use Edit in Editor mode for supported fields. Switching back to Viewer preserves unsaved edits in memory.
- Saving a new backup recalculates its checksum and leaves the original unchanged. Secrets are hidden in the change log.
- TR-064/application access must be enabled for live access. Live data is read-only; reconnect to refresh it. Verify the SHA-256 fingerprint independently when using a self-signed certificate. The WAN IP is reported by the router.
- Router restart requires confirmation; Internet and telephone services may temporarily become unavailable.
- New license requests are lifetime only and require a full first and last name, an eligible personal email address and confirmation of exclusively private, non-commercial use. Email verification and a manual eligibility review precede license issuance. Existing signed licenses retain their original validity period.
- License requests generate a local `.brvreq` file and email draft with a SHA-256 attachment hash. Signature, product, validity and hardware binding are checked locally on activation; there is no online activation.
- The license request form and customer email instructions are available in English and German.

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
4. Enter your full first and last name and an eligible personal email address. Confirm exclusively private, non-commercial use. New licenses are lifetime only.
5. Generate the request and send the email with the original `.brvreq` attachment and its SHA-256 hash to the designated support address.
6. Follow the short instructions in the verification email and reply from your registered address with the one-time code and required confirmations. The code is valid for 24 hours, with a maximum of five failed attempts.
7. After verification and eligibility review, open the received `.brvlic` license file or enter the license token and select **Activate License**.
8. Check the license status.

**Free lifetime license:** New licenses are issued free of charge exclusively to private individuals for personal, non-commercial use. Business addresses, role-based addresses and domains outside the supported personal email providers are not accepted. Personal aliases at supported providers are permitted. Email verification does not establish private use or identity; unclear requests may be rejected. Previously issued signed licenses retain their agreed validity period. Lifetime does not imply guaranteed future updates or support.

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
- Never submit confidential backup files, login credentials, verification codes, license requests or license keys in public GitHub issues. License requests contain personal and hardware-related information; send them only through the designated support channel.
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


## Screenshots

Images show version 1.9.3.

| Main window | Internet navigation |
|---|---|
| ![Main window](screenshots/2026-12-13%2013_28_52-BlackIce%20Router%20Viewer%20_%201.9.3.png) | ![Internet settings](screenshots/2026-12-13%2013_29_03-BlackIce%20Router%20Viewer%20_%201.9.3.png) |

| User manual | License manager |
|---|---|
| ![User manual](screenshots/2026-12-13%2013_29_14-User%20manual.png) | ![License manager](screenshots/2026-12-13%2013_29_37-License%20manager.png) |

| Router connection | About the application |
|---|---|
| ![Router connection](screenshots/2026-12-13%2013_29_53-Connect%20to%20FRITZ%21Box.png) | ![About](screenshots/2026-12-13%2013_29_45-About%20me.png) |

## Support

[![Issues](https://img.shields.io/badge/Report%20an%20Issue-GitHub-181717?style=flat-square&logo=github)](https://github.com/JeromeX/BlackIce-Router-Viewer-Editor/issues)
[![Releases](https://img.shields.io/badge/Check%20for%20Updates-Releases-16A34A?style=flat-square)](https://github.com/JeromeX/BlackIce-Router-Viewer-Editor/releases)

When reporting a problem, include the application version, Windows version, router model, FRITZ!OS version, steps to reproduce the issue and any sanitized error messages.

Feature requests and feedback are welcome. This repository does not accept source-code contributions because the application is closed source.

## License

**Proprietary software — All rights reserved. 100% free for private, non-commercial use only.**

[German license / Deutsche Lizenz](LICENSE.de.md)

Use of the application is governed by the [LICENSE](LICENSE) and applicable license terms supplied with the software. Public access to this repository does not grant access to the application source code or permission to redistribute the software.

> [!CAUTION]
> **Use at your own risk.** You are responsible for your configuration changes, their consequences and the secure operation of your router. Only make changes you fully understand. Keep an untouched backup and verify settings before applying or restoring them. Incorrect settings may cause loss of connectivity, data loss or security vulnerabilities. Malte Speck assumes no liability to the extent permitted by applicable law. Mandatory statutory rights and liability remain unaffected.

## Disclaimer

BlackIce Router Viewer & Editor is an independent third-party application. It is not affiliated with, endorsed by or an official product of the FRITZ!Box manufacturer. FRITZ!Box, FRITZ!OS and other third-party names and marks belong to their respective owners.

---

<div align="center">

**BlackIce Router Viewer & Editor**

Developed by [Malte Speck](https://github.com/JeromeX)

© 2026 Malte Speck. All rights reserved.

</div>
