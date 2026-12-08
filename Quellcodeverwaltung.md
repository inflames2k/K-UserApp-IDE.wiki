# 5 Quellcodeverwaltung

[← Übersicht](Home) · [← 4 KI: Sicherheit und Datenschutz](KI-Sicherheit-und-Datenschutz) · [Weiter: 6 Deploy →](Deploy)

Die Quellcodeverwaltung nutzt Git. Du öffnest sie über die Aktivitätsleiste oder **Ansicht → Quellcodeverwaltung anzeigen** (Strg+Umschalt+G). Git muss installiert sein (siehe [Kapitel 1](Erste-Schritte)).

![Quellcodeverwaltung](images/quellcodeverwaltung.png)

## Commit

1. Ändere Dateien in deinem Projekt.
2. Gib im Feld „Commit-Nachricht“ eine Nachricht ein.
3. Committe mit Strg+Enter. Sind Änderungen vorgemerkt, werden nur diese committet. Ist nichts vorgemerkt, stagt die IDE alle Änderungen und committet sie.
4. Es gibt auch **Commit & Push**.

Das Menü **Git** bietet: Repository anlegen, Commit, Alle Änderungen stagen, Alle aus dem Index nehmen, Synchronisieren (Pull + Push), Pull, Push, Fetch, Branch wechseln …, Neuer Branch …, Zweig zusammenführen …, Zusammenführen abschließen, Zusammenführen abbrechen …, Zweig umbenennen …, Zweig löschen …, Änderungen zwischenlagern …, Zwischengelagerte Änderungen …, Verlauf anzeigen, Verlauf der aktuellen Datei, Änderungen der aktuellen Datei anzeigen, Nächsten Konflikt öffnen, Nächster Konflikt in der Datei, Voriger Konflikt in der Datei und Name und E-Mail für Commits … („Commit & Push“ gibt es als Knopf bzw. in der Befehlspalette). Dieselben Aktionen findest du im Menü **Weitere Aktionen** (drei Punkte) oben in der Quellcodeverwaltung.

Die Hauptaktion des Commit-Knopfs stellst du in den **Einstellungen** unter „Quellcodeverwaltung“ ein („Hauptaktion des Commit-Knopfs“).

## Zweige, Fetch, Pull und Push

- **Branch wechseln …** zeigt die lokalen und die entfernten Zweige; **Neuer Branch …** legt einen Zweig an und wechselt dorthin. Hast du nicht committete Änderungen, fragt die IDE vor dem Wechsel: „Trotzdem wechseln“ nimmt sie mit, wenn Git das kann; **Zwischenlagern und wechseln** legt sie beiseite und holt sie auf dem neuen Zweig zurück. Hast du im Editor ungespeicherte Änderungen, fragt die IDE vorher: **Speichern und fortfahren** oder **Abbrechen**. Nach dem Wechsel lädt sie die offenen Dateien neu von der Festplatte.
- **Fetch** holt neue Stände vom Server, ohne deine Dateien zu ändern. **Pull** holt und übernimmt sie, aber nur, wenn sich dein Zweig einfach vorspulen lässt (Fast-Forward). **Push** lädt deine Commits hoch, nie mit Gewalt (kein Force). **Synchronisieren** macht erst Pull, dann Push. Ein laufender Vorgang lässt sich in der Fortschrittsleiste mit **Abbrechen** beenden.
- Scheitert ein Pull an nicht committeten Änderungen, bietet die IDE **Zwischenlagern und Pull** an. Gibt es beim Zurückholen Konflikte, bleiben deine Änderungen im Zwischenlager.
- Scheitert nach **Zwischenlagern und wechseln**, **Zwischenlagern und Pull** oder einem Zusammenführen das Zurückholen ohne Konflikt (z. B. weil eine deiner neuen Dateien im Zweig inzwischen versioniert ist), gilt der Vorgang selbst als erfolgreich. Die IDE meldet deutlich „Zurückholen gescheitert“, nennt den Eintrag im Zwischenlager und öffnet auf Wunsch die Liste. Prüfe die Dateien, bevor du den Eintrag erneut anwendest; verwirf ihn nicht, solange du die Änderungen brauchst.
- **Remotes** (Server-Adressen) verwaltest du unter **Remotes verwalten …**. Hat das Repository noch keines, bietet die Quellcodeverwaltung **Veröffentlichen** an. Zugangsdaten gehören nie in die Adresse; die Anmeldung übernimmt der Git Credential Manager.

## Zweige zusammenführen

