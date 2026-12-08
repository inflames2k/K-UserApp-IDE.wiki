# 6 Deploy

[← Übersicht](Home) · [← 5 Quellcodeverwaltung](Quellcodeverwaltung) · [Weiter: 7 Fehlersuche und FAQ →](Fehlersuche-und-FAQ)

Beim Deploy lädst du deine App auf einen Server. Du startest das Veröffentlichen in der Ansicht „Veröffentlichen“ (Profil wählen, **Veröffentlichen**) oder über **Ausführen → Veröffentlichen (FTPS/FTP) …**.

## Remote-Profil anlegen

1. Öffne **Ansicht → Remote-Server anzeigen**.
2. Klicke auf den Plus-Knopf.
3. Wähle das Protokoll **FTPS** (Standard: explizit, Port 21), **FTPS implizit** (Port 990) oder **FTP** und trage Host, Port und Nutzer ein. Optional: Ausschlüsse sowie Zeit- und Größengrenze.
4. Das Passwort gibst du im Profil ein. Fehlt es, fragt die IDE beim Verbinden per Dialog „Anmeldung für …“ danach.

![Remote-Server-Ansicht mit Profilen](images/deploy-remote-profile.png)

![Dialog Remote-Profil bearbeiten](images/deploy-remote-profile-dialog.png)

Standardmäßig ist der Zielordner fest: `/ftp/<Name deines Projektordners>`. Der Name des Projektordners muss dafür als Ordner auf dem Server passen. Bei einem Projektprofil kannst du unter „Abweichenden Zielordner verwenden“ einen anderen Ordner unter `/ftp/` angeben; globale Profile schreiben immer nach `/ftp/<Projektordner>`.

## Verbindung testen

Klicke auf **Verbindung testen** (Menü **Ausführen → Remote: Verbindung testen**). Bei FTPS prüft die IDE dabei das Zertifikat des Servers (mindestens TLS 1.2):

- Hat der Server ein Zertifikat einer bekannten Zertifizierungsstelle, das zum Servernamen passt, verbindet die IDE ohne Rückfrage.
- Ist das Zertifikat selbst signiert (oder sonst nicht vertrauenswürdig), zeigt die IDE beim ersten Mal den Fingerprint des Zertifikats. Vergleiche ihn mit dem Wert deines Anbieters und vertraue erst dann. Die IDE merkt sich den Fingerprint. Ändert sich das Zertifikat später, sperrt die IDE die Verbindung; nimm den neuen Fingerprint nur an, wenn dein Anbieter den Wechsel bestätigt hat.
- Auch die Datenverbindungen für Listen und Dateien müssen zum bestätigten Server gehören; sonst bricht die IDE ab, bevor Daten übertragen werden.

FTP ist unverschlüsselt und hat keinen Server-Fingerprint. Du musst es mit **Unverschlüsselte Verbindung ausdrücklich erlauben** bestätigen, und die IDE warnt dich bei jeder Verbindung.

## SFTP-Profil aus Version 1.0.0 auf FTPS umstellen

SFTP wird seit Version 1.1.0 nicht mehr unterstützt. Deine alten SFTP-Profile bleiben sichtbar, verbinden aber nicht (Meldung „SFTP wird nicht mehr unterstützt – bitte Profil auf FTPS oder FTP umstellen“). So stellst du sie um:

1. Wähle das Profil in der Ansicht **Remote-Server** und öffne es zum Bearbeiten.
2. Ändere das Protokoll auf **FTPS** (oder **FTPS implizit**). Der SFTP-Standardport 22 wird dabei auf den FTPS-Port (21 bzw. 990) gesetzt; hattest du einen eigenen Port eingetragen, prüfe, ob er für FTPS passt.
3. Gib das Passwort neu ein. Schlüsseldatei und SSH-Agent gibt es bei FTPS nicht.
4. Speichere und klicke auf **Verbindung testen**.

