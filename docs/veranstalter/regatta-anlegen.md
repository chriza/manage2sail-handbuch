# Veranstaltung anlegen

**Du brauchst:** den [Vereinszugang](zugang.md) und die fertige Ausschreibung.

1. Klicke in der Liste der Veranstaltungen auf **Neue Veranstaltung**.
2. Gib den Namen ein und klicke auf **Fortfahren**.
3. Fülle unter **Veranstaltung → Veranstaltungsdetails** die Reiter aus, die unten beschrieben sind.
4. Klicke auf **Speichern**.

!!! warning "Rote Zahlen an den Reitern"
    Fehlt ein Pflichtfeld, wird nicht gespeichert, und es erscheint auch keine Meldung. Stattdessen steht an den betroffenen Reitern eine rote Zahl, zum Beispiel **Zahlungen (2)**. Öffne diese Reiter und fülle die rot markierten Felder aus. Gespeichert ist erst, wenn nach dem Klick auf **Speichern** keine rote Zahl mehr da ist.

    Leicht übersehen werden **Haftungsbeschränkung** (Dokumente und Logos), **Rechnungskürzel** und **Überweisungsinformationen** (beide Zahlungen).

!!! danger "Veranstaltungen lassen sich nicht löschen"
    Lege eine Veranstaltung erst an, wenn sie wirklich stattfinden soll, und nicht zum Ausprobieren.

!!! tip "Jedes Jahr dieselbe Regatta?"
    Mit **Tools → Kopiere Veranstaltung** übernimmst du eine frühere Veranstaltung. Prüfe danach alle Termine, Gebühren und Dokumente.

## Grunddaten

| Feld | Bedeutung |
| --- | --- |
| **Name** | Name, wie er in der Ausschreibung steht |
| **Alternative Bezeichnung** | weiterer Name, unter dem Segler die Veranstaltung bei der Suche finden |
| **Ersatz für Info** | Kurzname für den Link zur Veranstaltung, ohne Leerzeichen und Umlaute |
| **Veranstaltungstage** | erster und letzter Tag |
| **Meldezeitraum** | in dieser Zeit können Segler online melden |
| **Sichtbar im INFO** | macht die Veranstaltung öffentlich |
| **Interne Veranstaltung** | nicht öffentlich sichtbar, Segler können aber über ihr Konto melden |
| **Meldungsimport aktiviert** | nur nötig, wenn ihr Meldungen aus Excel übernehmt |

Weiter unten folgen Veranstaltungsort mit **Revier** und **GPS**, mitorganisierende Vereine und Kontaktdaten. An die **Support E-Mail** gehen Fragen der Teilnehmer. Bleibt sie leer, gehen sie an die allgemeine Adresse der Veranstaltung oder des Vereins.

!!! note "Noch nicht in der Übersicht?"
    Bis eine sichtbar geschaltete Veranstaltung in der Übersicht erscheint, können 30 Minuten vergehen.

Enden die Online-Meldungen später als der Meldeschluss der Ausschreibung, etwa für Nachmeldungen, trägst du beim Meldezeitraum das spätere Datum ein. Den höheren Preis regelst du über die [Gebühren](gebuehren.md).

## Dokumente und Logos

- **Dokumente:** Ausschreibung, Segelanweisungen und weitere Unterlagen lädst du mit **Neues Dokument hinzufügen** hoch. Sie stehen dann im INFO zum Herunterladen.
- **Sponsoren:** Logos mit Link für die Veranstaltungsseite.
- **Rechtliche Hinweise:** Datenschutz-Info, Haftungsbeschränkung und Text für den ausgedruckten Haftungsausschluss (Disclaimer). Mit **Kopie vom Club Profil** übernimmst du die Texte eures Vereins.
- **ORM PDF Ausgaben:** Logos für die Listen aus dem ORM.

Die **Haftungsbeschränkung** ist ein Pflichtfeld. Segler müssen ihr zustimmen, bevor sie melden können.

## Zahlungen

- **Zahlungen akzeptiert von:** Auswahl aus den Zahlungsarten, die im Vereinsprofil hinterlegt sind, zum Beispiel Überweisung, PayPal oder Barzahlung. Mit **Nur Club/Verein** steht eine Zahlungsart nur euch beim Check-in zur Verfügung, nicht den Seglern.
- **Überweisungsinformationen:** Bankverbindung für die Segler, Pflichtfeld bei Zahlung per Überweisung
- **Zahlungsziel:** Frist in Tagen
- **Rechnungskürzel:** Vorsatz für die Rechnungsnummern, zum Beispiel `KW2014` für die Kieler Woche 2014. Pflichtfeld, höchstens 10 Buchstaben und Ziffern ohne Leerzeichen und Umlaute
- **Rechnungstext:** Text auf der gedruckten Rechnung

## In Bezug auf das Team

### Prüfung der Meldungen

Hier legst du fest, was beim Check-in geprüft wird. Die Tabelle hat zwei Spalten:

- **Prüfung der Meldung nach:** Diese Punkte müssen erfüllt sein, damit eine Meldung als angenommen gilt.
- **Syncronisieren ins ORM:** Diese Punkte müssen erfüllt sein, damit ein Boot an die Auswertung übergeben wird.

Zur Auswahl stehen **Status - OK**, **Bezahl-Status**, **Versichert**, **Disclaimer**, **Vermessungstatus**, **Lizenz** und drei eigene Punkte, zum Beispiel für das Einverständnis der Eltern.

Bei einer neuen Veranstaltung können mehrere Punkte schon angehakt sein, auch für das ORM. Entferne, was ihr nicht prüft, sonst bleiben Boote beim Check-in hängen.

!!! warning "Ohne Haken kommt jedes Boot ins ORM"
    Ist in der Spalte **Syncronisieren ins ORM** nichts gewählt, wird jede Meldung sofort freigegeben, auch wenn sie noch nicht bezahlt ist. Wähle mindestens einen Punkt, zum Beispiel **Status - OK**.

### Sailor App

Mit **Ist zulässig** gibst du die [SailorApp](../segler/sailorapp.md) für die Teilnehmer frei.

### Nationen mit eigenen Segler-IDs

Wähle nur Länder aus, deren nationale Segler-ID ihr wirklich braucht. Sie wird dann bei der Meldung abgefragt.

## Check-in Einstellungen

- **Info-Dokumente zur Meldung aktivieren:** Segler laden Check-in-Bericht, Disclaimer und Laufzettel vorab aus ihrem Konto herunter und bringen sie unterschrieben mit.
- **On-Site Self Check-In:** Segler checken vor Ort selbst ein, per QR-Code oder NFC-Chip an einem PC oder Tablet.
- **Online Self Check-In:** Segler checken im PORTAL über ihr Konto ein.

## Weiter

Als Nächstes legst du die [Klassen](klassen.md) an.