1. Wähle **Zweig zusammenführen …**, dann den Zweig, dessen Änderungen du in den aktuellen Zweig übernehmen willst, und bestätige.
2. Hast du nicht committete Änderungen, legt die IDE sie vorher ins Zwischenlager und holt sie nach dem Zusammenführen zurück. Gibt es Konflikte, bleiben sie dort, bis du sie selbst zurückholst.
3. Ohne Überschneidungen ist das Zusammenführen sofort fertig. Haben beide Zweige dieselbe Stelle geändert, erscheint oben die Leiste **Zusammenführen läuft** und die betroffenen Dateien stehen unter **Konflikte**.

### Konflikte lösen

- Öffne die Datei. Die Stellen zwischen `<<<<<<<`, `=======` und `>>>>>>>` zeigen deine Fassung (oben, grün hinterlegt) und die des anderen Zweigs (unten, andersfarbig). Steht dazwischen ein Abschnitt ab `|||||||`, ist das der gemeinsame Ausgangsstand (grau).
- Über jeder Stelle steht eine Zeile **Meine | Deren | Beide**, bei Bedarf mit den Zweignamen aus den Markierungen. **Meine** behält deine Zeilen, **Deren** die des anderen Zweigs, **Beide** erst deine, dann deren Zeilen; die Markierungen verschwinden dabei. Das ist eine normale Bearbeitung: **Strg+Z** macht sie rückgängig, und gespeichert wird erst, wenn du speicherst. Du kannst die Stelle auch weiterhin von Hand bearbeiten.
- Oben rechts im Editor zeigt die IDE, wie viele Konflikte in der Datei noch offen sind; mit den Pfeilen springst du zum vorigen bzw. nächsten (auch über **Git › Nächster Konflikt in der Datei** bzw. **Git › Voriger Konflikt in der Datei**). Sind die Markierungen unvollständig, bietet die IDE keine Knöpfe an und nennt die Zeile.
- **Mit der Tastatur:** Springe mit **Nächster Konflikt in der Datei** (Befehlspalette, Strg+Umschalt+P) zur Stelle und wähle dann in der Befehlspalette **Konflikt: Meine übernehmen**, **Konflikt: Deren übernehmen** oder **Konflikt: Beide übernehmen**. Der Befehl wirkt auf die Stelle, in der der Cursor steht, genau wie die Knöpfe.
- Sind alle Stellen gelöst, erscheint dort **Als gelöst markieren**. Der Knopf ist erst nach dem Speichern frei. Alternativ wählst du **Als gelöst markieren** an der Zeile in der Quellcodeverwaltung oder im Rechtsklick-Menü. Stehen noch Markierungen in der Datei, warnt die IDE und markiert nur nach ausdrücklicher Bestätigung.
- Für eine **ganze Datei** gibt es im Rechtsklick-Menü **Meine Version übernehmen …** und **Deren Version übernehmen …** (auch für Binärdateien). Die Datei wird dabei komplett ersetzt; deshalb fragt die IDE vorher und sichert den bisherigen Stand im Dateiverlauf. Wurde die Datei auf einer Seite gelöscht, heißen die Einträge **Datei behalten …** und **Datei löschen …**. Konflikte in **Untermodulen** löst die IDE nicht mit „Meine/Deren“; sie meldet das, und du löst sie außerhalb der IDE.
- Sind alle Dateien gelöst, klickst du in der Leiste auf **Abschließen**. Die IDE legt dann den Merge-Commit an.
- **Abbrechen** in der Leiste (oder **Zusammenführen abbrechen …**) stellt den Stand von vor dem Zusammenführen wieder her. Alles, was du in den Konfliktdateien schon aufgelöst hast, und vorgemerkte Änderungen an anderen Dateien werden dabei zurückgesetzt; deshalb fragt die IDE vorher, nennt die vorgemerkten Dateien und sichert den bisherigen Stand im Dateiverlauf.
- Vor Aktionen, die Dateien auf der Festplatte ersetzen (Zusammenführen, Abbrechen, Meine/Deren Version übernehmen, Zwischenlagern, Anwenden, Zurückholen, Zweig wechseln), fragt die IDE bei ungespeicherten Änderungen: **Speichern und fortfahren** oder **Abbrechen**. Danach lädt sie die offenen Dateien neu.

Während ein Vorgang läuft (Zusammenführen, Zwischenlager, Zweig löschen), sperrt die IDE weitere Git-Aktionen und meldet das verständlich, statt sie durcheinanderlaufen zu lassen. Zusammenführen, Zwischenlagern und Zurückholen lassen sich nicht mittendrin abbrechen; wechselst du das Projekt oder beendest die IDE, wartet sie, bis der Vorgang fertig ist. Läuft im Repository ein Rebase, Cherry-pick, Revert oder eine Fehlersuche (bisect), die außerhalb der IDE begonnen wurde, zeigt die Quellcodeverwaltung einen Hinweis und sperrt Zusammenführen, Zwischenlager, Zweige löschen/umbenennen und „Meine/Deren“; schließe den Vorgang dann außerhalb der IDE ab.