Beim Umstellen entfernt die IDE das gespeicherte alte Passwort bzw. die Passphrase, den Schlüsselpfad im Profil und den gemerkten SSH-Hostschlüssel. Die Schlüsseldatei auf deinem Rechner bleibt unberührt. Profile, die du nicht mehr brauchst, kannst du löschen; dabei werden die gespeicherten Geheimnisse ebenfalls entfernt. Voraussetzung: Dein Server bietet FTPS an (frage im Zweifel deinen Anbieter).

## Hochladen

- **Abgleich**: vergleicht deine Dateien mit dem Server (Strg+Alt+S).
- **Ausgewählte hochladen**: lädt Dateien hoch (Strg+Alt+U: „Remote: Aktive Datei hochladen“).
- Option **Beim Speichern hochladen**: nur für Entwicklungs-Profile.

## Veröffentlichen

Starte das Veröffentlichen wie oben beschrieben. Es lädt neue und geänderte Dateien hoch. Vorher wird der Server-Ordner lokal gesichert. Es wird nichts installiert oder neu gestartet. Gelöscht wird nur beim Aufräumen bzw. Zurückrollen, und nur nach deiner Bestätigung.

Der Ablauf ist: Sicherung, Vergleich, Upload, bei Bedarf Aufräumen. Bei einem Live-Profil bestätigst du vorher noch einmal. Scheitert die Sicherung, wird nichts hochgeladen.

Die Sicherungen liegen im Projekt unter `.userapp-ide/backups/<Profil>/<Zeitstempel>/` (nicht im Nutzerprofil der IDE; sie werden nie hochgeladen und sind von Git ausgenommen). Je Profil bleiben die letzten 5; Sicherungen mit ungültiger Signatur (verändert, fremd oder mit einem früheren Schlüssel erstellt) zählen dabei nicht mit, werden aber auch nicht gelöscht. Sicherungen, auf die sich ein Aufräumen oder Zurückrollen stützt, bleiben 30 Tage erhalten („aufbewahrt bis …“) und werden in dieser Zeit nicht weggeräumt. Du siehst sie unter „Letzte Sicherungen“ und öffnest sie mit **Ordner öffnen**. Meldungen stehen im „Deploy-Protokoll“ bzw. im „Remote-Protokoll“.

## Aufräumen

Löschst du lokal Dateien, bleiben sie beim normalen Veröffentlichen auf dem Server liegen. Das Aufräumen entfernt sie dort:

1. Schalte im Remote-Profil **Aufräumen vorschlagen** ein (Ansicht **Remote-Server**, Profil bearbeiten). Dort legst du auch die **Schutzliste (nie löschen)** fest – ein Muster je Zeile. Vorgegeben sind `.htaccess`, `.htpasswd`, `.user.ini`, `.well-known`, `uploads`, `logs`, `*.db` und `*.sqlite`. Mit **Leere Ordner entfernen** löscht die IDE auch Ordner, die durch das Aufräumen leer geworden sind.
2. In der Ansicht „Veröffentlichen“ lässt sich das Aufräumen mit dem Haken **Aufräumen vorschlagen** für einen Lauf abschalten.
3. Beim Veröffentlichen zeigt dir die IDE vor dem Upload eine Liste: welche Dateien hochgeladen und welche gelöscht würden, welche bleiben (mit Grund) und welche Sicherung als Grundlage dient. Du wählst **Abbrechen**, **Nur hochladen** oder **Hochladen und löschen**. Bei mehr als 20 Dateien oder mehr als einem Viertel der Server-Dateien musst du zusätzlich „Liste geprüft“ anhaken.

