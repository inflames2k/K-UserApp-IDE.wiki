# 9 Debugger

[← Übersicht](Home) · [← 8 Tastenkürzel](Tastenkuerzel)

Mit dem Debugger hältst du deine App im Emulator an einer bestimmten Zeile an, schaust dir die Werte der Variablen an und gehst den Code Schritt für Schritt durch. Er funktioniert mit beiden Laufzeiten (Rhino und Node) und nur im Emulator – nie auf dem Live-Server.

## Haltepunkte setzen

1. Öffne eine JavaScript-Datei deiner App (z. B. `main.js`).
2. Klicke links neben die Zeilennummer. Ein roter Punkt zeigt den Haltepunkt. Ein zweiter Klick entfernt ihn.
3. Alternativ setzt **F9** einen Haltepunkt in der Zeile des Cursors (**Ausführen → Haltepunkt ein/aus**).

Haltepunkte werden pro Projekt gespeichert und sind beim nächsten Öffnen wieder da. Hast du die Datei geändert, aber noch nicht gespeichert, ist der Punkt blass: Er gilt erst nach dem Speichern.

Haltepunkte sind nur im Server-Code der App möglich:

- **TypeScript-Dateien (`.ts`):** In dieser Version gibt es dort keine Haltepunkte. Der Emulator führt den übersetzten JavaScript-Code aus; ein Klick in den Rand zeigt einen Hinweis.
- **Dateien unter `www/`** (HTML-Oberfläche) laufen im Browser der Vorschau, nicht im Emulator – auch dort gibt es keine Haltepunkte.

## Debuggen starten

Starte den Emulator mit Debugger über **Ausführen → Debuggen starten** oder im Panel **Debugger** (Befehl „Debugger anzeigen“) über den Knopf **Debuggen starten**. Läuft der Emulator schon normal, startet die IDE ihn mit Debugger neu.

Solange der Debug-Lauf aktiv ist, steht unten in der Statusleiste **Debug-Lauf** bzw. **Angehalten**; ein Klick darauf öffnet das Panel.

Der normale Start mit F5 läuft weiter ohne Debugger und genauso schnell wie bisher.

## Angehalten: was du siehst

Erreicht die App einen Haltepunkt, hält sie an. Die IDE öffnet die Datei, markiert die aktuelle Zeile und zeigt im Panel **Debugger**:

- **Aufrufliste:** welche Funktionen gerade laufen, oben die aktuelle. Ein Klick springt zur Stelle; Variablen und Auswerten beziehen sich dann auf diese Ebene. Liegt eine Ebene außerhalb deines Projekts (Code des Emulators oder einer Bibliothek), steht dort „(außerhalb des Projekts)“; diese Stelle öffnet die IDE nicht.
- **Variablen:** lokale Variablen, `this`, Variablen umschließender Funktionen und globale Variablen. Objekte und Listen klappst du mit dem Pfeil auf. Eigenschaften mit Getter (eine Funktion hinter der Eigenschaft) zeigt der Debugger als „(Getter)“, ohne sie auszuführen; den Wert holst du dir bei Bedarf über **Auswerten** (z. B. `obj.wert`).
- **Überwachen:** Ausdrücke, die du dauerhaft im Blick behalten willst (z. B. `config.level`). Sie laufen bei jedem Anhalten automatisch erneut in deiner App. Mit Node wertet der Debugger sie nur aus, wenn sie nichts verändern (`n++` oder Speichern lehnt er dort ab). Mit Rhino führt er sie vollständig aus. Trage deshalb nur Ausdrücke ohne Nebenwirkungen ein.
- **Auswerten:** einen Ausdruck eingeben und mit Eingabe bestätigen. Achtung: Der Ausdruck läuft wirklich in deiner App und kann ihre Daten ändern. Läuft er länger als zwei Sekunden, bricht der Debugger ab.

Während die App angehalten ist, sind Vorspulen der Zeit, Testnutzer-Aktionen und das Ändern von Daten gesperrt; die Vorschau reagiert erst wieder nach dem Fortsetzen. Die Uhr des Emulators steht in dieser Zeit still. Speicherst du Dateien, lädt die IDE sie erst nach dem Fortsetzen neu. Mit Node steht in der Pause der ganze Emulator. Eine lange Pause kann deshalb dazu führen, dass Testnutzer der Vorschau nach dem Fortsetzen als „verlassen“ gelten.

## Weitergehen

Die Debug-Leiste im Panel hat diese Knöpfe (alle auch im Menü **Ausführen** und in der Befehlspalette):

| Knopf | Wirkung | Kürzel |
|---|---|---|
| Fortsetzen | läuft bis zum nächsten Haltepunkt weiter | F5 (nur wenn angehalten) |
| Anhalten | hält beim nächsten App-Code an | – |
| Schritt über | führt die aktuelle Zeile aus und hält in der nächsten an | F10 (nur wenn angehalten) |
| Schritt hinein | geht in die aufgerufene Funktion | F11 (nur wenn angehalten) |
| Schritt heraus | läuft bis zum Ende der aktuellen Funktion | Umschalt+F11 |
| Debuggen beenden | beendet den Debug-Lauf und stoppt den Emulator | Umschalt+F5 |

F5, F10 und F11 wirken nur so, solange die App im Debugger angehalten ist. In allen anderen Fällen startet F5 den Emulator, F10 öffnet die Menüleiste und F11 schaltet das Vollbild. Umschalt+F5 stoppt den Emulator wie immer und beendet dabei einen Debug-Lauf.

Mit **Bei Fehler anhalten** hält die App bei jedem Fehler im App-Code an – auch bei Fehlern, die dein Code selbst mit `try … catch` abfängt. Eine `debugger;`-Anweisung im Code hält ebenfalls an.

## Gut zu wissen

- Der Debugger hält nur in deinem App-Code an, nicht im Code des Emulators.
- Im Debug-Lauf mit Rhino läuft die App etwas langsamer, weil Rhino dafür den Code nicht übersetzt, sondern Schritt für Schritt ausführt.
- Wechselst du das Projekt oder schließt die IDE, beendet sie den Debug-Lauf selbst.
- Der KI-Assistent kann den Debugger nicht bedienen.
- Hängt beim Aufklappen oder Auswerten Code deiner App in einer Endlosschleife, bricht der Debugger nach zwei Sekunden ab. Wartet der Code dagegen auf etwas außerhalb von JavaScript, hilft nur **Debuggen beenden**.

[← Übersicht](Home)
