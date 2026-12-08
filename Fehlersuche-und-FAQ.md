# 7 Fehlersuche und FAQ

[← Übersicht](Home) · [← 6 Deploy](Deploy) · [Weiter: 8 Tastenkürzel →](Tastenkuerzel)

Hier stehen Meldungen, die die IDE selbst anzeigt, und was sie bedeuten.

## Start und Lizenz

**„Die Zustimmung konnte nicht gespeichert werden. Bitte versuche es erneut.“**
Klicke im Lizenzdialog noch einmal auf **Zustimmen**.

**„Start fehlgeschlagen“**
Probiere **Erneut versuchen**; sonst **Beenden** und die IDE neu starten.

**„Die Lizenzvereinbarung konnte nicht geladen werden …“**
Installiere die IDE neu.

![App-Startfehler: „App fehlerhaft“ mit Meldung im Protokoll](images/fehler-emulator-start.png)

(Das Bild zeigt einen App-Startfehler, siehe unten bei „Projekt und Emulator“.)

## Updates

**Es erscheint kein Update-Button, obwohl es ein neues Release gibt.**
Mögliche Gründe: Du bist offline oder hinter einer Sperre (die IDE meldet das nicht, sie versucht es später wieder). GitHub hat die Anfragen vorübergehend begrenzt (Rate-Limit), dann hilft Warten. Die Einstellung „Automatisch nach Updates suchen“ ist ausgeschaltet. Du hast diese Version übersprungen. Oder das Release ist ein Entwurf bzw. eine Vorabversion. Das Release-Repo ist `inflames2k/K-UserApp-IDE` (<https://github.com/inflames2k/K-UserApp-IDE/releases>); die Benutzerdoku steht im Wiki: <https://github.com/inflames2k/K-UserApp-IDE/wiki>.

## Projekt und Emulator

**„Im Projektordner fehlt die Datei main.js.“**
Der Emulator braucht `main.js` im Projektordner. Bei TypeScript-Projekten entsteht sie aus `src/main.ts`.

**„Ordner nicht gefunden“ (Zuletzt geöffnet)**
Der Ordner wurde verschoben oder gelöscht. **Aus der Liste entfernen** nimmt nur den Eintrag heraus.

**„Der Emulator läuft nicht. Starte ihn zuerst.“**
Starte den Emulator mit F5.

**„Lass zuerst einen Nutzer den Kanal betreten.“**
Lege im Reiter **Testnutzer** einen Nutzer an und lass ihn den Kanal betreten.

**„Bitte ein Alter von 1 bis 120 eingeben.“**
Beim Anlegen eines Testnutzers muss das Alter zwischen 1 und 120 liegen.

**„Die Daten sind kein gültiges JSON.“**
Prüfe die Daten (JSON) beim Senden eines Client-Ereignisses.

**„Achtung: Dieser Wert ist fast so groß wie das Limit von etwa 102.400 Zeichen pro Schlüssel.“**
Teile große Werte auf mehrere Schlüssel auf.

**Die Sprachebene markiert Dinge als Fehler.**
Die Sprachebene (Neu, Alt/ES5 oder Eigene Regeln) bestimmt, welche Sprachmittel als Fehler gelten. Du wechselst sie über „Sprachebene wählen …“. Schnellkorrekturen öffnest du mit Strg+Punkt.

## Dateien und Dateiverlauf

**Ich habe eine Datei zerschossen oder gelöscht – wie komme ich zurück?**
Rechtsklick auf die Datei im Explorer oder auf ihren Tab → **Dateiverlauf**: Links wählst du einen Stand, rechts siehst du den Unterschied, **Wiederherstellen** schreibt ihn zurück. Eine gelöschte Datei findest du über **Datei → Gelöschte Dateien wiederfinden** (auch im Explorer-Kontextmenü und in der Befehlspalette). Das geht auch ohne Git, siehe [Kapitel 1](Erste-Schritte).

**Im Dateiverlauf gibt es keinen Stand zu meiner Datei.**
Ein Stand entsteht erst, wenn du die Datei speicherst und sich der Inhalt dabei ändert. Nicht gespeicherte Änderungen im Editor sind nicht gesichert. Gesichert werden nur Textdateien bis zur eingestellten Größe (Standard 1 MB), nicht Dateien unter `node_modules`, `.git` und `.userapp-ide`, nicht verlinkte Ordner und nicht, was du als Ausschlussmuster eingetragen hast. Prüfe auch, ob **Einstellungen → Dateiverlauf einschalten** an ist und ob der Stand schon nach der Aufbewahrungszeit (Standard 30 Tage) oder der Höchstzahl (50 je Datei) gelöscht wurde.

**Ich habe einen ganzen Ordner gelöscht, aber nicht alle Dateien sind im Verlauf.**
Bei Ordnern sichert die IDE höchstens 2000 Dateien und wartet höchstens 10 Sekunden; darüber hinaus werden Dateien nicht gesichert (das Löschen läuft trotzdem). Bei einzelnen Dateien wartet sie bis zu 2 Sekunden.

**Der Dateiverlauf belegt zu viel Platz.**
Unter **Einstellungen → Dateiverlauf** siehst du den belegten Speicher des Projekts. Verkleinere die Aufbewahrung, die Höchstzahl der Stände oder die Gesamtgröße, nimm große Dateien mit einem Ausschlussmuster aus oder wähle **Verlauf dieses Projekts löschen …**. Der Speicherort ist der Ordner `history` im Nutzerprofil der IDE.

**Ich habe das Projekt kopiert – die Stände sind nicht in der Kopie.**
Jede Kopie bekommt eine eigene Kennung und damit einen eigenen Verlauf; er beginnt leer. Wird der Projektordner nur umbenannt oder verschoben, bleibt der Verlauf erhalten.

**„.userapp-ide/project-id“ erscheint in Git als neue Datei.**
Trage `.userapp-ide/` in die `.gitignore` des Projekts ein (Vorlagen und neu angelegte Repositorys haben den Eintrag schon), siehe [Kapitel 5](Quellcodeverwaltung).

## Git

**Abrufen und Hochladen sind gesperrt.**
Das Repository ist noch nicht als vertrauenswürdig bestätigt, siehe [Kapitel 5](Quellcodeverwaltung).

**„Git ist nicht installiert oder zu alt (mindestens Version 2.30).“**
Installiere Git für Windows, siehe [Kapitel 1](Erste-Schritte).

## KI

**„Die … -CLI wurde nicht gefunden. Installiere sie in der KI-Einrichtung …“**
Führe die KI-Einrichtung aus ([Kapitel 3](KI-Assistent)).

**Antigravity: Die Kommandozeile `agy` wird nicht gefunden oder ist zu alt.**
Die IDE sucht `agy.exe` unter `%LOCALAPPDATA%\agy\bin` und danach im PATH und verlangt mindestens Version 1.5.24. Installiere oder aktualisiere sie in der KI-Einrichtung ([Kapitel 3](KI-Assistent)) bzw. mit `agy update`.

**Antigravity: „Nicht angemeldet“.**
Melde dich in der KI-Einrichtung mit deinem Google-Konto an. Zum Abmelden nutze den Knopf **Abmelden** im KI-Panel. Die IDE öffnet dazu `agy -i /logout` im Terminal-Panel (bei der Ersteinrichtung der CLI mit Enter bestätigen; läuft der Befehl nicht von selbst, gib `/logout` ein) ([Kapitel 3](KI-Assistent)).

**Codex: Der Anmelden-Knopf erscheint nach der Installation nicht.**
Die Konsole der Installation ist vermutlich noch offen, deshalb steht der Assistent noch bei „Installation läuft im Terminal …“. Klicke auf **Weiter zur Anmeldung** (der Knopf heißt **Installation abbrechen**, solange die IDE die Kommandozeile noch nicht gefunden hat; warte dann kurz). Oder klicke in die Konsole und drücke **Strg+C** (nur ohne markierten Text, sonst kopiert Strg+C). Danach erscheint **Anmelden**; hilft das nicht, klicke auf **Erneut prüfen**.

**Antigravity: Wohin mit dem Code aus dem Browser?**
Nach der Google-Anmeldung zeigt die Seite einen Code. Kopiere ihn, klicke in die Anmeldekonsole im Terminal-Panel und füge ihn mit **Strg+V**, **Umschalt+Einfg** oder Rechtsklick ein. Bestätige mit **Enter**. Die Konsole endet dann, und der Assistent zeigt „Angemeldet“.

**Antigravity: Bei der Anmeldung soll ich einen Code einfügen, aber das Einfügen klappt nicht.**
Klicke in das Terminal-Panel und füge den Code mit **Strg+V** (oder **Strg+Umschalt+V**, **Umschalt+Einfg**, Rechtsklick) ein. Bestätige ihn dann mit **Enter**. Das Einfügen funktioniert in jedem Terminal der IDE.

**Antigravity: Eine Antwort hängt oder kommt nicht.**
Brich sie mit Esc ab und schicke die Nachricht erneut. Hilft das nicht, starte einen neuen Chat.

**Antigravity: Bilder gehen nicht, und „Auto“ fragt bei manchen Befehlen weiter.**
Bilder unterstützt Antigravity in der IDE (noch) nicht. Im Modus „Auto“ gibt die IDE nur Dateiänderungen im Projekt und als lesend erkannte Befehle frei; unverpackte PowerShell-Befehle (z. B. `Get-ChildItem`) und git-Befehle fragen weiter. Das Kontingent zeigt die IDE als Wochenlimit je Modellgruppe mit Rücksetzzeit; fehlt die Anzeige, konnte `agy usage` nicht gelesen werden (Version prüfen, mindestens 1.5.24).

**Antigravity: „Der Freigabemodus konnte nicht sicher gesetzt werden“ bzw. „… hat den Freigabemodus selbst gewechselt“.**
Die IDE startet Antigravity nur, wenn sich der gewählte Modus eindeutig setzen und prüfen lässt, und beendet die Sitzung, wenn die Kommandozeile den Modus selbst ändert. Starte einen neuen Chat; tritt es wieder auf, prüfe die Version von `agy` (mindestens 1.5.24) und die Einstellungen in `~/.gemini`.

**„Das Nutzungskontingent ist fast oder ganz aufgebraucht.“ / „Kontingent aufgebraucht“**
Warte bis „Neues Kontingent ab …“. Bis dahin ist die Eingabe gesperrt.

**Der Aufwand lässt sich nicht ändern.**
Bei manchen Chats oder CLI-Versionen geht das während einer Antwort nicht; dann erscheint ein Hinweis, nach dem Turn zu wechseln.

## Deploy

**„Noch kein Server eingerichtet“**
Lege im Bereich „Remote-Server“ ein Profil an.

**„Passwort nicht eingegeben – es wurde nichts hochgeladen.“**
Gib das Passwort im Profil oder in der Passwort-Abfrage beim Verbinden ein und starte erneut.

**„Alles ist schon auf dem Stand des Servers – nichts hochgeladen.“**
Es gibt nichts zu tun.

**„Nicht bestätigt – es wurde nichts hochgeladen.“**
Du hast die Rückfrage nicht bestätigt; starte erneut.

**„Auf dem Server hat sich seit der Sicherung etwas geändert. Diese Datei wurde nicht überschrieben …“**
Starte das Veröffentlichen erneut.

**„Der Name deines Projektordners passt nicht als Zielordner auf dem Server …“**
Der Zielordner ist standardmäßig `/ftp/<Projektordner>` (bei Projektprofilen kannst du einen abweichenden Ordner unter `/ftp/` angeben); benenne den Projektordner passend.

**Verbindung gesperrt.**
Hat sich bei FTPS das (selbst signierte) Zertifikat des Servers geändert, sperrt die IDE die Verbindung. Nimm den neuen Fingerprint nur an, wenn dein Anbieter den Wechsel bestätigt hat.

**„SFTP wird nicht mehr unterstützt – bitte Profil auf FTPS oder FTP umstellen“**
Das Profil stammt aus Version 1.0.0. Stelle es auf FTPS um, wie auf der Seite [Deploy](Deploy#sftp-profil-aus-version-100-auf-ftps-umstellen) beschrieben.

Weiter: [8 Tastenkürzel →](Tastenkuerzel)
