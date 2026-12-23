# Wettfahrten und Ergebnisse

Diese Seite beschreibt die normale Punktwertung einer Einheitsklasse im ORM. Für Yardstick, Altersgruppen und Gruppensegeln lies danach [Besondere Wertungen](sonderwertungen.md).

!!! note "Stand dieser Seite"
    Menüs und Bezeichnungen wurden im Dezember 2026 im Testsystem abgeglichen. Die Abläufe stammen aus einer älteren Anleitung und sind noch nicht vollständig nachgeprüft. Probiere sie vor der Regatta im [Testsystem](../aufbau.md#testsystem-zum-uben) aus.

**Du brauchst:** das Recht **ORM Admin** zum Einrichten. Zum Eingeben der Ergebnisse genügt **ORM Scorer**. Die Meldungen sind [übertragen](orm.md).

## Klasse einrichten

1. Öffne **Setup → Klassen** und dort die Klasse.
2. Wähle im Reiter **Allgemein** das Format. Für die meisten Regatten passt eine reine Qualifikationsserie.
3. Lege die Zahl der Wettfahrten fest, die in den Segelanweisungen steht.
4. Trage die übliche Protestzeit in Minuten ein. Bei einzelnen Wettfahrten kannst du sie ändern.
5. Prüfe im Reiter **Wertung** Punktsystem, Streicher und die Auflösung bei Punktgleichheit.
6. Klicke auf **Speichern**.

| Reiter | Inhalt |
| --- | --- |
| **Allgemein** | Format, Wettfahrten, Startgruppen, Kategorien |
| **Wertung** | Punktsystem, Streicher, zusätzliche Wertungen |
| **Berichte / Listen** | was auf Melde- und Ergebnislisten steht |
| **Komitee** | wer als Wettfahrtleitung oder Jury auf den Listen steht. Die Personen legst du vorher unter **Setup → Komitee-Mitglieder** an. |
| **Status** | Punkte für DNC, DNF und andere Abkürzungen |
| **Automatische Benachrichtigungen** | wer bei neuen Anträgen eine E-Mail bekommt |

Mit **von einer anderen Veranstaltung laden** übernimmst du die Einstellungen aus dem Vorjahr.

!!! tip "Angaben zum Geburtsjahr"
    Unter **Berichte / Listen** lässt sich das Geburtsjahr mitdrucken. Nutze das nur, wenn es für die Wertung nötig ist.

## Wettfahrt anlegen

1. Öffne **Wettfahrten** und wähle die Klasse.
2. Klicke beim richtigen Tag auf **Neue Wettfahrt hinzufügen**.
3. Teile die Boote ein. Ohne Gruppen fügst du alle ein.
4. Trage die Startzeit ein.

Mit dem Stift bearbeitest du später Regattagebiet, Zeiten, Bahnlänge, Protestzeit und Faktor. **Kein Streicher** nimmt die Wettfahrt von den Streichern aus.

Geplante Wettfahrten kannst du schon vorab anlegen. Der Zeitplan steht dann im INFO unter **Bekanntmachungen**.

!!! note "Roter Balken über den Wettfahrten"
    „Die angelegten Wettfahrten passen nicht zum definierten Format der Regatta“ erscheint zum Beispiel, wenn noch nicht so viele Wettfahrten angelegt sind, wie im Setup stehen. **zeige mehr** nennt die Einzelheiten.

## Ergebnisse eingeben

1. Klicke bei der Wettfahrt auf die **Uhr**.
2. Wähle, ob du nur Plätze oder auch Zeiten eingibst.
3. Tippe die Segelnummer ohne Nation ins Suchfeld und bestätige das passende Boot mit der Eingabetaste. Gib die Boote in der Reihenfolge des Zieleinlaufs ein.
4. Setze bei Booten ohne Platz die Abkürzung, zum Beispiel DNC, DNF oder BFD. Für alle, die noch fehlen, geht das gemeinsam.
5. Klicke auf **Speichern**.
6. Vergleiche das Ergebnis mit der Zielliste.

- **Totes Rennen:** Gib beiden Booten denselben Platz und bestätige das tote Rennen.
- **Strafen und Wiedergutmachung:** Punkt- und Prozentstrafen sowie RDG trägst du beim jeweiligen Boot ein.
- **Eine Zielliste für mehrere Klassen:** Über **Listen** oben links öffnest du mehrere Klassen zusammen und gibst alles in einem Durchgang ein.

!!! danger "Ergebnisse löschen"
    Beim Löschen verschwinden alle Ergebnisse der Klasse oder Gruppe in dieser Wettfahrt. Das lässt sich nicht rückgängig machen.

## Gesamtergebnis prüfen

Öffne **Gesamtergebnis**, wähle die Klasse und klicke auf **neu berechnen**. Prüfe Streicher, Punktgleichheit und Abkürzungen.

Korrigiere Fehler immer in der Wettfahrt. **Setze manuell die Ergebnisse** überschreibt die Reihenfolge von Hand und macht das Ergebnis schwer nachvollziehbar.

## Listen veröffentlichen

1. Öffne **Listen** und wähle Veranstaltung, Klasse oder Wettfahrt. **Fast Outputs** zeigt die wichtigsten Listen auf einen Blick.
2. Klicke auf **Erstellen** und prüfe die PDF-Datei über **Ansicht**.
3. Klicke auf **veröffentlichen**.

Für jede Liste siehst du Version und Zeitpunkt, getrennt nach Vorschau und veröffentlichter Fassung. Nach einer Korrektur erstellst und veröffentlichst du die Liste neu. Mit **Veröffentlichung rückgängig machen** nimmst du sie wieder zurück.

Kennzeichne eine Liste erst als **offiziell**, wenn Protestzeit und Verhandlungen vorbei sind.
