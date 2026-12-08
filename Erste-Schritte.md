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
- **Update-Button** (Titelleiste, rechts): erscheint nur, wenn eine neuere Version veröffentlicht ist. Ein Klick öffnet einen Dialog mit den Neuerungen. **Herunterladen** öffnet die Release-Seite (<https://github.com/inflames2k/K-UserApp-IDE/releases>) im Browser, **Diese Version überspringen** blendet den Hinweis für diese Version aus, **Später** schließt den Dialog. Die IDE installiert nichts selbst. Die Prüfung schaltest du unter **Einstellungen → Updates** ab.
- **Aktivitätsleiste** (links): wechselt zwischen den Ansichten, z. B. Explorer, Quellcodeverwaltung und Emulator. Weitere Ansichten findest du im Menü **Ansicht**: Suche, Testnutzer, Daten, Ereignisse, App-Info, Protokoll, Terminal, API-Referenz, Remote-Server.
- **Editor**: hier bearbeitest du deine Dateien. Strg+Tab wechselt zwischen Tabs. Du kannst ihn in zwei Gruppen nebeneinander teilen, z. B. um zwei Dateien zu vergleichen: **Strg+\\** (auf deutscher Tastatur **Strg+Alt+T**), **Ansicht → Editor nach rechts teilen** oder Rechtsklick auf einen Tab → **Nach rechts teilen** legt den aktiven Tab in die rechte Gruppe (es braucht mindestens zwei Tabs in der linken Gruppe; jede Datei hat nur einen Tab). Du kannst einen Tab auch mit der Maus auf die rechte Hälfte ziehen. **Strg+Alt+→** bzw. **Strg+Alt+←** schiebt den aktiven Tab in die andere Gruppe. Beim erneuten Öffnen eines Projekts stellt die IDE die zuletzt offenen Dateien samt Gruppe und aktivem Tab wieder her. Ungespeicherte Änderungen werden dabei nicht gemerkt, und Dateien, die es nicht mehr gibt, fehlen einfach. Abschalten kannst du das unter **Einstellungen → Offene Tabs beim Öffnen eines Projekts wiederherstellen**.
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

## Dateiverlauf: einen früheren Stand zurückholen

Die IDE sichert automatisch frühere Stände deiner Dateien. So kommst du zurück, wenn du eine Datei „zerschossen“ oder gelöscht hast, auch ohne Git.

**Was gesichert wird:** Vor jedem Speichern, Umbenennen, Verschieben und Löschen merkt sich die IDE den bisherigen Inhalt der Textdatei. Dazu kommen der Stand vor „Änderungen verwerfen“ (Git), vor einem Zurücknehmen und vor einer Änderung durch die KI sowie Änderungen, die ein anderes Programm an einer Datei macht. Zu jedem Stand siehst du den Zeitpunkt, die Herkunft (von dir gespeichert, KI-Assistent mit Antwortnummer, Git-Verwerfen, vom Server zurückgerollt, Vorlage oder außerhalb der IDE geändert) und die Größe.

**Stand ansehen und wiederherstellen:**

1. Öffne den **Dateiverlauf** per Rechtsklick auf die Datei im Explorer oder auf ihren Editor-Tab, über **Datei → Dateiverlauf anzeigen** oder die Befehlspalette („Dateiverlauf anzeigen“).
2. Links wählst du einen Stand. Rechts siehst du den Unterschied zum aktuellen Inhalt (links der Stand, rechts jetzt).
3. **Wiederherstellen** fragt nach und schreibt den Stand zurück. Der Inhalt davor wird vorher selbst als Stand gesichert, du kannst das Wiederherstellen also wieder rückgängig machen. Hat die Datei im Editor ungespeicherte Änderungen, warnt dich die IDE: Sie gehen beim Wiederherstellen verloren.

**Gelöschte Dateien wiederfinden:** Im Explorer-Kontextmenü, unter **Datei** oder in der Befehlspalette („Gelöschte Dateien wiederfinden“) listet die IDE Dateien auf, die es nicht mehr gibt, aber noch einen Stand haben. **Wiederherstellen** legt sie mit dem letzten Stand neu an, **Verlauf der Datei** zeigt ältere Stände.

**Abgrenzung zu Git:** Der Dateiverlauf ist ein lokales Sicherheitsnetz. Er ersetzt keine Quellcodeverwaltung: Er hat keine Commits, keine Zweige und keinen Server. Er ist nicht Teil deines Projekts und wird nicht mitveröffentlicht oder mitkopiert. Mehr zu Git in [Kapitel 5](Quellcodeverwaltung).

**Wo und wie lange:** Die Stände liegen im Nutzerprofil der IDE (Ordner `history`), nicht im Projektordner. Im Projekt liegt nur die Datei `.userapp-ide/project-id`, an der die IDE ein Projekt auch nach Umbenennen oder Verschieben wiedererkennt. Ein kopierter Projektordner bekommt eine eigene Kennung und damit einen eigenen Verlauf. Unter **Einstellungen → Dateiverlauf** stellst du ein:

- **Dateiverlauf einschalten** (Standard: an).
- **Aufbewahrung in Tagen** (30), **Höchstzahl Stände je Datei** (50), **Gesamtgröße je Projekt** (500 MB): Ältere Stände werden automatisch gelöscht.
- **Größte gesicherte Datei** (1024 KB) und **Ausschlussmuster** (z. B. `*.env, secrets/**`, Muster wie in der Suche).
- Den belegten Speicher des offenen Projekts und **Verlauf dieses Projekts löschen …** (mit Rückfrage; deine Projektdateien bleiben).

**Was nicht gesichert wird:** Binärdateien und Dateien über der eingestellten Größe, alles unter `node_modules`, `.git` und `.userapp-ide`, Dateien, die du über Ausschlussmuster ausnimmst, und verlinkte Ordner (Symlinks, Junctions). Löschst oder verschiebst du einen **Ordner** mit mehr als 2000 Dateien oder dauert das Sichern länger als 10 Sekunden, werden nicht alle Dateien darin gesichert; die IDE löscht dann trotzdem. Bei einzelnen Dateien wartet sie bis zu 2 Sekunden auf die Sicherung. Nicht gespeicherte Änderungen im Editor sind erst nach dem Speichern im Verlauf. Ist der Verlauf ausgeschaltet, entstehen keine neuen Stände (vorhandene bleiben sichtbar).

Die **KI** hat keinen Zugriff auf den Verlauf (siehe [Kapitel 4](KI-Sicherheit-und-Datenschutz)).

Weiter: [2 Emulator und Testnutzer →](Emulator-und-Testnutzer)
