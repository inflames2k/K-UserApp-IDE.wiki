# 3 KI-Assistent

[← Übersicht](Home) · [← 2 Emulator und Testnutzer](Emulator-und-Testnutzer) · [Weiter: 4 KI: Sicherheit und Datenschutz →](KI-Sicherheit-und-Datenschutz)

Der KI-Assistent hilft dir beim Schreiben, Erklären und Ändern deiner App. Er nutzt die offizielle Kommandozeile von Claude, Codex oder Antigravity (Google). Diese ist ein Angebot eines Drittanbieters und nicht Teil der UserApp-IDE.

![KI-Assistent mit Chat und Eingabefeld](images/ki-chat.png)

Ein- und ausblenden: **Ansicht → KI-Assistent ein-/ausblenden** (Strg+Alt+I). Der KI-Assistent ist verfügbar, sobald ein Projekt geöffnet ist.

## Anbieter einrichten (Claude, Codex oder Antigravity)

Starte die Einrichtung über **KI einrichten** auf der Willkommensseite oder im KI-Panel („KI-Assistent einrichten“). Sie führt dich durch fünf Schritte: **Hinweis**, **Installation**, **Anmeldung**, **Vertrauen**, **Bereit**.

1. **Hinweis**: Klicke auf **Hinweis lesen …**. Du siehst, dass die Kommandozeile ein Drittanbieter-Angebot ist, und dass deine Nachrichten, angehängte Dateien und Befehlsausgaben zur Verarbeitung an den Anbieter übermittelt werden (Links zu dessen Nutzungsbedingungen und Datenschutzerklärung stehen dabei). Bestätige mit **Verstanden, weiter** – erst jetzt wird etwas heruntergeladen.
2. **Installation**: Klicke auf **Installieren**. Braucht dein Anbieter eine neuere Version, bringt **Installieren** sie auf den neuesten Stand. Alternativ geht es über die Windows-Paketverwaltung (winget).
3. **Anmeldung**: Klicke auf **Anmelden**. Die Anmeldung läuft im Terminal-Panel. Der Status zeigt „Angemeldet“, „Nicht angemeldet“ oder „Anmeldestatus unbekannt“; **Erneut prüfen** liest ihn neu. **Abmelden** betrifft nur die IDE, nicht die Desktop-App des Anbieters.
4. **Vertrauen**: siehe [Kapitel 4](KI-Sicherheit-und-Datenschutz).
5. **Bereit**: Du kannst loslegen.

![Einrichtung des KI-Anbieters](images/ki-anbieter-einrichten.png)

Die IDE liest keine Zugangsdaten. Fehlt die Kommandozeile, meldet die IDE: „Die … -CLI wurde nicht gefunden. Installiere sie in der KI-Einrichtung …“.

### Installation und Anmeldung abschließen

Die Schritte **Installation** und **Anmeldung** laufen im Terminal-Panel. So schließt du sie je Anbieter ab:

**Claude**

1. Klicke im Schritt „Installation“ auf **Installieren**. Die Installation läuft im Terminal-Panel („Installation läuft im Terminal …“).
2. Ist sie fertig, zeigt der Assistent den Schritt „Anmeldung“. Klicke auf **Anmelden**.
3. Schließe die Anmeldung im Browser ab. Die Konsole endet von selbst.
4. Zeigt der Assistent danach „Nicht angemeldet“ oder „Anmeldestatus unbekannt“, klicke auf **Erneut prüfen**.

**Codex**

1. Klicke im Schritt „Installation“ auf **Installieren**. Die Installation startet im Terminal-Panel.
2. Bleibt die Konsole nach der Installation offen, erscheint der Knopf **Weiter zur Anmeldung**. Sobald die IDE die Kommandozeile gefunden hat, steht im Assistenten „Installation abgeschlossen – die Konsole kann geschlossen werden.“ Klicke dann auf **Weiter zur Anmeldung**. (Solange die Kommandozeile noch nicht gefunden ist, heißt der Knopf **Installation abbrechen**; klicke ihn nicht, solange der Installer noch arbeitet.) Alternativ klickst du in die Konsole und drückst **Strg+C**. Beachte: Strg+C unterbricht nur, wenn in der Konsole kein Text markiert ist; ist etwas markiert, kopiert es nur.
3. Klicke im Schritt „Anmeldung“ auf **Anmelden**.
4. Schließe die Anmeldung im Browser ab.
5. Klicke auf **Erneut prüfen**, falls der Assistent den neuen Status nicht von selbst zeigt.

