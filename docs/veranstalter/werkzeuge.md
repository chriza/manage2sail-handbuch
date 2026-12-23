# Werkzeuge

Diese Zusatzfunktionen findest du in der Veranstaltung unter **Tools**.

Einige Einträge sind je nach Version englisch beschriftet.

[![Geöffnetes Menü Tools mit Meldungsimport, Lade Einträge, Transfer Team To Sailor und Kopiere Veranstaltung](../bilder/portal-tools.png){ .bildschirm width=866 height=370 loading=lazy }](../bilder/portal-tools.png)

## Veranstaltung kopieren

Mit **Kopiere Veranstaltung** legst du aus einer früheren Regatta eine neue an. Die Anleitung steht unter [Veranstaltungen kopieren](kopieren.md).

## Meldungen aus Excel übernehmen

Das lohnt sich, wenn über ein anderes System gemeldet wurde, zum Beispiel bei einer Klassenvereinigung.

1. Setze in den [Grunddaten](regatta-anlegen.md#grunddaten) den Haken bei **Meldungsimport aktiviert** und speichere.
2. Öffne **Tools → Meldungsimport** und lade die Vorlage herunter. Das erste Tabellenblatt erklärt alle Spalten auf Englisch.
3. Trage die Meldungen in das Blatt **Teams** ein. Ändere weder den Namen des Blatts noch die Spaltennamen.
4. Speichere die Datei unter eigenem Namen und wähle sie unter **Excel Import Dokument** aus. manage2sail zeigt zuerst eine Vorschau und importiert noch nichts.
5. Vergleiche Klassen und Segelnummern und klicke auf **Importiere!**
6. Prüfe die Meldungen unter **Check-in**.

[![Vorschau des Imports mit zehn Segelnummern der Klasse ILCA 7 TEST und dem Knopf Importiere!](../bilder/portal-import-vorschau.png){ .bildschirm width=1024 height=399 loading=lazy }](../bilder/portal-import-vorschau.png)

!!! note "Der Haken gilt nur für einen Import"
    Danach schaltet manage2sail den Meldungsimport wieder aus. Setze den Haken für jede weitere Datei neu.

| Pflichtspalte | Inhalt |
| --- | --- |
| `ClassName` | Klasse, zum Beispiel `505` |
| `TeamImportKey` | eindeutiger Schlüssel des Boots, am einfachsten `GER-1234` |
| `TeamSailNumber` | Segelnummer mit Nation, zum Beispiel `GER 1234` |
| `SkipperPersonImportId` | eindeutiger Schlüssel der Person, zum Beispiel `GER1234-Anna-Muster` |
| `SkipperFirstName`, `SkipperLastName` | Vor- und Nachname |

!!! danger "Schlüssel nie doppelt vergeben"
    Kommt ein Schlüssel zweimal vor, überschreibt der zweite Eintrag den ersten. Der Name allein reicht nicht, denn er kann mehrfach vorkommen.

!!! warning "Schon vorhandene Boote können doppelt entstehen"
    Laut Vorlage aktualisiert der Import ein Boot, wenn es die Segelnummer schon gibt. In unserem Test klappte das bei einer von Hand angelegten Meldung nicht: Danach stand das Boot zweimal in der Liste. Vergleiche deshalb vorher mit den vorhandenen Meldungen.

Nützlich sind außerdem diese Spalten:

| Spalte | Inhalt |
| --- | --- |
| `TeamBoatName`, `TeamNationality` | Bootsname und Nation, zum Beispiel `GER` |
| `Crew1…` und `Crew2…` | erstes und zweites Crewmitglied, jeweils mit eigenem Schlüssel, Vor- und Nachnamen |
| `SkipperGender`, `SkipperDateOfBirth` | `Male` oder `Female`; Geburtsdatum wie `31.12.1990` |
| `HasCheckedApproval` | setzt **Status - OK** |
| `HasPaidApproval` | setzt den **Bezahl-Status**, legt aber keine Rechnung an |

Weitere Crewmitglieder ab dem dritten gehören in das Blatt **CrewMembers**.

!!! danger "Auch „No“ bedeutet Ja"
    Bei den Spalten mit `Has…Approval` zählt jeder Eintrag als Ja, sogar der Text „No“. Lass das Feld leer, wenn der Punkt nicht erfüllt ist.

Maßgeblich ist immer die Vorlage, die du aktuell herunterlädst. Probiere den Import vorher mit wenigen Zeilen im [Testsystem](../aufbau.md#testsystem-zum-uben) aus.

## Links und QR-Codes für Website und Aushang

**Tools → Info Links** erzeugt Links zu Meldeliste, Ergebnissen und weiteren Seiten der Regatta, auf Wunsch nach Sprache und Klasse. Zu selbst angelegten Links kannst du einen **QR-Code** herunterladen und zum Beispiel ans Schwarze Brett hängen.

Kurze Adressen bekommst du mit dem Feld **Ersatz für Info** in den [Grunddaten](regatta-anlegen.md#grunddaten).

## An- und Abmelden auf dem Wasser

Mit **On-Site Gates** melden sich Teams per RFID-Armband oder QR-Code vor dem Auslaufen ab und nach der Rückkehr wieder an. So seht ihr, wer noch auf dem Wasser ist. Dafür braucht ihr passende Lesegeräte und eine Regelung in den Segelanweisungen. Kläre den Einsatz früh mit dem [Support](../hilfe.md).
