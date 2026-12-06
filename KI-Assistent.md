# 3 KI-Assistent

[← Übersicht](Home) · [← 2 Emulator und Testnutzer](Emulator-und-Testnutzer) · [Weiter: 4 KI: Sicherheit und Datenschutz →](KI-Sicherheit-und-Datenschutz)

Der KI-Assistent hilft dir beim Schreiben, Erklären und Ändern deiner App. Er nutzt die offizielle Kommandozeile von Claude oder Codex. Diese ist ein Angebot eines Drittanbieters und nicht Teil der UserApp-IDE.

![KI-Assistent mit Chat und Eingabefeld](images/ki-chat.png)

Ein- und ausblenden: **Ansicht → KI-Assistent ein-/ausblenden** (Strg+Alt+I). Der KI-Assistent ist verfügbar, sobald ein Projekt geöffnet ist.

## Anbieter einrichten (Claude oder Codex)

Starte die Einrichtung über **KI einrichten** auf der Willkommensseite oder im KI-Panel („KI-Assistent einrichten“). Sie führt dich durch fünf Schritte: **Hinweis**, **Installation**, **Anmeldung**, **Vertrauen**, **Bereit**.

1. **Hinweis**: Klicke auf **Hinweis lesen …**. Du siehst, dass die Kommandozeile ein Drittanbieter-Angebot ist, und dass deine Nachrichten, angehängte Dateien und Befehlsausgaben zur Verarbeitung an den Anbieter übermittelt werden (Links zu dessen Nutzungsbedingungen und Datenschutzerklärung stehen dabei). Bestätige mit **Verstanden, weiter** – erst jetzt wird etwas heruntergeladen.
2. **Installation**: Klicke auf **Installieren**. Braucht dein Anbieter eine neuere Version, bringt **Installieren** sie auf den neuesten Stand. Alternativ geht es über die Windows-Paketverwaltung (winget).
3. **Anmeldung**: Klicke auf **Anmelden**. Die Anmeldung läuft im Terminal-Panel. Der Status zeigt „Angemeldet“, „Nicht angemeldet“ oder „Anmeldestatus unbekannt“; **Erneut prüfen** liest ihn neu. **Abmelden** betrifft nur die IDE, nicht die Desktop-App des Anbieters.
4. **Vertrauen**: siehe [Kapitel 4](KI-Sicherheit-und-Datenschutz).
5. **Bereit**: Du kannst loslegen.

![Einrichtung des KI-Anbieters](images/ki-anbieter-einrichten.png)

Die IDE liest keine Zugangsdaten. Fehlt die Kommandozeile, meldet die IDE: „Die … -CLI wurde nicht gefunden. Installiere sie in der KI-Einrichtung …“.

Mehrere Chats können unterschiedliche Anbieter nutzen: Über „Neuer Chat mit …“ wählst du den Anbieter; im Chat steht „Anbieter: …“. Standard-Anbieter und weitere KI-Optionen findest du in den **Einstellungen** unter „KI-Assistent“.

## Modi

Den **Modus** wählst du unter dem Eingabefeld (Umschalt+Tab wechselt ihn).

| Modus | Bedeutung |
|---|---|
| **Manuell** | Fragt vor jeder Änderung. |
| **Bearbeiten** | Bearbeitet Dateien im Projekt ohne Rückfrage, außer bei geschützten Dateien (z. B. `.git`, `.claude`, `.mcp.json`). Ziele außerhalb des Projekts werden abgelehnt (Temp-Ordner: nur mit Einzelfreigabe). |
| **Plan** | Erkundet und legt einen Plan vor, bevor es ändert. |
| **Auto** | Genehmigt Aktionen, die eine Sicherheitsprüfung bestehen, und hält bei Riskantem an. |

![Modus-Auswahl im KI-Chat](images/ki-modi.png)

Beim ersten Aktivieren von **Auto** (je Anbieter einmal) erscheint „Modus Auto aktivieren?“ (Knopf **Auto aktivieren**). Bei Claude entscheidet die Kommandozeile selbst über Freigaben; die IDE fängt Änderungen außerhalb des Projekts nicht ab. Bei Codex läuft Auto in einer Sandbox, Ausweitungen fragt die IDE ab; Änderungen im Projekt laufen dort innerhalb der Sandbox ohne Rückfrage, auch an geschützten Dateien. Der Hinweis am Modus lautet: „Auch Dateien außerhalb des Projekts können geändert werden“.