**Antigravity**

1. Klicke im Schritt „Installation“ auf **Installieren**. Bleibt die Konsole danach offen, klicke auf **Weiter zur Anmeldung** (oder drücke in der Konsole Strg+C, siehe Codex).
2. Klicke auf **Anmelden**. Die Anmeldekonsole öffnet den Browser; melde dich dort mit deinem Google-Konto an.
3. Nach der Anmeldung zeigt die Seite einen Code. Kopiere ihn.
4. Füge den Code in die Anmeldekonsole der IDE (Terminal-Panel) ein: mit **Strg+V**, **Umschalt+Einfg** oder per Rechtsklick. Der Assistent erinnert dich daran: „Kopiere den im Browser angezeigten Code, füge ihn in die Konsole ein (Strg+V) und bestätige mit Enter.“
5. Bestätige mit **Enter**. Die Konsole endet, und der Assistent zeigt „Angemeldet“ (danach „Vertrauen“ bzw. „Bereit“).
6. Zum **Abmelden** klicke im KI-Panel auf den Knopf **Abmelden**. Antigravity meldet sich nur über die eigene Kommandozeile ab (im stillen Modus lehnt die CLI `/logout` ab). Die IDE öffnet deshalb im Terminal-Panel `agy -i /logout`. Zeigt die CLI zuerst ihre Ersteinrichtung, bestätige sie mit Enter; läuft der Befehl nicht von selbst, gib `/logout` ein. Endet das Terminal, prüft die IDE den Anmeldestatus neu und zeigt „Abgemeldet“ oder „Weiterhin angemeldet“; auch beim nächsten Fokus des Fensters wird neu geprüft.

### Besonderheiten bei Antigravity (Google)

- **Installation:** Die Kommandozeile heißt `agy` und liegt nach der Installation unter `%LOCALAPPDATA%\agy\bin`. Die IDE sucht sie dort und danach im PATH. Verlangt wird mindestens Version 1.5.24; ist deine ältere, aktualisiere sie (in einem Terminal: `agy update`).
- **Anmeldung:** mit deinem Google-Konto in der Kommandozeile (im Terminal-Panel). Zeigt der Browser einen Code an, füge ihn im Terminal-Panel mit Strg+V (oder Rechtsklick) ein und bestätige ihn mit Enter.
- **Abmelden:** Der Knopf **Abmelden** beendet eine laufende Antigravity-Sitzung und öffnet im Terminal-Panel `agy -i /logout` mit einem Hinweis; bei der Ersteinrichtung der CLI bestätige mit Enter, läuft der Befehl nicht von selbst, gib `/logout` ein. Danach prüft die IDE den Status und zeigt „Abgemeldet“ oder „Weiterhin angemeldet“.
- **Grenzen:** Antigravity versteht keine Bilder. Lesen fragt immer nach; Shell-Befehle fragen nach, außer im Modus „Auto“ bei als lesend erkannten Befehlen in einem vertrauten Projekt.

Mehrere Chats können unterschiedliche Anbieter nutzen: Über „Neuer Chat mit …“ wählst du den Anbieter; im Chat steht „Anbieter: …“. Standard-Anbieter und weitere KI-Optionen findest du in den **Einstellungen** unter „KI-Assistent“.

## Modi

Den **Modus** wählst du unter dem Eingabefeld (Umschalt+Tab wechselt ihn).

| Modus | Bedeutung |
|---|---|
| **Manuell** | Fragt vor jeder Änderung. |
| **Bearbeiten** | Bearbeitet Dateien im Projekt ohne Rückfrage, außer bei geschützten Dateien (z. B. `.git`, `.claude`, `.mcp.json`). Ziele außerhalb des Projekts werden abgelehnt (Temp-Ordner: nur mit Einzelfreigabe). |
| **Plan** | Erkundet und legt einen Plan vor, bevor es ändert. |
| **Auto** | Genehmigt Aktionen, die eine Sicherheitsprüfung bestehen, und hält bei Riskantem an. Bei Antigravity gibt die IDE selbst frei (siehe unten). |

![Modus-Auswahl im KI-Chat](images/ki-modi.png)