## Zweige löschen und umbenennen

- **Zweig umbenennen …** wählt einen lokalen Zweig und fragt nach dem neuen Namen; ein vorhandener Name wird abgelehnt.
- **Zweig löschen …** zeigt nur lokale Zweige, nie den aktuellen. Nach der Bestätigung löscht Git den Zweig nur, wenn er schon zusammengeführt ist. Sonst meldet die IDE „noch nicht zusammengeführt“ und fragt ein zweites Mal; erst **Trotzdem endgültig löschen** entfernt ihn, und seine eigenen Commits sind dann praktisch verloren.

## Zwischenlager

- **Änderungen zwischenlagern …** legt alle nicht committeten Änderungen beiseite, auch neue Dateien, optional mit Beschreibung. Deine Arbeitskopie ist danach sauber.
- Die Liste **Zwischengelagert** (unter den Änderungen) zeigt jeden Eintrag mit drei Aktionen: **Anwenden** (Eintrag bleibt erhalten), **Zurückholen** (anwenden und danach löschen) und **Verwerfen** (endgültig löschen, mit Rückfrage). Gibt es beim Anwenden Konflikte, bleibt der Eintrag stehen, damit nichts verloren geht.

## Sicherheit

Die Git-Aktionen dieses Kapitels löst nur du aus. Der KI-Assistent kann sie nicht ohne deine Rückfrage starten; seine Freigaben gelten weiterhin nach den Regeln aus [Kapitel 3](KI-Assistent) und [Kapitel 4](KI-Sicherheit-und-Datenschutz). In einem noch nicht vertrauten Repository (siehe unten) laufen Zusammenführen, Zwischenlager und Zweig-Aktionen im abgesicherten Modus; sind sie dort nicht sicher möglich, sperrt die IDE sie.

![Verlauf in der Quellcodeverwaltung](images/git-verlauf.png)

## Git oder Dateiverlauf?

Neben Git sichert die IDE lokal frühere Stände deiner Dateien, den **Dateiverlauf** (siehe [Kapitel 1](Erste-Schritte)). Der Unterschied:

- **Git** hält fest, was du bewusst committest, mit Nachricht, Zweigen und Remote. Nicht committete Arbeit ist nicht geschützt.
- Der **Dateiverlauf** hält jeden gespeicherten Zwischenstand fest, auch ohne Commit und auch ohne Git-Repository, allerdings nur lokal, zeitlich begrenzt (Standard 30 Tage) und nur für Textdateien.
- „Änderungen verwerfen“ in der Quellcodeverwaltung sichert die verworfene Fassung vorher im Dateiverlauf. Gelöschte oder zerschossene Dateien holst du dort zurück: Rechtsklick auf die Datei → **Dateiverlauf** bzw. **Gelöschte Dateien wiederfinden**.
- Der Dateiverlauf gehört nicht ins Repository und wird nicht mitkopiert. Die Datei `.userapp-ide/project-id`, an der die IDE ein Projekt wiedererkennt, steht in den Vorlagen und in neu von der IDE angelegten Repositorys in der `.gitignore` (Eintrag `.userapp-ide/`). In einem bestehenden Repository ohne diesen Eintrag erscheint sie als neue, nicht verfolgte Datei; trage dann `.userapp-ide/` selbst in die `.gitignore` ein.

## Repository klonen

**Datei → Repository klonen …** oder **Repository klonen …** auf der Willkommensseite.

## Repository-Vertrauen

Ein noch ungeprüftes Repository zeigt eine Hinweisleiste; klicke auf **Prüfen …**. Im Dialog „Git-Repository vertrauen?“ wählst du **Vertrauen** oder **Nicht vertrauen**. Vertraue nur Repositories, die du selbst angelegt hast; im Zweifel wählst du **Nicht vertrauen**.

Solange du nicht vertraust, sind Abrufen, Pull, Hochladen und Veröffentlichen gesperrt. Vormerken, Committen und Branches wechseln sowie das Ansehen von Dateien, Unterschieden und Verlauf bleiben meist möglich. Bei manchen Funden (z. B. Untermodulen oder nicht lesbarer Konfiguration) ist auch das gesperrt; der Dialog zeigt unter „Weiterhin möglich“ bzw. „Gesperrt“, was gilt. Deine Entscheidung änderst du später mit dem Befehl „Git: Repository-Vertrauen prüfen …“ in der Befehlspalette.

Weiter: [6 Deploy →](Deploy)