Gelöscht werden nur Dateien, die lokal fehlen, die die IDE selbst hochgeladen hat (laut Deploy-Protokoll), die in der Sicherung stecken und die seitdem auf dem Server nicht geändert wurden. Direkt vor dem Löschen lädt die IDE jede Datei noch einmal und vergleicht sie mit der Sicherung; Abweichungen bleiben stehen. Dateien auf der Schutzliste, fremde Dateien und Reste abgebrochener Uploads der IDE löscht sie nie. Das Aufräumen läuft nur nach einem vollständigen Upload, und erst wenn die Sicherung als „aufbewahrt“ markiert ist – lässt sie sich nicht aufbewahren, löscht die IDE nichts. Ordner auf der Schutzliste gelten samt allem darunter (`uploads` schützt auch `uploads/bild.png`, ohne Rücksicht auf Groß-/Kleinschreibung) und werden auch nie als leerer Ordner entfernt. Es ist gesperrt, wenn mehr als 500 Dateien oder mehr als die Hälfte der Dateien auf dem Server betroffen wären oder lokal gar keine Dateien vorhanden sind.

Gut zu wissen:

- Zwischen dem letzten Vergleich und dem Löschen bleibt ein kurzer Moment, in dem eine Datei noch auf dem Server geändert werden könnte; FTP kennt kein bedingtes Löschen.
- Zeigt ein FTP-Server versteckte Dateien (Name beginnt mit einem Punkt) nicht an, sichert die IDE sie nicht – sie werden dann auch nie gelöscht oder zurückgerollt.

## Zurückrollen

Mit **Zurückrollen …** neben einer Sicherung bringst du den Server auf deren Stand zurück:

1. Die IDE prüft die Sicherung, vergleicht sie mit dem Server und zeigt eine Vorschau in Gruppen: Überschreiben, Wieder anlegen, Löschen (seit der Sicherung von der IDE hochgeladen), „Auf dem Server geändert – Vorsicht“ und „Seit der Sicherung neu, nicht von der IDE – bleibt“.
2. Vorausgewählt ist nur, was die IDE selbst seit der Sicherung geändert hat. Du kannst einzelne Dateien ab- oder anwählen.
3. Klicke auf **Ausgewählte zurückrollen** und bestätige den Dialog.

Vorher sichert die IDE den jetzigen Server-Stand als „Stand vor dem Zurückrollen“. Beide Sicherungen bleiben 30 Tage erhalten; so kannst du auch das Zurückrollen wieder zurücknehmen. Lassen sie sich nicht aufbewahren, ändert die IDE auf dem Server nichts. Scheitert das Schreiben einer einzelnen Datei (z. B. vom Server abgelehnt), wird sie übersprungen und im Ergebnis genannt; die übrigen laufen weiter. Bricht der Vorgang ab, bleiben schon geschriebene Dateien bestehen – die Meldung nennt die Sicherung mit dem Stand davor. Deine lokalen Dateien bleiben unverändert.

Zurückrollen geht nur mit Sicherungen ab Version 1.1.0 (signiert mit einem Schlüssel im Nutzerprofil der IDE). Ältere Sicherungen zeigt die Liste mit „vor 1.1.0 erstellt – nur Ordner öffnen“. Gesperrt ist es auch, wenn die Sicherung zu einem anderen Server oder Zielordner gehört, unvollständig oder verändert ist oder der Server-Ordner nicht vollständig aufgelistet werden kann.

Der KI-Assistent (Claude, Codex, Antigravity) kann weder Aufräumen noch Zurückrollen auslösen und hat keinen Zugriff auf die Sicherungen und den Signaturschlüssel: Lesen, Durchsuchen, Ändern und Löschen in `.userapp-ide/backups` lehnt die IDE ohne Rückfrage ab, in jedem Modus und auch über Befehle, die den Ordner nennen (oder `.userapp-ide` als Ganzes löschen bzw. verschieben). Befehle, die das ganze Projekt durchsuchen (z. B. `grep -r` ohne Ordner), werden nicht abgelehnt, sondern fragen wie bisher nach. Die Sperre wirkt nur über die IDE – was eine KI-CLI ohne Rückfrage selbst ausführt, sieht die IDE nicht.

Weiter: [7 Fehlersuche und FAQ →](Fehlersuche-und-FAQ)
