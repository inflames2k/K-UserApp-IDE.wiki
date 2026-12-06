# 1 Erste Schritte

[← Übersicht](Home) · [Weiter: 2 Emulator und Testnutzer →](Emulator-und-Testnutzer)

## Installation und Erststart

1. Starte das Installationsprogramm der UserApp-IDE und folge den Schritten. Das Installationsprogramm ist nicht digital signiert, deshalb kann Windows SmartScreen warnen. Bestätige die Warnung nur, wenn du das Installationsprogramm aus einer Quelle hast, der du vertraust.
2. Beim ersten Start erscheint der Dialog **Lizenzvereinbarung (EULA)**. Lies den Text und klicke auf **Zustimmen**. Mit **Ablehnen und beenden** schließt sich die IDE – ohne Zustimmung kann sie nicht verwendet werden.
3. Ändern sich die Lizenzbedingungen in einer neuen Version, wirst du erneut gefragt.
4. Die Vereinbarung kannst du später jederzeit lesen: **Hilfe → Über die UserApp-IDE**, Eintrag „Lizenzvereinbarung (EULA) anzeigen“. Dort stehen auch die Drittanbieter-Lizenzen („Drittanbieter-Lizenzen anzeigen“).

Klappt das Speichern der Zustimmung nicht, erscheint „Die Zustimmung konnte nicht gespeichert werden. Bitte versuche es erneut.“ – dann einfach noch einmal auf **Zustimmen** klicken.

### Git

Git gehört nicht zur IDE. Für die Quellcodeverwaltung braucht die IDE Git für Windows (mindestens Version 2.30). Fehlt Git, bietet dir die IDE direkt nach der Zustimmung einmal die Installation an (Dialog „Git ist nicht installiert“; Knöpfe „Installieren …“, „Später“, „Nicht mehr fragen“). Lehnst du ab, findest du das Angebot später in der Quellcodeverwaltung wieder. Die Installation fragt dich vorher noch einmal um Bestätigung. Ist Git zu alt (unter 2.30), zeigt die Quellcodeverwaltung einen Hinweis mit Download-Link.

## Neues Projekt anlegen

1. Wähle **Datei → Neues Projekt …** (Strg+Umschalt+N) oder klicke auf der Willkommensseite auf **Neues Projekt …**.
2. Gib einen **Projektnamen** ein.
3. Wähle eine **Vorlage** (siehe unten). Rechts siehst du, welche Dateien sie enthält.
4. Wähle die **Sprache**: JavaScript oder TypeScript.
5. Lass **Git-Repository anlegen** angehakt, wenn du die Quellcodeverwaltung nutzen möchtest.
6. Wähle den **Zielordner** und bestätige.

![Dialog „Neues Projekt“ mit Vorlagenauswahl](images/neues-projekt.png)

Fehlt etwas, sagt dir die IDE Bescheid („Bitte einen Projektnamen eingeben.“, „Bitte eine Vorlage wählen.“, „Bitte einen Zielordner wählen.“).

### Vorlagen

| Vorlage | Inhalt |
|---|---|
| Leere UserApp | Minimales Gerüst mit `onAppStart` |
| UserApp mit HTML-UI | Gerüst plus `www/index.html`, `www/popup.html`, `www/headerbar.html` |
| UserApp mit eigenen Befehlen | Beispielbefehle `/<AppName>hilfe` und `/<AppName>gruss` |
| UserApp mit Toplisten und Persistenz | Beispielbefehl `/<AppName>stand` |
| UserApp mit Ereignis-Übertragung | Ereignisse zwischen App und `www/index.html` |

### Was im Projekt liegt

- `main.js` (bei TypeScript `src/main.ts`, das nach `main.js` übersetzt wird – geprüft wird dabei nur die Syntax, keine Typen) und `app.config`.
- Ein Ordner `www`. Er ist Pflicht und bleibt auch leer erhalten.
- Eine Datei `.gitignore`.

Fehlt `main.js`, meldet der Emulator: „Im Projektordner fehlt die Datei main.js.“

## Projekt öffnen

- **Datei → Projekt öffnen …** (Strg+O) oder **Projekt öffnen …** auf der Willkommensseite.
- Die Liste **Zuletzt geöffnet** zeigt deine letzten Projekte. Mit Entf entfernst du einen Eintrag nach Rückfrage.
- Existiert ein Ordner nicht mehr, erscheint „Ordner nicht gefunden“. **Aus der Liste entfernen** löscht nur den Listeneintrag, nie den Ordner.
- Über **Datei → Repository klonen …** oder **Repository klonen …** auf der Willkommensseite holst du ein bestehendes Git-Repository.

## Die Willkommensseite

![Hauptansicht der UserApp-IDE](images/hauptansicht.png)

- **Start**: Neues Projekt …, Projekt öffnen …, Repository klonen ….
- **Zuletzt geöffnet**: deine letzten Projekte.
- **Hilfe**: Erste Schritte, Hilfe, Tastenkürzel, KI einrichten (die KI erst, wenn ein Projekt geöffnet ist).
- **Erste Schritte**: eine Checkliste je Projekt – Projekt anlegen oder öffnen, App im Emulator starten, Einen Befehl testen, App veröffentlichen und Deploy-Profil einrichten. Mit **Ausblenden** klappst du sie weg, über **Hilfe** holst du sie zurück.

## Überblick über die Oberfläche

- **Titelleiste mit Menüs**: Datei, Bearbeiten, Ansicht, Ausführen, Git, Hilfe. Mit Alt oder F10 öffnest du die Menüleiste per Tastatur.
- **Aktivitätsleiste** (links): wechselt zwischen den Ansichten, z. B. Explorer, Quellcodeverwaltung und Emulator. Weitere Ansichten findest du im Menü **Ansicht**: Suche, Testnutzer, Daten, Ereignisse, App-Info, Protokoll, Terminal, API-Referenz, Remote-Server.
- **Editor**: hier bearbeitest du deine Dateien. Strg+Tab wechselt zwischen Tabs.
- **Unteres Panel**: Reiter wie Protokoll, Probleme, Testnutzer und Terminal (Strg+J blendet es ein und aus). Probleme zeigt dir die Prüfung deiner Server-Skripte; ohne Funde steht dort „Keine Probleme gefunden.“ Mit Strg+. bietest du Schnellkorrekturen an.
- **KI-Assistent**: ein- und ausblenden mit Strg+Alt+I (siehe [Kapitel 3](KI-Assistent)).
- **Statusleiste**: Git-Branch, „Emulator: gestoppt“ bzw. Laufzeit des Emulators, Problem-Zähler und der KI-Schalter.
- **Befehlspalette** (Strg+Umschalt+P): findet jeden Befehl der IDE.
- **Hilfe** (Umschalt+F1): eingebaute Hilfe mit Kapiteln zu Einstieg, Projekt, Emulator, Vorschau, Testen und mehr.

![Probleme-Panel mit Prüfergebnissen](images/probleme-panel.png)

Die **Sprachebene** der Server-Skripte (Neu, Alt/ES5 oder Eigene Regeln) bestimmt, welche Sprachmittel als Fehler markiert werden. Du änderst sie über den Befehl „Sprachebene wählen …“ in der Befehlspalette.

![Einstellungen der IDE](images/einstellungen.png)

Die **Einstellungen** öffnest du über **Datei → Einstellungen öffnen** (Strg+Komma).

![Hilfe-Dialog der IDE](images/hilfe.png)

Weiter: [2 Emulator und Testnutzer →](Emulator-und-Testnutzer)
