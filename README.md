# Obsidian Worklife

Mein Obsidian-Setup für Arbeitszeiterfassung, Task-Dashboard und Wissensbasis.

**Theme:** Nord Frost · **Font:** Geist · **Stack:** Templater · Dataview · Meta Bind · Tasks · QuickAdd

## Features

### ⏱ Worklog
- Ein- und Ausstempeln per Button
- Live-tickender Tageswert während aktiver Session
- Atmender goldener Glow um Hero-Card wenn Session läuft
- Pause-Icon wenn ausgestempelt
- Sessions-Tabelle mit Edit/Delete pro Eintrag
- Manueller Eintrag für Korrekturen / vergangene Tage
- Created/Modified-Audit-Trail pro Eintrag
- Daten in `_data/Worklog-YYYY.md` (eine Datei pro Jahr, automatisch angelegt)
- Ausklappbare Historie mit Tag/Woche/Monat-Aggregaten

### 📊 Dashboard
- Hero: Anzahl heutiger offener Tasks + Wochen-Progress-Bar
- Stat-Cards: Überfällig (rot bei > 0), Offen Total, Diese Woche
- Drei Task-Tabellen: Heute & Überfällig / Diese Woche / Ohne Datum
- Tasks toggeln, bearbeiten, löschen direkt aus dem Dashboard
- Knowledge-Browser: Cards pro Domain mit Notiz-Counts
- Letzte Aktivität: 5 zuletzt geänderte Wissensnotizen

### 📚 Templates
- **Concept** — Lernnotizen für Konzepte (OSPF, FortiGate-NAT, etc.)
- **Troubleshooting** — Problem dokumentieren mit Symptom/Ursache/Lösung

## Installation

### 1. Repo clonen oder Dateien manuell in den Vault kopieren

```
git clone https://github.com/B4lmoncl/obsidian-worklife.git /tmp/owl
```

Dann in deinen Vault verteilen:

| Quelle | Ziel im Vault |
|---|---|
| `snippets/worklog.css` | `.obsidian/snippets/worklog.css` |
| `snippets/dashboard.css` | `.obsidian/snippets/dashboard.css` |
| `notes/Worklog.md` | `Worklog.md` (Vault-Root) |
| `notes/01 Dashboard.md` | `01 Dashboard.md` (Vault-Root) |
| `templates/Worklog/clockin.md` | `Templates/Worklog/clockin.md` |
| `templates/Worklog/clockout.md` | `Templates/Worklog/clockout.md` |
| `templates/Concept.md` | `Templates/Concept.md` |
| `templates/Troubleshooting.md` | `Templates/Troubleshooting.md` |
| `data/_data/Worklog-2026.md` | `_data/Worklog-2026.md` |

### 2. Plugins installieren

Settings → Community Plugins → Browse:

| Plugin | Zweck |
|---|---|
| Templater | Templates für Stempel-Logik |
| Dataview | Custom-Render von Tasks/Tabellen (JS aktivieren in Settings!) |
| Meta Bind | Render-fähige Buttons |
| Tasks | Task-Management mit Due Dates / Recurring |
| QuickAdd | Quick-Capture für neue Notes/Tasks |

### 3. Plugin-Settings

**Dataview:**
- Enable JavaScript Queries → an
- Enable Inline JavaScript Queries → an

**Templater:**
- Template folder location → `Templates`
- Template Hotkeys → registriere `Templates/Worklog/clockin.md` und `clockout.md` als Commands

**Tasks:**
- Global Filter → `#task` (sorgt dafür, dass nur Tasks mit `#task` gezählt werden)
- Set done date on every completed task → an
- Hotkey "Tasks: Toggle Done" → `Strg+Enter`

**QuickAdd Choices:**
1. **Quick Task** — Type: Capture, Capture To: `01 Dashboard.md`, Format: `- [ ] {{VALUE}} #task`
2. **Quick Note** — Type: Capture, Capture To: `02 Notes.md`, Format: `- {{DATE:HH:mm}} {{VALUE}}`
3. **Neue Lernnotiz** — Type: Template, Template Path: `Templates/Concept.md`, Folder: `03 Knowledge` (Choose folder when creating: an)
4. **Neue Troubleshooting-Notiz** — Type: Template, Template Path: `Templates/Troubleshooting.md`, File Name: `TS-{{VALUE}}`, Folder: `03 Knowledge` (Choose folder when creating: an)

Hotkeys (empfohlen):
- `Strg+Shift+T` → Quick Task
- `Strg+Shift+N` → Quick Note
- `Strg+Shift+L` → Neue Lernnotiz
- `Strg+Shift+R` → Neue Troubleshooting-Notiz

### 4. CSS-Snippets aktivieren

Settings → Appearance → CSS snippets → `worklog` und `dashboard` einschalten

### 5. Vault-Struktur

```
01 Dashboard.md
02 Notes.md           (Scratchpad — leer anlegen)
03 Knowledge/
   Fortinet/
   Networking/
   Linux/
04 Projects/
05 Work/
   Worklog.md
06 Templates/         (= Templates/, alle .md hier)
99 Archive/
_data/
   Worklog-2026.md
_attachments/
```

In Settings → Files & Links → "Default location for new attachments" → `In subfolder under current folder` → Subfolder: `_attachments`

## Task-Syntax

```
- [ ] FortiGate Lab Topo bauen 📅 2026-04-08 ⏫ #task
- [ ] OSPF Recap durcharbeiten 🔁 every monday #task
- [ ] Doku VLAN-Migration 📅 2026-04-15 #task
```

| Marker | Bedeutung |
|---|---|
| `📅 YYYY-MM-DD` | Due Date |
| `⏳ YYYY-MM-DD` | Scheduled |
| `🔁 every monday` | Recurring |
| `⏫` `🔼` `🔽` | Priorität hoch/mittel/niedrig |
| `#task` | Globaler Filter |

Über Command Palette: "Tasks: Create or edit task" — gibt dir ein Modal mit Datepicker statt Emojis tippen.

## Lizenz

MIT — mach was du willst damit.
