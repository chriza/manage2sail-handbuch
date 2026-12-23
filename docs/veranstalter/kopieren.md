# Veranstaltungen kopieren

Findet eine Regatta jedes Jahr statt, brauchst du sie nicht neu anzulegen. Kopiere die Veranstaltung vom letzten Mal und passe sie an.

!!! warning "Auch eine Kopie lässt sich nicht löschen"
    Prüfe Name und Termine, bevor du auf **Erzeuge Kopie** klickst. Üben kannst du im [Testsystem](../aufbau.md#testsystem-zum-uben).

## Kopie anlegen

1. Öffne die Veranstaltung, die als Vorlage dienen soll. Vergangene findest du in der Liste mit **Abgeschlossene Veranstaltungen ebenfalls anzeigen**.
2. Wähle **Tools → Kopiere Veranstaltung**.
3. Passe unter **Neue Daten** alle Angaben an. **Name**, **Veranstaltungstage** und **Meldezeitraum** sind noch mit den alten Werten ausgefüllt.
4. Trage ein neues **Rechnungskürzel** ein. Es ist ein Pflichtfeld.
5. Setze die Haken bei allem, was du übernehmen willst.
6. Wähle unter **Bootsklasse kopieren** die Klassen aus. Mit **Alle** nimmst du alle auf einmal.
7. Klicke oben rechts auf **Erzeuge Kopie**.

Danach öffnet sich gleich die neue Veranstaltung. Sie ist noch **nicht** im INFO sichtbar, und die Klassen stehen auf **Neu**. Du kannst also in Ruhe alles prüfen, bevor jemand melden kann.

## Was wird übernommen?

| Auswahl | Inhalt | Voreingestellt |
| --- | --- | --- |
| **Copy Location** | Veranstaltungsort | ja |
| **Copy Contact** | Kontaktdaten | ja |
| **Copy Email Addresses** | E-Mail-Adressen | ja |
| **Copy Co-organising clubs** | mitorganisierende Vereine | nein |
| **Kopiere den Bereich „Dokumente & Logos“** | Dokumente, Logos und rechtliche Hinweise, ohne Sponsoren | nein |
| **Copy Sponsors** | Sponsoren | nein |
| **Kopiere „Bezahl“ Bereich** | Zahlungsarten und Angaben zur Rechnung | nein |
| **Kopiere den Abschnitt „Zum Bootsteam gehörend“** | Einstellungen aus [In Bezug auf das Team](regatta-anlegen.md#in-bezug-auf-das-team), zum Beispiel die Prüfpunkte | nein |
| **Kopiere Zahlungskategorien** | [Bezahlkategorien](gebuehren.md#gebuhren) ohne Beträge | nein |
| **Bootsklasse kopieren** | die ausgewählten [Klassen](klassen.md) | nein |

!!! danger "Meldegelder werden nicht kopiert"
    Unter **Gebühren** ist die neue Veranstaltung leer, auch wenn du alle Haken gesetzt hast. Beträge und Zahlungstermine musst du immer selbst [eintragen](gebuehren.md#gebuhren), bevor du die Klassen zum Melden öffnest.

Meldungen der alten Veranstaltung werden nicht übernommen. Regatta-Artikel stehen nicht zur Auswahl; rechne damit, dass du sie neu anlegen musst.

## Danach prüfen

- [ ] Termine, Meldezeitraum und abweichende Tage einzelner Klassen
- [ ] Meldegelder und Zahlungstermine eingetragen
- [ ] Ausschreibung und andere Dokumente durch die aktuellen ersetzt
- [ ] Haftungsbeschränkung, Datenschutztext und Bankverbindung noch richtig
- [ ] Ansprechpartner und Support-E-Mail aktuell
- [ ] Sponsoren und Logos aktuell
- [ ] Regatta-Artikel angelegt
- [ ] Zum Schluss **Sichtbar im INFO** anhaken und die Klassen auf **Anmeldungen möglich** setzen

## Einstellungen im ORM übernehmen

Die Kopie im PORTAL umfasst nicht die Einstellungen der Auswertung, also zum Beispiel Wettfahrten, Streicher und Listen. Diese holst du getrennt:

1. Warte, bis die neue Veranstaltung [im ORM erscheint](orm.md#die-regatta-fehlt-im-orm).
2. Öffne dort **Setup → Klassen** und die Klasse.
3. Klicke auf **von einer anderen Veranstaltung laden** und wähle die frühere Regatta.
4. Vergleiche die Einstellungen mit den neuen Segelanweisungen.

## Nur Meldungen übernehmen

Sollen Meldungen aus einer anderen Veranstaltung übernommen werden, nutze **Tools → Lade Einträge einer anderen M2S Veranstaltung**.