## Plan umsetzen

Im Modus **Plan** legt die KI erst einen Plan vor. Ist er fertig, erscheint der Dialog „Plan umsetzen?“:

1. Klicke auf **Plan umsetzen**, um loszulegen. Bei Claude bestätigst du damit die Karte, die Kommandozeile setzt den Plan selbst um. Bei Codex wechselt die IDE in den Standardmodus und schickt der KI „Bitte setze den Plan jetzt um.“
2. Oder klicke auf **Weiter planen**, um am Plan zu feilen.

![Dialog „Plan umsetzen?“](images/ki-plan-umsetzen.png)

## Freigaben

Im Modus **Manuell** fragt die KI vor jeder Dateiänderung im Projekt (Ausnahme: der Übergabeordner `.userapp-ide/workspace` der Agenten) und vor Befehlen, die etwas verändern könnten. Rein lesende Befehle im Projekt laufen in Projekten, denen du vertraust, in der Regel ohne Rückfrage. Die Freigabe bestätigst oder lehnst du ab; mit „In dieser Sitzung erlauben“ gilt die Freigabe bis zum Ende der Sitzung; bei einer Dateiänderung heißt das: Weitere Änderungen im Projekt laufen dann wie im Modus Bearbeiten ohne Rückfrage. Für geschützte Dateien, Sicherungen vom Server und das Zurücksetzen von App-Daten gibt es das nicht.

![Freigabedialog der KI](images/ki-freigabe.png)

## Limit-Anzeigen

Eine Leiste zeigt dir, wie voll der Kontext ist (in Prozent und Tokens) und wie viel von deinem Kontingent verbraucht ist: **5 Std.** (5-Stunden-Fenster), **Woche** und – soweit dein Anbieter es liefert – **Monat**. Dazu steht „Neues Kontingent ab …“. Ist es fast aufgebraucht, warnt dich die IDE („Kontingent fast aufgebraucht“); ist es ganz aufgebraucht, ist die Eingabe gesperrt.

![Kontext- und Kontingent-Anzeige](images/ki-limits.png)

## Chats, Verlauf und Warteschlange

- Mehrere Chats laufen parallel in Tabs, jeder mit eigener Sitzung. **KI-Assistent: Neuer Chat** und **KI-Assistent: Verlauf** (Befehlspalette) legen einen Chat an bzw. setzen frühere Chats fort.
- Als Kontext schickt die IDE auf Wunsch die aktive Datei, deine Editor-Auswahl und Diagnosen – als abwählbare Chips.
- Mit Esc brichst du eine laufende Antwort ab.
- Schickst du eine Nachricht, während die KI arbeitet, erscheint sie unter „Wartende Nachrichten“ und kann dort entfernt werden.
- Unter „Modell und Aufwand“ wählst du Modell und Aufwand (Niedrig bis Maximal). Den Aufwand kannst du in der Regel auch während einer Antwort wechseln; bei manchen Chats oder CLI-Versionen geht das nicht, dann erscheint ein Hinweis, nach dem Turn zu wechseln.
- Tippst du `/` im Eingabefeld, öffnet sich das Menü „Befehle“ mit den verfügbaren Chat-Befehlen.

## Anfänger-Modus

In den Einstellungen unter „KI-Assistent“ gibt es den **Anfänger-Modus für die KI**. Die KI erklärt dann einfacher, in kurzen Worten, begründet jede Änderung kurz und erklärt Fachbegriffe. Er gilt ab der nächsten neuen KI-Sitzung; laufende Chats behalten ihren Stand. Im leeren Chat gibt es dazu den Hinweis „Anfänger-Modus einschalten“ und Startvorschläge wie „Neuen Chat-Befehl anlegen“ oder „Meine App erklären“ – ein Klick füllt nur das Eingabefeld, abgeschickt wird erst, wenn du es tust.

Weiter: [4 KI: Sicherheit und Datenschutz →](KI-Sicherheit-und-Datenschutz)