Beim ersten Aktivieren von **Auto** (je Anbieter einmal) erscheint „Modus Auto aktivieren?“ (Knopf **Auto aktivieren**). Bei Claude entscheidet die Kommandozeile selbst über Freigaben; die IDE fängt Änderungen außerhalb des Projekts nicht ab. Bei Codex läuft Auto in einer Sandbox, Ausweitungen fragt die IDE ab; Änderungen im Projekt laufen dort innerhalb der Sandbox ohne Rückfrage, auch an geschützten Dateien. Der Hinweis am Modus lautet bei Claude: „Auch Dateien außerhalb des Projekts können geändert werden“; bei Codex und Antigravity beschreibt der Dialog, was die IDE selbst freigibt.

Bei **Antigravity** gibt es **Manuell**, **Bearbeiten**, **Plan** und **Auto**. Die IDE beantwortet die Freigaben selbst: In **Bearbeiten** gibt sie Änderungen im Projekt frei (geschützte Ziele fragen weiterhin); in **Plan** lehnt sie jede Änderung und jeden Befehl ab. Lesen fragt in allen Modi nach; für Befehle gibt es kein „Immer erlauben“. Das **Auto** von Antigravity ist von der IDE nachgebaut: Die Kommandozeile läuft weiter im normalen Modus und fragt, die IDE beantwortet nur „einmal erlauben“. Sie gibt Dateiänderungen im Projekt und als lesend erkannte Befehle (nur in einem vertrauten Projekt) selbst frei. Löschen, Verschieben, geschützte Dateien, Lesen außerhalb des Projekts und alle anderen Befehle fragen weiter; Schreiben außerhalb des Projekts wird abgelehnt. Unverpackte PowerShell-Befehle wie `Get-ChildItem` und git-Befehle gelten nicht als lesend und fragen ebenfalls weiter. Anders als bei Codex gibt es keine zusätzliche Sandbox der Kommandozeile; schalte Auto nur bewusst ein.

## Plan umsetzen

Im Modus **Plan** legt die KI erst einen Plan vor. Ist er fertig, erscheint der Dialog „Plan umsetzen?“:

1. Klicke auf **Plan umsetzen**, um loszulegen. Bei Claude bestätigst du damit die Karte, die Kommandozeile setzt den Plan selbst um. Bei Codex wechselt die IDE in den Standardmodus und schickt der KI „Bitte setze den Plan jetzt um.“
2. Oder klicke auf **Weiter planen**, um am Plan zu feilen.

![Dialog „Plan umsetzen?“](images/ki-plan-umsetzen.png)

## Freigaben

Im Modus **Manuell** fragt die KI vor jeder Dateiänderung im Projekt (Ausnahme: der Übergabeordner `.userapp-ide/workspace` der Agenten) und vor Befehlen, die etwas verändern könnten. Rein lesende Befehle im Projekt laufen in Projekten, denen du vertraust, in der Regel ohne Rückfrage. Die Freigabe bestätigst oder lehnst du ab; mit „In dieser Sitzung erlauben“ gilt die Freigabe bis zum Ende der Sitzung; bei einer Dateiänderung heißt das: Weitere Änderungen im Projekt laufen dann wie im Modus Bearbeiten ohne Rückfrage. Für geschützte Dateien, Sicherungen vom Server und das Zurücksetzen von App-Daten gibt es das nicht.

![Freigabedialog der KI](images/ki-freigabe.png)

## Limit-Anzeigen

Eine Leiste zeigt dir, wie voll der Kontext ist (in Prozent und Tokens) und wie viel von deinem Kontingent verbraucht ist: **5 Std.** (5-Stunden-Fenster), **Woche** und – soweit dein Anbieter es liefert – **Monat**. Dazu steht „Neues Kontingent ab …“. Ist es fast aufgebraucht, warnt dich die IDE („Kontingent fast aufgebraucht“); ist es ganz aufgebraucht, ist die Eingabe gesperrt. Bei Antigravity zeigt die Leiste statt „5 Std.“ und „Woche“ das Limit je Modellgruppe, z. B. „Gemini Models – Wochenlimit 3 %“ (verbraucht), samt Zeitpunkt, an dem es sich zurücksetzt (in deiner lokalen Zeit). Die IDE fragt es beim Start und nach jeder Antwort bei `agy usage` ab; ist die Ausgabe nicht lesbar, bleibt die Anzeige weg (dann hilft `/usage` in der Kommandozeile `agy`).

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
