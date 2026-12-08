# BlackIce Cleaner Pro

![Version](https://img.shields.io/badge/Version-9.4-005A9E?style=flat-square) ![Windows](https://img.shields.io/badge/Windows-x64-0078D4?style=flat-square) ![Language](https://img.shields.io/badge/Language-DE%20%7C%20EN-6D4CA1?style=flat-square) ![License](https://img.shields.io/badge/Lizenz-Freeware%20%7C%20Private%20Use-16835B?style=flat-square) ![Source](https://img.shields.io/badge/Source-Closed%20Source-343A40?style=flat-square)

**Programme verwalten. Überreste erkennen. Kontrolliert bereinigen.**

[Deutsch](#deutsch) · [English](#english) · [Lizenz / License](LICENSE)

## Screenshots / Bildschirmfotos

*Ansichten aus einer früheren Version / Screenshots from an earlier version.*

| Überreste / Leftovers | Programme & Features / Apps & features |
| --- | --- |
| [![Überreste / Leftovers](screenshots/leftovers.png)](screenshots/leftovers.png) | [![Programme und Features / Apps and features](screenshots/apps-and-features.png)](screenshots/apps-and-features.png) |

| Deinstallationshistorie / Uninstall history | Aktionsprotokoll / Action history |
| --- | --- |
| [![Deinstallationshistorie / Uninstall history](screenshots/uninstall-history.png)](screenshots/uninstall-history.png) | [![Aktionsprotokoll / Action history](screenshots/action-history.png)](screenshots/action-history.png) |

| Über mich / About me |
| --- |
| [![Über mich / About me](screenshots/about.png)](screenshots/about.png) |

## Deutsch

BlackIce Cleaner Pro ist eine Windows-Anwendung zur Verwaltung installierter Programme und zur gezielten Suche nach möglichen Überresten bereits deinstallierter Software. Die Anwendung kombiniert eine moderne Oberfläche mit manueller Auswahl, Registry-Sicherungen und einem nachvollziehbaren Aktionsprotokoll.

**Für alle Privatpersonen zur privaten, nicht beruflichen und nicht kommerziellen Nutzung kostenlos.** Der Quellcode wird nicht veröffentlicht.

### Funktionen

| Funktion | Beschreibung |
| --- | --- |
| Windows-Scan | Untersucht typische Programm- und Registry-Speicherorte. |
| DeepScan | Durchsucht umfassender zugängliche lokale Laufwerke, Benutzerprofile und versteckte Speicherorte. |
| Registry-Tiefenscan | Sucht gezielt nach freigegebenen Registry-Überresten. |
| Systemreinigung | Normaler Scan und Tiefenscan für ausgewählte Kategorien; Suchziele, Treffer, Dateipfade und Größen werden angezeigt. Der Tiefenscan umfasst zusätzlich eine DISM-Analyse. |
| Überreste | Zeigt mögliche Programmordner und Registry-Schlüssel mit Indizien und Schutzstatus an. |
| Bereinigung | Einzel- und Mehrfachauswahl, Sicherheitsbestätigung, Registry-Export vor Schlüssellöschung, Papierkorb für geeignete Ordner und Ergebnisprüfung. |
| Programmverwaltung | Übersicht über Win32-, MSI- und Store-/AppX-Anwendungen mit Filtern und Mehrfachauswahl. |
| Deinstallation | Sequenzielle Ausführung unterstützter MSI-/AppX-Deinstallationen; optionaler Folgescan mit separater Restebereinigung. Win32-EXE-Deinstaller werden über die Windows-App-Verwaltung gestartet. |
| Windows-Features | Zugriff auf die Windows-Verwaltung für Features und geschützte Pakete. |
| Deinstallationshistorie | Auswertung verfügbarer Windows-Ereignisse und eigener lokaler Programmhistorie. |
| Registry-Sicherungen | Automatische Sicherung betroffener Schlüssel sowie manueller Export von HKCU und HKLM Software. |
| Log History | Lokales Aktionsprotokoll mit Zeitstempeln, Ergebnissen, Suche, Filtern und bestätigtem Leeren. |
| Oberfläche | Farbcodierte Anzeigen, Fortschrittsanzeige, moderne Dialoge und DE/EN-Sprachauswahl mit Speicheroption. |
| Handbuch | Integriertes deutsch- und englischsprachiges Benutzerhandbuch. |

### Neu in Version 9.4

- Normaler Systemscan und erweiterter Tiefenscan mit optimierter Dateisuche.
- Auswählbare Suchkategorien, Suchziele, Status, Trefferzahlen und Dateigrößen.
- Moderne BlackIce-Oberfläche mit farbiger Statusschrift und filterbaren Ergebnissen.
- Ausgewählte oder alle Scan-Funde bereinigen, unabhängig vom aktiven Filter bei „Alles bereinigen“; gegebenenfalls einschließlich erkannter Windows-Update-Komponenten.
- Fortschritts-Popup mit unscharfem Hintergrund, aktuellem Pfad und Bereinigungsergebnissen.
- Gesperrte oder veränderte Dateien werden übersprungen; fehlgeschlagene Funde bleiben sichtbar.
- Aktualisiertes Handbuch (DE/EN).

**Release-Status:** Windows-Build, Installer und Funktionstests sind noch nicht verifiziert.

### Download und Installation

1. Öffne den Bereich **Releases** dieses Repositorys.
2. Lade die Setup-EXE oder die Installer-ZIP der gewünschten Version herunter (sofern veröffentlicht).
3. Entpacke bei Bedarf die ZIP-Datei und starte den Installer.
4. Öffne BlackIce Cleaner Pro über das Windows-Startmenü und wähle deine Sprache.

Die Installation erfolgt mit Administratorfreigabe im geschützten Programmordner. Auch beim Anwendungsstart wird bei Bedarf die Windows-UAC-Freigabe angefordert. Ohne Zustimmung startet die Anwendung nicht. Beim Start wird kein Scan automatisch ausgeführt. Eine separate .NET-Installation ist beim vorgesehenen self-contained Installer nicht notwendig.

### Systemanforderungen

- Windows x64; der Installer setzt mindestens Windows 10 Version 1809 voraus. Empfohlen wird eine aktuell unterstützte Windows-Version. Die tatsächliche Laufzeitkompatibilität muss geprüft werden.
- Je nach Scan und Datenbestand ausreichend freier Speicherplatz für Sicherungen.
- Administratorrechte für Installation und Programmstart; Windows-Zugriffsbeschränkungen bleiben wirksam.

### Sicherheit und Grenzen

> [!WARNING]
> Deinstallationen und Bereinigungen verändern das System. Falsche Zuordnungen oder Löschungen können Datenverlust, Programmfehler oder Startprobleme verursachen. Erstelle vorab eine vollständige Datensicherung und prüfe jeden Treffer sorgfältig.

- Ein Namens- oder Pfadtreffer allein beweist nicht, dass eine Datei oder ein Registry-Schlüssel entbehrlich ist.
- Die Überreste-Bereinigung setzt bestätigte Zuordnung und Schutzprüfungen voraus; unklare oder systemkritische Treffer bleiben geschützt. Bei unvollständigem Benutzerinventar wird nicht gelöscht. Administratorrechte heben diese Prüfungen nicht auf.
- Die separate Systemreinigung erfasst definierte Kategorien, etwa temporäre Dateien, Caches, Fehlerberichte und ältere Protokolle (mindestens sieben Tage alt). Dateien werden nach Bestätigung dauerhaft gelöscht. Update-Komponenten werden über Windows/DISM bereinigt, nicht durch manuelles Löschen aus dem Komponentenspeicher.
- Unzugängliche Bereiche und Verknüpfungspunkte werden beim Scan übersprungen; Windows-Protokolle können unvollständig sein.
- Registry-Exporte ersetzen keine vollständige System- oder Datensicherung. Ein vollständiger Fund oder eine vollständige Entfernung aller Überreste ist nicht garantiert.

### Support und Kontakt

Fehlerberichte und Verbesserungsvorschläge sind willkommen. Bitte gib die Programmversion, Windows-Version, das beobachtete Verhalten und gegebenenfalls anonymisierte Protokollinformationen an. Veröffentliche keine persönlichen Daten, Benutzernamen, vollständigen Registry-Sicherungen oder anderen vertraulichen Inhalte.

- [YouTube · @MrDudeJX](https://www.youtube.com/@MrDudeJX)
- [GitHub · JeromeX](https://github.com/JeromeX?tab=repositories)

---

## English

**Manage applications. Detect leftovers. Clean up with control.**

BlackIce Cleaner Pro is a Windows utility for managing installed applications and detecting potential remnants of previously uninstalled software. It combines a modern interface with manual selection, registry backups and a local activity log.

**Free of charge for all individuals for personal, non-professional and non-commercial use.** The source code is not published.

### Features

| Feature | Description |
| --- | --- |
| Windows scan | Checks common application and registry locations. |
| Deep scan | Performs a broader search of accessible local drives, user profiles and hidden locations. |
| Registry deep scan | Searches specifically for eligible registry leftovers. |
| System cleanup | Normal and deep scans for selected categories, with scan targets, findings, file paths and sizes. The deep scan additionally includes DISM analysis. |
| Leftovers | Displays potential folders and registry keys with evidence and protection status. |
| Cleanup | Individual and multiple selection, safety confirmation, registry export before key deletion, Recycle Bin for eligible folders and result verification. |
| App management | Win32, MSI and Store/AppX inventory with filters and multiple selection. |
| Uninstall queue | Sequential supported MSI/AppX uninstalls with an optional follow-up scan and separate cleanup selection. Win32 EXE uninstallers are handled through Windows app settings. |
| Windows features | Opens Windows management for features and protected packages. |
| Uninstall history | Uses available Windows events and the application's local history. |
| Registry backups | Automatic export of affected keys and manual HKCU/HKLM Software export. |
| Log History | Local activity history with timestamps, results, search, filters and confirmed clearing. |
| Interface | Color-coded information, progress, modern dialogs and saved DE/EN language preference. |
| User manual | Integrated German and English documentation. |

### New in version 9.4

- Normal system scan and extended deep scan with optimized file discovery.
- Selectable scan categories, targets, status, finding counts and file sizes.
- Modern BlackIce interface with colored status text and filterable results.
- Clean selected findings or all scan findings regardless of the active filter when using Clean all, including detected Windows update components where applicable.
- Cleanup progress popup with blurred background, current path and cleanup results.
- Locked or changed files are skipped; failed findings remain visible.
- Updated German and English manuals.

**Release status:** Windows build, installer and functional tests have not yet been verified.

### Download and installation

1. Open this repository's **Releases** section.
2. Download the setup executable or installer ZIP for your preferred version, if published.
3. Extract the ZIP if necessary and run the installer.
4. Launch BlackIce Cleaner Pro from the Windows Start menu and choose your language.

Installation requires administrator approval and uses the protected Program Files directory. The application also requests Windows UAC approval at launch when needed. If approval is denied, the application does not start. Scans are started manually. The intended self-contained installer does not require a separate .NET installation.

### System requirements

- Windows x64; the installer requires at least Windows 10 version 1809. A currently supported Windows version is recommended. Actual runtime compatibility must be verified.
- Sufficient free space for backups, depending on scan scope and data volume.
- Administrator privileges for installation and launch; Windows access restrictions still apply.

### Safety and limitations

> [!WARNING]
> Uninstallation and cleanup modify your system. Incorrect identification or deletion can cause data loss, application errors or boot problems. Make a full backup beforehand and review each finding carefully.

A matching name or path alone does not establish that an item is safe to remove. Leftover cleanup requires confirmed attribution and protection checks. Uncertain or system-critical findings remain protected. Cleanup is blocked if the user inventory is incomplete. Administrator privileges do not override these checks. Separate system cleanup covers defined categories such as temporary files, caches, error reports and older logs (at least seven days old). Files are permanently deleted after confirmation. Update components are cleaned using Windows/DISM rather than manual deletion from the component store. Inaccessible areas and reparse points are skipped; Windows logs may be incomplete. Registry exports do not replace full system backups. Complete detection or removal is not guaranteed.

### Support and contact

Bug reports and suggestions are welcome. Include the app version, Windows version, observed behavior and, if useful, anonymized log details. Do not publish personal information, usernames, full registry backups or confidential data.

[YouTube · @MrDudeJX](https://www.youtube.com/@MrDudeJX) · [GitHub · JeromeX](https://github.com/JeromeX?tab=repositories)

---

## Lizenz / License

BlackIce Cleaner Pro ist proprietäre Freeware für den privaten Gebrauch, keine Open-Source-Software. Die vollständigen Nutzungsbedingungen stehen in [LICENSE](LICENSE). Berufliche, gewerbliche und organisatorische Nutzung bedürfen einer gesonderten Erlaubnis. Für Drittkomponenten gelten deren eigene Lizenzen.

BlackIce Cleaner Pro is proprietary freeware for personal use, not open-source software. See [LICENSE](LICENSE) for the full terms. Professional, commercial and organizational use requires separate permission. Third-party components retain their own licenses.

**© 2026 | Malte Speck — Alle Rechte vorbehalten / All rights reserved.**
