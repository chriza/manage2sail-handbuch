# Werkzeuge

Diese Zusatzfunktionen findest du in der Veranstaltung unter **Tools**.

Einige Einträge sind je nach Version englisch beschriftet.

[![Geöffnetes Menü Tools mit Meldungsimport, Lade Einträge, Transfer Team To Sailor und Kopiere Veranstaltung](../bilder/portal-tools.png){ .bildschirm width=866 height=370 loading=lazy }](../bilder/portal-tools.png)

## Veranstaltung kopieren

Mit **Kopiere Veranstaltung** legst du aus einer früheren Regatta eine neue an. Die Anleitung steht unter [Veranstaltungen kopieren](kopieren.md).

## Meldungen aus Excel übernehmen

Das lohnt sich, wenn über ein anderes System gemeldet wurde, zum Beispiel bei einer Klassenvereinigung.

1. Setze in den [Grunddaten](regatta-anlegen.md#grunddaten) den Haken bei **Meldungsimport aktiviert**.
2. Öffne **Tools → Meldungsimport** und lade die Vorlage herunter. Das erste Tabellenblatt erklärt alle Spalten auf Englisch.
3. Trage die Meldungen in das Blatt **Teams** ein. Ändere weder den Namen des Blatts noch die Spaltennamen.
4. Speichere die Datei unter eigenem Namen und lade sie hoch.
5. Prüfe die Meldungen unter **Check-in**.

| Pflichtspalte | Inhalt |
| --- | --- |
| `ClassName` | Klasse, zum Beispiel `505` |
| `TeamImportKey` | eindeutiger Schlüssel des Boots, am einfachsten `GER-1234` |
| `TeamSailNumber` | Segelnummer mit Nation, zum Beispiel `GER 1234` |
| `SkipperPersonImportId` | eindeutiger Schlüssel der Person, zum Beispiel `GER1234-Anna-Muster` |
| `SkipperFirstName`, `SkipperLastName` | Vor- und Nachname |

!!! danger "Schlüssel nie doppelt vergeben"
    Kommt ein Schlüssel zweimal vor, überschreibt der zweite Eintrag den ersten. Der Name allein reicht nicht, denn er kann mehrfach vorkommen.

Die Spaltennamen stammen aus einer älteren Vorlage. Maßgeblich ist die Datei, die du aktuell herunterlädst. Probiere den Import vorher mit wenigen Zeilen im [Testsystem](../aufbau.md#testsystem-zum-uben) aus.

## Links und QR-Codes für Website und Aushang

**Tools → Info Links** erzeugt Links zu Meldeliste, Ergebnissen und weiteren Seiten der Regatta, auf Wunsch nach Sprache und Klasse. Zu selbst angelegten Links kannst du einen **QR-Code** herunterladen und zum Beispiel ans Schwarze Brett hängen.

Kurze Adressen bekommst du mit dem Feld **Ersatz für Info** in den [Grunddaten](regatta-anlegen.md#grunddaten).

## An- und Abmelden auf dem Wasser

Mit **On-Site Gates** melden sich Teams per RFID-Armband oder QR-Code vor dem Auslaufen ab und nach der Rückkehr wieder an. So seht ihr, wer noch auf dem Wasser ist. Dafür braucht ihr passende Lesegeräte und eine Regelung in den Segelanweisungen. Kläre den Einsatz früh mit dem [Support](../hilfe.md).
