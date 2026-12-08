# 4 KI: Sicherheit und Datenschutz

[← Übersicht](Home) · [← 3 KI-Assistent](KI-Assistent) · [Weiter: 5 Quellcodeverwaltung →](Quellcodeverwaltung)

## Wer entscheidet, was die KI ändern darf?

Du – über den **Modus** (siehe [Kapitel 3](KI-Assistent)):

- **Manuell** fragt vor jeder Dateiänderung im Projekt (Ausnahme: der Übergabeordner `.userapp-ide/workspace` der Agenten) und vor Befehlen, die etwas verändern könnten. Rein lesende Befehle im Projekt laufen in Projekten, denen du vertraust, in der Regel ohne Rückfrage.
- **Bearbeiten** ändert Dateien im Projekt ohne Rückfrage, außer bei geschützten Dateien (z. B. `.git`, `.claude`, `.mcp.json`). Ziele außerhalb des Projekts werden abgelehnt (Temp-Ordner: nur mit Einzelfreigabe).
- **Plan** erkundet erst und ändert nach deiner Zustimmung.
- **Auto** genehmigt, was eine Sicherheitsprüfung besteht. Bei Antigravity baut die IDE es selbst nach: Sie gibt Dateiänderungen im Projekt und als lesend erkannte Befehle (nur im vertrauten Projekt) frei; Löschen, Verschieben, geschützte Dateien, Lesen außerhalb des Projekts und alle anderen Befehle fragen weiter (Schreiben außerhalb des Projekts wird abgelehnt), und es gibt keine zusätzliche Sandbox der Kommandozeile. Befehle laufen dort nur ohne Rückfrage, wenn sie einen Arbeitsordner im Projekt nennen und weder dort noch im Projektordner ein Programm unter dem Namen des Befehls liegt (z. B. `ls.bat`, `node.exe`); Dateien mit solchen Namen oder ausführbarer Endung (`.exe`, `.bat`, `.cmd`, `.ps1` …) legt die KI nie ohne Rückfrage an. Restrisiken: Was Antigravity ohne Freigabeanfrage selbst ausführt, sieht die IDE nicht; lesende Befehle dürfen jede Datei im Projekt lesen (auch `.env`); hast du vorher einen Befehl erlaubt, der z. B. den Ordner wechselt oder Verknüpfungen anlegt, kann ein späterer Befehl anders wirken, als die IDE annimmt; das Zurücksetzen der Auto-Bestätigung beendet laufende Auto-Chats nicht. Bei Claude entscheidet die Kommandozeile selbst; dort können auch Dateien außerhalb des Projekts geändert werden – nutze es bewusst. Bei Codex läuft Auto in einer Sandbox, Ausweitungen fragt die IDE ab; Änderungen im Projekt laufen dort innerhalb der Sandbox ohne Rückfrage, auch an geschützten Dateien.

**Antigravity (Google):** Es gibt nur **Manuell**, **Bearbeiten** und **Plan**. Die IDE beantwortet die Freigaben der Kommandozeile selbst: In **Plan** lehnt sie Änderungen und Befehle ab, in **Bearbeiten** gibt sie Änderungen im Projekt frei. Lesen und Shell-Befehle fragen immer nach; für Befehle gibt es kein „Immer erlauben“. Eigene Erlaubnisregeln, die du in der Antigravity-Kommandozeile selbst eingerichtet hast, kann die IDE nicht übersteuern; was dort erlaubt ist, läuft ohne Rückfrage.

Im Zweifel zeigt dir die Freigabekarte, was genau passieren soll.

![Freigabedialog der KI](images/ki-freigabe.png)

## Emulator-Werkzeuge der KI

Die KI kann den Emulator über lokale Werkzeuge bedienen. Diese laufen über eine lokale, nur für diesen Chat gültige Verbindung (kein Netzwerk-Port) und betreffen nur den Emulator und seine Daten – nie den Live-Server, FTP/FTPS oder Zugangsdaten.

- „App-Daten zurücksetzen“ und das Speichern von Testnutzern fragen jedes Mal einzeln nach.
- Ausgaben des Emulators gehen als nicht vertrauenswürdige Daten an die KI, geschwärzt und gekürzt.
- Schließt du den Chat, räumt die IDE die Fenster und Testnutzer der KI wieder auf.
- Deploy-Sicherungen (`.userapp-ide/backups` im Projekt) sind für die KI gesperrt: Lesen, Durchsuchen, Ändern und Löschen dort lehnt die IDE ohne Rückfrage ab – bei Claude, Codex und Antigravity, in jedem Modus (auch Auto) und auch über Befehle, die den Ordner nennen. Befehle über das ganze Projekt (z. B. `grep -r` ohne Ordner) fragen wie bisher nach. Was eine CLI ohne Rückfrage selbst ausführt (z. B. die Codex-Sandbox), sieht die IDE nicht.

## Dateiverlauf und KI-Änderungen zurücknehmen

Die IDE sichert lokal frühere Stände deiner Dateien (siehe [Kapitel 1](Erste-Schritte)), auch vor jeder Änderung durch die KI. Der Verlauf liegt im Nutzerprofil der IDE, nicht im Projekt, und kann Inhalte deiner Dateien enthalten, auch Zugangsdaten, die in Dateien stehen. Deshalb gilt:

