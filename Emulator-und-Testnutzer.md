# 2 Emulator und Testnutzer

[← Übersicht](Home) · [← 1 Erste Schritte](Erste-Schritte) · [Weiter: 3 KI-Assistent →](KI-Assistent)

Der Emulator startet deine App lokal, damit du sie testen kannst, ohne etwas zu veröffentlichen.

![Emulator-Ansicht mit Testnutzern](images/emulator-testnutzer.png)

## Emulator starten und stoppen

1. Öffne dein Projekt.
2. Starte den Emulator mit **Ausführen → Emulator starten** (F5).
3. Stoppen: **Ausführen → Emulator stoppen** (Umschalt+F5). Neustart: Strg+Umschalt+F5.

Willst du deine App an einer bestimmten Zeile anhalten und Variablen ansehen, starte stattdessen mit **Ausführen → Debuggen starten** – mehr dazu in [9 Debugger](Debugger).

Startet der Emulator selbst nicht, siehst du eine Fehlermeldung, z. B. „Der Emulator antwortet nicht (start)“. Versuche dann, ihn erneut zu starten (F5).

Läuft der Emulator, aber die App kann nicht starten, erscheint „App fehlerhaft“ mit einer Meldung wie „Die App konnte nicht starten: main.js Zeile …“. Das ist ein Fehler in deinem Code. Im Reiter **Protokoll** findest du Details; mit dem Suchbegriff „konnte nicht“ filterst du darin schnell nach dieser Meldung.

![App-Startfehler bei laufendem Emulator: „App fehlerhaft“ und im Protokoll gefilterte Meldung „Die App konnte nicht starten: main.js Zeile …“](images/fehler-emulator-start.png)

### Laufzeit: Rhino oder Node

In den Einstellungen wählst du die **Laufzeit**:

- **Rhino** (Standard) führt die Server-Skripte wie die Plattform aus.
- **Node** startet schneller, weicht aber in Details ab.

Der Wechsel gilt ab dem nächsten Start. Bei einem Fehler kannst du auch **Auf Node umschalten** klicken.

### App neu laden

**App neu laden** startet nur die App neu. Nutzer, Verbindungen und Daten bleiben. Speichern lädt die App automatisch neu: Gespeicherte Änderungen an `main.js` und den dort geladenen Dateien starten die App automatisch neu.

## Testnutzer

Mit Testnutzern spielst du verschiedene Rollen durch.

1. Öffne den Reiter **Testnutzer**.
2. Klicke auf **Testnutzer anlegen**.
3. Gib Nick, Geschlecht, Alter (1 bis 120) und Rolle (Mitglied, Moderator oder App-Manager) an.
4. Lass den Nutzer den Kanal betreten.

Solange kein Nutzer im Kanal ist, kannst du nichts senden: „Lass zuerst einen Nutzer den Kanal betreten.“

## Chat und Ereignisse testen

Im Abschnitt **Chat & Ereignis testen** wählst du die **Art der Eingabe**:

- **Chatbefehl**: trage unter „Befehl mit Parametern“ z. B. `/hallo parameter` ein.
- **Client-Ereignis**: gib den **Ereignistyp** und die **Daten (JSON)** an. Sind die Daten kein gültiges JSON, meldet die IDE das.

Wähle unter **Senden als** den Nutzer und klicke auf **Senden**. Läuft der Emulator nicht, erscheint „Der Emulator läuft nicht. Starte ihn zuerst.“

## Zeit vorspulen

Die Leiste **Zeit** (Abschnitt „Lauf“) hilft dir, zeitabhängige Logik zu testen, etwa tägliche Belohnungen oder Toplisten-Resets.

- **+1 min**, **+1 h**, **+1 Tag** spulen die Emulator-Zeit vor.
- **Tageswechsel** springt auf 00:00 Uhr des nächsten Tags.
- Unter **Datum und Uhrzeit** gibst du einen Zeitpunkt an und klickst auf **Setzen** – nur vorwärts.

Fällige `setTimeout`/`setInterval` der App werden der Reihe nach ausgelöst, `Date` liefert die neue Zeit. Ein Neustart des Emulators setzt die Zeit zurück; Live-Server sind nie betroffen.

## Daten

In der Ansicht **Daten** siehst du, was deine App speichert. Pro Schlüssel passen etwa 102.400 Zeichen; kommt ein Wert nahe ans Limit, warnt dich die IDE.

## Vorschau

Die Vorschau zeigt deine HTML-Oberfläche. Öffnen: **Ansicht → Vorschau öffnen** (Strg+Umschalt+V, zur Seite Strg+Alt+V, neu laden Strg+R). In der Leiste wählst du den Nutzer („Als“), den Client-Modus (Applet oder Web) und mit „Weiteres Fenster“ ein zweites Vorschaufenster mit anderem Nutzer.

Mit **Vorschau teilen** (Knopf in der Titelleiste bei geöffnetem Projekt, oder per Befehlspalette) kannst du die Vorschau **Nur speichern** oder **Speichern und veröffentlichen**. Beim Veröffentlichen legt Claude aus der gespeicherten Datei ein Artefakt auf claude.ai an; in der Regel bestätigst du das im Freigabedialog (das hängt an der Einstellung `ai.artifactAskFirst`, Standard: an). Das Veröffentlichen funktioniert nur mit Claude, auch wenn du sonst Codex nutzt. Ist Claude nicht eingerichtet und angemeldet, wird nur gespeichert. Ungespeicherte Änderungen im Editor sind nicht enthalten.

Weiter: [3 KI-Assistent →](KI-Assistent)
