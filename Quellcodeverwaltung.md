# 5 Quellcodeverwaltung

[← Übersicht](Home) · [← 4 KI: Sicherheit und Datenschutz](KI-Sicherheit-und-Datenschutz) · [Weiter: 6 Deploy →](Deploy)

Die Quellcodeverwaltung nutzt Git. Du öffnest sie über die Aktivitätsleiste oder **Ansicht → Quellcodeverwaltung anzeigen** (Strg+Umschalt+G). Git muss installiert sein (siehe [Kapitel 1](Erste-Schritte)).

![Quellcodeverwaltung](images/quellcodeverwaltung.png)

## Commit

1. Ändere Dateien in deinem Projekt.
2. Gib im Feld „Commit-Nachricht“ eine Nachricht ein.
3. Committe mit Strg+Enter. Sind Änderungen vorgemerkt, werden nur diese committet. Ist nichts vorgemerkt, stagt die IDE alle Änderungen und committet sie.
4. Es gibt auch **Commit & Push**.

Das Menü **Git** bietet: Repository anlegen, Commit, Alle Änderungen stagen, Alle aus dem Index nehmen, Synchronisieren (Pull + Push), Pull, Push, Fetch, Branch wechseln …, Neuer Branch …, Verlauf anzeigen, Verlauf der aktuellen Datei, Änderungen der aktuellen Datei anzeigen, Nächsten Konflikt öffnen und Name und E-Mail für Commits … („Commit & Push“ gibt es als Knopf bzw. in der Befehlspalette).

Die Hauptaktion des Commit-Knopfs stellst du in den **Einstellungen** unter „Quellcodeverwaltung“ ein („Hauptaktion des Commit-Knopfs“).

![Verlauf in der Quellcodeverwaltung](images/git-verlauf.png)

## Repository klonen

**Datei → Repository klonen …** oder **Repository klonen …** auf der Willkommensseite.

## Repository-Vertrauen

Ein noch ungeprüftes Repository zeigt eine Hinweisleiste; klicke auf **Prüfen …**. Im Dialog „Git-Repository vertrauen?“ wählst du **Vertrauen** oder **Nicht vertrauen**. Vertraue nur Repositories, die du selbst angelegt hast; im Zweifel wählst du **Nicht vertrauen**.

Solange du nicht vertraust, sind Abrufen, Pull, Hochladen und Veröffentlichen gesperrt. Vormerken, Committen und Branches wechseln sowie das Ansehen von Dateien, Unterschieden und Verlauf bleiben meist möglich. Bei manchen Funden (z. B. Untermodulen oder nicht lesbarer Konfiguration) ist auch das gesperrt; der Dialog zeigt unter „Weiterhin möglich“ bzw. „Gesperrt“, was gilt. Deine Entscheidung änderst du später mit dem Befehl „Git: Repository-Vertrauen prüfen …“ in der Befehlspalette.

Weiter: [6 Deploy →](Deploy)
