# 4 KI: Sicherheit und Datenschutz

[← Übersicht](Home) · [← 3 KI-Assistent](KI-Assistent) · [Weiter: 5 Quellcodeverwaltung →](Quellcodeverwaltung)

## Wer entscheidet, was die KI ändern darf?

Du – über den **Modus** (siehe [Kapitel 3](KI-Assistent)):

- **Manuell** fragt vor jeder Dateiänderung im Projekt (Ausnahme: der Übergabeordner `.userapp-ide/workspace` der Agenten) und vor Befehlen, die etwas verändern könnten. Rein lesende Befehle im Projekt laufen in Projekten, denen du vertraust, in der Regel ohne Rückfrage.
- **Bearbeiten** ändert Dateien im Projekt ohne Rückfrage, außer bei geschützten Dateien (z. B. `.git`, `.claude`, `.mcp.json`). Ziele außerhalb des Projekts werden abgelehnt (Temp-Ordner: nur mit Einzelfreigabe).
- **Plan** erkundet erst und ändert nach deiner Zustimmung.
- **Auto** genehmigt, was eine Sicherheitsprüfung besteht. Bei Claude entscheidet die Kommandozeile selbst; dort können auch Dateien außerhalb des Projekts geändert werden – nutze es bewusst. Bei Codex läuft Auto in einer Sandbox, Ausweitungen fragt die IDE ab; Änderungen im Projekt laufen dort innerhalb der Sandbox ohne Rückfrage, auch an geschützten Dateien.

Im Zweifel zeigt dir die Freigabekarte, was genau passieren soll.

![Freigabedialog der KI](images/ki-freigabe.png)

## Emulator-Werkzeuge der KI

Die KI kann den Emulator über lokale Werkzeuge bedienen. Diese laufen über eine lokale, nur für diesen Chat gültige Verbindung (kein Netzwerk-Port) und betreffen nur den Emulator und seine Daten – nie den Live-Server, FTP/SFTP oder Zugangsdaten.

- „App-Daten zurücksetzen“ und das Speichern von Testnutzern fragen jedes Mal einzeln nach.
- Ausgaben des Emulators gehen als nicht vertrauenswürdige Daten an die KI, geschwärzt und gekürzt.
- Schließt du den Chat, räumt die IDE die Fenster und Testnutzer der KI wieder auf.
- Deploy-Sicherungen darf die KI nur auf ausdrücklichen Wunsch zum Wiederherstellen lesen. Bei Claude gilt das nicht im Modus Auto: Dort laufen lesende Zugriffe darauf ohne Rückfrage. Bei Codex fragt die IDE auch in Auto; was die Sandbox von sich aus liest, sieht die IDE nicht.

## Vertrauensdialog

Enthält ein Projekt Einstellungen für die KI-Kommandozeile, fragt die IDE: **KI-Einstellungen dieses Projekts vertrauen?** Solche Einstellungen können beim Start Programme ausführen oder Werkzeuge einbinden. Unter **Details** siehst du, was gefunden wurde, z. B.:

- MCP-Server (`.mcp.json`)
- Hooks (`.claude/settings*.json`)
- Agenten (`.claude/agents`)
- Einstellungen mit MCP-Servern und Hooks (`.codex/`)
- Anweisungen für die KI (`AGENTS.md`)
- Skills und Agenten (`.agents/`)

Du hast zwei Möglichkeiten:

1. **Vertrauen und starten** – die Einstellungen werden ausgeführt. Tu das nur bei Projekten, die du selbst angelegt hast oder denen du vertraust.
2. **Nicht starten** – der Chat startet nicht, die Einstellungen werden nicht ausgeführt.

![Vertrauensdialog für KI-Einstellungen](images/vertrauensdialog.png)

## Was geht an den Anbieter?

Deine Nachrichten, angehängte Dateien und Ausgaben von Befehlen werden zur Verarbeitung an den gewählten Anbieter (Claude oder Codex) übermittelt. Dessen Nutzungsbedingungen und Datenschutzerklärung verlinkt die IDE beim Einrichten. Zur Nutzung der KI-Funktionen siehe außerdem Abschnitt 7 der Lizenzvereinbarung (Hilfe → Über die UserApp-IDE).

## Zugangsdaten

Die IDE liest keine Zugangsdaten. Die Anmeldung beim Anbieter läuft in dessen Kommandozeile im Terminal-Panel.

## Eigener Codex-Ordner und Neuanmeldung

Für Codex nutzt die IDE einen eigenen Ordner `codex-home` in den IDE-Daten. Darum musst du dich bei Codex in der IDE einmal neu anmelden; die Anmeldung der Desktop-App des Anbieters bleibt davon getrennt.

Weiter: [5 Quellcodeverwaltung →](Quellcodeverwaltung)
