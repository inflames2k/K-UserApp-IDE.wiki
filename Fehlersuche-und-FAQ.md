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

## Git

**Abrufen und Hochladen sind gesperrt.**
Das Repository ist noch nicht als vertrauenswürdig bestätigt, siehe [Kapitel 5](Quellcodeverwaltung).

**„Git ist nicht installiert oder zu alt (mindestens Version 2.30).“**
Installiere Git für Windows, siehe [Kapitel 1](Erste-Schritte).

## KI

**„Die … -CLI wurde nicht gefunden. Installiere sie in der KI-Einrichtung …“**
Führe die KI-Einrichtung aus ([Kapitel 3](KI-Assistent)).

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
Hat sich bei SFTP der Fingerprint geändert, sperrt die IDE die Verbindung.

Weiter: [8 Tastenkürzel →](Tastenkuerzel)