- **Die KI hat keinen Zugriff auf den Verlauf.** Die IDE lehnt Lesen, Suchen und Ändern im Verlaufsordner (und in den Ordnern für Deploy-Protokoll und -Schlüssel im Nutzerprofil) für alle Anbieter ab. Es gibt dafür keinen IDE-Kanal für die KI. Grenzen: Bei Claude gilt die Sperre zusätzlich über Regeln der Kommandozeile; ob diese Regeln mit absoluten Pfaden in jeder Version greifen, ist nicht live geprüft, die Ablehnung durch die IDE gilt unabhängig davon. Bei Codex liest die Sandbox Dateien selbst ohne Rückfrage; die Sperre greift nur, wenn die Sandbox eine Freigabe verlangt. Die Erkennung in Shell-Befehlen ist nicht lückenlos (z. B. bei Variablen oder Platzhaltern).
- **KI-Änderungen zurücknehmen:** Im Chat zeigt eine Karte „Geänderte Dateien“ je Antwort die geänderten Dateien mit einem Knopf zum Zurücksetzen. Das klappt jetzt auch nach einem Neustart der IDE und bei wieder geöffneten Chats: Die IDE nimmt die Änderung aus dem dauerhaften Verlauf zurück. Wurde die Datei nach der KI weiter bearbeitet, fragt die IDE vorher nach und sichert deinen späteren Stand als eigenen Stand. War der Ausgangsstand nicht gesichert (Binärdatei, zu groß, ausgeschlossen), geht es nicht.
- Die Aufbewahrung stellst du unter **Einstellungen → Dateiverlauf** ein; **Verlauf dieses Projekts löschen …** entfernt alle Stände, auch die zum Zurücknehmen.

## Vertrauensdialog

Enthält ein Projekt Einstellungen für die KI-Kommandozeile, fragt die IDE: **KI-Einstellungen dieses Projekts vertrauen?** Solche Einstellungen können beim Start Programme ausführen oder Werkzeuge einbinden. Unter **Details** siehst du, was gefunden wurde, z. B.:

- MCP-Server (`.mcp.json`)
- Hooks (`.claude/settings*.json`)
- Agenten (`.claude/agents`)
- Einstellungen mit MCP-Servern und Hooks (`.codex/`)
- Anweisungen für die KI (`AGENTS.md`)
- Skills und Agenten (`.agents/`)
- Bei Antigravity zusätzlich `GEMINI.md`, `.agents/` bzw. `.agent/` (Regeln, Hooks, MCP-Server, Agenten, Skills) und `.gemini/`

Du hast zwei Möglichkeiten:

1. **Vertrauen und starten** – die Einstellungen werden ausgeführt. Tu das nur bei Projekten, die du selbst angelegt hast oder denen du vertraust.
2. **Nicht starten** – der Chat startet nicht, die Einstellungen werden nicht ausgeführt.

![Vertrauensdialog für KI-Einstellungen](images/vertrauensdialog.png)

## Was geht an den Anbieter?

Deine Nachrichten, angehängte Dateien und Ausgaben von Befehlen werden zur Verarbeitung an den gewählten Anbieter (Claude, Codex oder Antigravity) übermittelt. Dessen Nutzungsbedingungen und Datenschutzerklärung verlinkt die IDE beim Einrichten. Zur Nutzung der KI-Funktionen siehe außerdem Abschnitt 7 der Lizenzvereinbarung (Hilfe → Über die UserApp-IDE).

**Antigravity (Google):** Bei privaten Google-Konten können Interaktionen (Eingaben, Ausgaben und Metadaten) zur Verbesserung der Produkte und Modelle genutzt werden; Mitarbeiter und Auftragnehmer von Google können sie einsehen. Das lässt sich in den Google-Einstellungen abwählen; auch dann werden Daten für Betrieb, Feedback und Sicherheit verarbeitet. Gib nichts Vertrauliches ein. Für Geschäftskonten gelten die Bedingungen des jeweiligen Vertrags. Die IDE startet die Antigravity-Kommandozeile mit abgeschalteter Telemetrie.

## Zugangsdaten

Die IDE liest keine Zugangsdaten. Die Anmeldung beim Anbieter läuft in dessen Kommandozeile im Terminal-Panel. Bei Antigravity gilt nur die Anmeldung mit dem Google-Konto; API-Schlüssel und Google-Cloud-Zugangsdaten aus deiner Umgebung gibt die IDE nicht an die Kommandozeile weiter. Für die Kontingentanzeige ruft die IDE `agy usage --json` auf und übernimmt daraus nur Gruppenname, Verbrauchsanteil und Rücksetzzeit, keine Kontodaten.

## Eigener Codex-Ordner und Neuanmeldung

Für Codex nutzt die IDE einen eigenen Ordner `codex-home` in den IDE-Daten. Darum musst du dich bei Codex in der IDE einmal neu anmelden; die Anmeldung der Desktop-App des Anbieters bleibt davon getrennt.

Weiter: [5 Quellcodeverwaltung →](Quellcodeverwaltung)
