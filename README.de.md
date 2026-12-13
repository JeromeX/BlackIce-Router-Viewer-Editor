<div align="center">

# ❄️ BlackIce Router Viewer & Editor

### Anzeigen · Analysieren · Bearbeiten · Exportieren

**Windows-Anwendung zur Verwaltung von FRITZ!Box-Konfigurationen und Sicherungsdateien.**

**Deutsch** · [English 🇬🇧](README.md)

![Version](https://img.shields.io/badge/Version-1.9.3-15803D?style=for-the-badge)
![Privat kostenlos](https://img.shields.io/badge/Privatnutzung-100%25%20kostenlos-16A34A?style=for-the-badge)
![Nicht kommerziell](https://img.shields.io/badge/Kommerzielle%20Nutzung-Nicht%20erlaubt-B91C1C?style=for-the-badge)
![Windows](https://img.shields.io/badge/Plattform-Windows-0078D4?style=for-the-badge&logo=windows)
[![Lizenz](https://img.shields.io/badge/Lizenz-Propriet%C3%A4r-111827?style=for-the-badge)](LICENSE.de.md)
[![Downloads](https://img.shields.io/badge/Downloads-Releases-16A34A?style=for-the-badge&logo=github)](https://github.com/JeromeX/BlackIce-Router-Viewer-Editor/releases)

[Downloads](https://github.com/JeromeX/BlackIce-Router-Viewer-Editor/releases) · [Funktionen](#funktionen) · [Bedienung](#bedienung) · [Screenshots](#screenshots) · [Support](#support)

</div>

---

> [!IMPORTANT]
> **100 % kostenlos für Privatpersonen zur privaten, nicht kommerziellen Nutzung.** Eine gewerbliche, geschäftliche oder berufliche Nutzung ist im Rahmen dieser Lizenz nicht gestattet. Die Software bleibt proprietär und Closed Source. Es gilt deutsches Recht; zwingende Verbraucherschutzvorschriften bleiben unberührt. Siehe [Lizenzbedingungen](LICENSE.de.md).

## Übersicht

BlackIce Router Viewer & Editor ermöglicht die strukturierte Anzeige und Bearbeitung unterstützter FRITZ!Box-Konfigurationsdaten. Sicherungsdateien lassen sich lokal öffnen, durchsuchen und bearbeiten. Zusätzlich stehen eine direkte Router-Verbindung, ein Änderungsprotokoll und PDF-Berichte zur Verfügung.

> [!IMPORTANT]
> Die Anwendung ist **proprietär und Closed Source**. Dieses öffentliche Repository dient der Produktdokumentation, offiziellen Downloads (sobald veröffentlicht) und dem Anwendersupport. Der Quellcode wird nicht veröffentlicht.

## Funktionen

| Funktion | Beschreibung |
|---|---|
| 📂 Backup-Viewer | Passwortgeschützte FRITZ!Box-.export-Dateien mit dem korrekten Passwort lokal öffnen. |
| ✏️ Editor | Unterstützte Konfigurationsfelder bearbeiten. |
| 🔍 Suche | Einstellungen innerhalb eines Bereichs durchsuchen. |
| 📋 Kopieren | Ausgewählte Konfigurationsinformationen kopieren. |
| 🌐 Internet | Online-Monitor, Zugangsdaten, Anbieterzugang, Freigaben, VPN und Filter als Navigationsbereiche. |
| 🔀 Portfreigaben | Vorhandene Regeln, Protokolle und Geräteinformationen einsehen. |
| 🖥️ Heimnetz | Netzwerkgeräte anzeigen und unterstützte Eigenschaften wie Gerätenamen bearbeiten. |
| 📶 WLAN | Verfügbare WLAN-Konfiguration einsehen. |
| ☎️ Telefonie | Verfügbare Telefonie-Einstellungen einsehen. |
| 🔐 VPN | Verfügbare VPN-Konfigurationsdaten einsehen. |
| 💾 USB / WebDAV | USB- und WebDAV-Einstellungen einsehen und unterstützte Werte bearbeiten. |
| ⚙️ System | Systembezogene Konfigurationsbereiche einsehen. |
| 📝 Änderungsprotokoll | Alte und neue Werte nachvollziehen; geheime Werte werden ausgeblendet. |
| ✅ Prüfsumme | Prüfsummenstatus anzeigen; Abweichungen werden gemeldet. |
| 💽 Neues Backup | Geänderte Sicherung separat speichern und Prüfsumme neu berechnen. |
| 🔌 Live-Verbindung | Autorisierte lokale oder entfernte FRITZ!Box-Verbindung per HTTPS/TR-064. |
| 🔒 Zertifikatsprüfung | Vertrauenswürdiges Router-Zertifikat oder verifizierter SHA-256-Fingerabdruck. |
| 📡 Verbindungsstatus | Online-/Offline-Status sowie verfügbare lokale und öffentliche IP-Informationen. |
| 🔄 Router-Neustart | Verbundenen Router nach Bestätigung neu starten. |
| 📄 PDF-Berichte | Strukturierte Konfigurationsberichte exportieren. |
| 👁️ Geheime Werte | Unterstützte vertrauliche Werte ein- und ausblenden. |
| 🔑 Lizenzmanager | Kostenlose Lifetime-Lizenz für Privatnutzung anfordern, E-Mail bestätigen und signierte Lizenz lokal aktivieren. |
| 📖 Handbuch | Integrierte Bedienungsanleitung. |
| 🌍 Sprachen | Deutsch und Englisch. |

Die Verfügbarkeit einzelner Funktionen hängt von Routermodell, FRITZ!OS, Sicherungsformat, Berechtigungen und Programmversion ab. Nicht alle Felder sind bearbeitbar.

## Betriebsmodi

| Viewer | Editor |
|---|---|
| Standardmodus, schreibgeschützt | Bearbeitung unterstützter Felder |
| Einstellungen durchsuchen und ansehen | Änderungen übernehmen und protokollieren |
| Beim Wechsel aus dem Editor bleiben ungespeicherte Änderungen im Arbeitsspeicher erhalten | Neue Sicherung mit neu berechneter Prüfsumme speichern |

## Bedienung

### 1 · Download

Offizielle Windows-Versionen findest du unter [Releases](https://github.com/JeromeX/BlackIce-Router-Viewer-Editor/releases), sobald diese veröffentlicht sind. Beachte die jeweiligen Versionshinweise.

### 2 · Lizenz aktivieren

1. Anwendung starten und Sprache wählen.
2. Lizenzmanager öffnen.
3. Vollständigen Vor- und Nachnamen sowie eine zugelassene persönliche E-Mail-Adresse eingeben. Ausschließlich private, nicht kommerzielle Nutzung bestätigen. Neue Lizenzen werden nur als Lifetime-Lizenz ausgestellt.
4. Lokale Anfragedatei `.brvreq` und E-Mail-Entwurf erstellen. Die Nachricht mit Originalanhang und SHA-256-Prüfsumme an die vorgesehene Supportadresse senden.
5. Der kurzen Anleitung in der Bestätigungsmail folgen. Von der registrierten Adresse mit dem einmaligen Code und den geforderten Bestätigungen antworten. Der Code ist 24 Stunden gültig; maximal fünf Fehlversuche sind zulässig.
6. Nach Verifizierung und manueller Prüfung die erhaltene `.brvlic`-Datei öffnen oder den Lizenzschlüssel eingeben und aktivieren.
7. Lizenzstatus kontrollieren.

**Kostenlose Lifetime-Lizenz:** Neue Lizenzen werden ausschließlich Privatpersonen zur privaten, nicht kommerziellen Nutzung gewährt. Firmen-, Funktionsadressen und Domains außerhalb zugelassener privater Anbieter werden abgelehnt. Persönliche Alias-Adressen zugelassener Anbieter sind erlaubt. Eine E-Mail-Bestätigung beweist weder Identität noch Privatnutzung; unklare Anfragen können abgelehnt werden. Bereits ausgestellte signierte Lizenzen behalten ihre vereinbarte Laufzeit. Lifetime beinhaltet keine Garantie künftiger Updates oder Supportleistungen.

Signatur, Produkt, Gültigkeit und Hardwarebindung werden lokal geprüft. Eine Online-Aktivierung ist nicht erforderlich. Lizenzanfrage und Kundenmails stehen in Deutsch und Englisch zur Verfügung.

### 3 · Backup öffnen

1. Eine Sicherung mit der FRITZ!Box erstellen.
2. **Backup öffnen** wählen und die .export-Datei auswählen.
3. Das korrekte Sicherungspasswort eingeben.
4. Navigationsbereiche und Suche verwenden; den Prüfsummenstatus beachten.

### 4 · Konfiguration bearbeiten

1. Originaldatei unverändert sichern.
2. In den Editor-Modus wechseln.
3. Unterstütztes Feld auswählen und bearbeiten (Schaltfläche oder Doppelklick).
4. Änderungen übernehmen und im Änderungsprotokoll prüfen.
5. **Neues Backup speichern** wählen und einen neuen Dateinamen vergeben.
6. Gespeicherte Datei erneut öffnen und Änderungen kontrollieren.

> [!WARNING]
> Fehlerhafte Router-Einstellungen können Verbindungsausfälle oder Sicherheitsprobleme verursachen. Das Original bleibt beim separaten Speichern unverändert. Eine erfolgreiche Speicherung garantiert nicht, dass die Datei von jedem Router oder jeder Firmware akzeptiert wird.

### 5 · Router direkt verbinden

1. TR-064 beziehungsweise Anwendungszugriff am eigenen oder ausdrücklich autorisierten Router aktivieren.
2. Router-Verbindung öffnen und Hostname, IPv4- oder IPv6-Adresse sowie autorisierte Zugangsdaten eingeben.
3. Bei Bedarf Zertifikatsnamen angeben. Bei selbstsignierten Zertifikaten den SHA-256-Fingerabdruck unabhängig überprüfen.
4. Daten abrufen und ansehen. Live-Daten sind schreibgeschützt; für eine Aktualisierung erneut verbinden. Die WAN-IP wird vom Router gemeldet.
5. Nach Gebrauch Verbindung trennen.

### 6 · Router neu starten

Nach erfolgreicher Anmeldung die Neustartfunktion wählen und bestätigen. Internet- und Telefondienste können vorübergehend ausfallen.

### 7 · PDF-Bericht

Eine unterstützte Konfiguration öffnen und den PDF-Bericht exportieren. Vor dem Teilen alle enthaltenen Informationen auf Vertraulichkeit prüfen.

## Datenschutz und Sicherheit

- Sicherungen werden lokal verarbeitet.
- Zugangsdaten, IP-Adressen, Geräteinformationen, Lizenzdaten und Berichte vertraulich behandeln.
- Nur eigene oder ausdrücklich autorisierte Geräte verwalten.
- Keine Passwörter, Bestätigungscodes, Lizenzanfragen, Lizenzschlüssel oder unbereinigten Sicherungen in öffentlichen Issues veröffentlichen. Lizenzanfragen enthalten personenbezogene und hardwarebezogene Angaben; ausschließlich den vorgesehenen Supportkanal nutzen.
- Das Ausblenden geheimer Werte in der Oberfläche garantiert keine Anonymisierung exportierter Dateien.
- Original-Backups sicher aufbewahren.

## Kompatibilität

| Bereich | Angaben |
|---|---|
| Betriebssystem | Windows-Desktop |
| Router | FRITZ!Box |
| Dateien | Unterstützte .export-Sicherungen |
| Live-Zugriff | HTTPS/TR-064 mit geeigneten Berechtigungen |
| Oberfläche | Deutsch / Englisch |
| Lizenz | Gültige Lizenz gemäß Lizenzangebot |

Genaue Systemanforderungen und Einschränkungen werden in den jeweiligen Release-Hinweisen beschrieben.

## Screenshots

Die Bilder zeigen Version 1.9.3.

| Hauptfenster | Internet-Navigation |
|---|---|
| ![Main window](screenshots/2026-12-13%2013_28_52-BlackIce%20Router%20Viewer%20_%201.9.3.png) | ![Internet settings](screenshots/2026-12-13%2013_29_03-BlackIce%20Router%20Viewer%20_%201.9.3.png) |

| Handbuch | Lizenzverwaltung |
|---|---|
| ![User manual](screenshots/2026-12-13%2013_29_14-User%20manual.png) | ![License manager](screenshots/2026-12-13%2013_29_37-License%20manager.png) |

| Router-Verbindung | Über die Anwendung |
|---|---|
| ![Router connection](screenshots/2026-12-13%2013_29_53-Connect%20to%20FRITZ%21Box.png) | ![About](screenshots/2026-12-13%2013_29_45-About%20me.png) |

## Support

[Fehler melden](https://github.com/JeromeX/BlackIce-Router-Viewer-Editor/issues) · [Releases](https://github.com/JeromeX/BlackIce-Router-Viewer-Editor/releases)

Bei Fehlern bitte Programmversion, Windows-Version, Routermodell, FRITZ!OS-Version, reproduzierbare Schritte und bereinigte Fehlermeldungen angeben. Feedback und Funktionswünsche sind willkommen; Quellcode-Beiträge werden nicht angenommen.

## Lizenz

**Proprietäre Software – Alle Rechte vorbehalten. 100 % kostenlos ausschließlich für private, nicht kommerzielle Nutzung.**

[Deutsche Lizenz](LICENSE.de.md) · [English license](LICENSE)

Die öffentliche Sichtbarkeit dieses Repositorys bedeutet keine Freigabe des Quellcodes und gewährt kein allgemeines Recht zur Weiterverbreitung.

> [!CAUTION]
> **Nutzung auf eigene Verantwortung.** Anwender sind für ihre Konfigurationsänderungen, deren Folgen und den sicheren Betrieb ihres Routers selbst verantwortlich. Nimm nur Änderungen vor, deren Auswirkungen du verstehst. Bewahre ein unverändertes Backup auf und prüfe alle Einstellungen vor der Übernahme oder Wiederherstellung. Fehlerhafte Einstellungen können Verbindungsausfälle, Datenverlust oder Sicherheitslücken verursachen. Malte Speck übernimmt keine Haftung, soweit ein Haftungsausschluss gesetzlich zulässig ist. Zwingende gesetzliche Rechte und Haftungstatbestände bleiben unberührt.

## Hinweis

BlackIce Router Viewer & Editor ist eine unabhängige Drittanbieter-Anwendung und kein offizielles Produkt des FRITZ!Box-Herstellers. FRITZ!Box, FRITZ!OS und weitere Marken gehören ihren jeweiligen Rechteinhabern.

---

<div align="center">

**BlackIce Router Viewer & Editor** · [Malte Speck](https://github.com/JeromeX)

© 2026 Malte Speck. Alle Rechte vorbehalten.

</div>
