# 6 Deploy

[← Übersicht](Home) · [← 5 Quellcodeverwaltung](Quellcodeverwaltung) · [Weiter: 7 Fehlersuche und FAQ →](Fehlersuche-und-FAQ)

Beim Deploy lädst du deine App auf einen Server. Du startest das Veröffentlichen in der Ansicht „Veröffentlichen“ (Profil wählen, **Veröffentlichen**) oder über **Ausführen → Veröffentlichen (SFTP/FTP) …**.

## Remote-Profil anlegen

1. Öffne **Ansicht → Remote-Server anzeigen**.
2. Klicke auf den Plus-Knopf.
3. Wähle das Protokoll **SFTP** oder **FTP** und trage Host, Port und Nutzer ein. Optional: Ausschlüsse sowie Zeit- und Größengrenze.
4. Das Passwort (bzw. die Passphrase) gibst du im Profil ein. Fehlt es, fragt die IDE beim Verbinden per Dialog „Anmeldung für …“ danach.

![Remote-Server-Ansicht mit Profilen](images/deploy-remote-profile.png)

![Dialog Remote-Profil bearbeiten](images/deploy-remote-profile-dialog.png)

Standardmäßig ist der Zielordner fest: `/ftp/<Name deines Projektordners>`. Der Name des Projektordners muss dafür als Ordner auf dem Server passen. Bei einem Projektprofil kannst du unter „Abweichenden Zielordner verwenden“ einen anderen Ordner unter `/ftp/` angeben; globale Profile schreiben immer nach `/ftp/<Projektordner>`.

## Verbindung testen

Klicke auf **Verbindung testen** (Menü **Ausführen → Remote: Verbindung testen**). Bei SFTP prüft die IDE dabei den Fingerprint des Servers. Ändert er sich später, sperrt die IDE die Verbindung.

FTP ist unverschlüsselt und hat keinen Server-Fingerprint. Du musst es mit **Unverschlüsselte Verbindung ausdrücklich erlauben** bestätigen, und die IDE warnt dich bei jeder Verbindung.

## Hochladen

- **Abgleich**: vergleicht deine Dateien mit dem Server (Strg+Alt+S).
- **Ausgewählte hochladen**: lädt Dateien hoch (Strg+Alt+U: „Remote: Aktive Datei hochladen“).
- Option **Beim Speichern hochladen**: nur für Entwicklungs-Profile.

## Veröffentlichen

Starte das Veröffentlichen wie oben beschrieben. Es lädt neue und geänderte Dateien hoch. Vorher wird der Server-Ordner lokal gesichert. Es wird nichts gelöscht, installiert oder neu gestartet.

Der Ablauf ist: Sicherung, Vergleich, Upload. Bei einem Live-Profil bestätigst du vorher noch einmal. Scheitert die Sicherung, wird nichts hochgeladen.

Die Sicherungen liegen unter `.userapp-ide/backups/<Profil>/<Zeitstempel>/`; je Profil bleiben die letzten 5. Du siehst sie unter „Letzte Sicherungen“ und öffnest sie mit **Ordner öffnen**. Meldungen stehen im „Deploy-Protokoll“ bzw. im „Remote-Protokoll“.

Weiter: [7 Fehlersuche und FAQ →](Fehlersuche-und-FAQ)
