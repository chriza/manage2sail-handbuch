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
    Lege im echten System nur Veranstaltungen an, die wirklich stattfinden sollen. Zum Üben und Ausprobieren gibt es das [Testsystem](../aufbau.md#testsystem-zum-uben).

!!! tip "Jedes Jahr dieselbe Regatta?"
    Mit **Tools → Kopiere Veranstaltung** übernimmst du eine frühere Veranstaltung. Wie das geht, steht unter [Veranstaltungen kopieren](kopieren.md).

!!! tip "Hilfe direkt am Feld"
    Neben vielen Feldern steht ein **?**. Fahre mit der Maus darüber, dann erscheint eine kurze Erklärung. Einige davon gibt es nur auf Englisch. Die wichtigsten sind hier eingearbeitet.

## Grunddaten

[![Formular Grunddaten im PORTAL mit Name, Veranstaltungstagen, Meldezeitraum und dem Haken Sichtbar im INFO](../bilder/portal-grunddaten.png){ .bildschirm width=866 height=657 loading=lazy }](../bilder/portal-grunddaten.png)

| Feld | Bedeutung |
| --- | --- |
| **Name** | Name, wie er in der Ausschreibung steht |
| **Alternative Bezeichnung** | weiterer Name, unter dem Segler die Veranstaltung bei der Suche finden |
| **Ersatz für Info** | Kurzname, der im Link zur Veranstaltung statt der langen ID steht, ohne Leerzeichen und Umlaute |
| **Veranstaltungstage** | erster und letzter Tag |
| **Meldezeitraum** | in dieser Zeit können Segler online melden und ihre Meldung selbst zurücknehmen |
| **Zeitzone** | damit das INFO die Zeiten in Ortszeit anzeigt |
| **Sichtbar im INFO** | macht die Veranstaltung öffentlich; [bis zu 30 Minuten Verzögerung](#noch-nicht-zu-sehen) |
| **Interne Veranstaltung** | nicht öffentlich sichtbar, Segler können aber über ihr Konto melden |
| **Meldungsimport aktiviert** | nur nötig, wenn ihr [Meldungen über die Excel-Vorlage](werkzeuge.md#meldungen-aus-excel-ubernehmen) übernehmt; schaltet sich nach jedem Import wieder aus |
| **XRR Import aktiviert** | Schnittstelle zu World Sailing. Dafür müssen auch bei den Klassen die Felder für World Sailing (WS) aktiviert sein. |
| **Spotlight** | hebt die Veranstaltung innerhalb des Verbands hervor. Auf der Startseite des INFO können das nur Administratoren. |
| **Hide registration button** | blendet den gelben Meldeknopf der Veranstaltung aus, zum Beispiel wenn für einzelne Klassen auf einer anderen Website gemeldet wird |
| **Note Change Notification Email** | An diese Adresse geht eine E-Mail, sobald jemand die Notiz in seiner Meldung ändert. Das gilt für alle Klassen; für einzelne Klassen trägst du die Adresse bei der Klasse ein. |

Weiter unten folgen Veranstaltungsort mit Nation, **Revier** und **GPS**, mitorganisierende Vereine und Kontaktdaten. Eine Regatta mit **mitorganisierendem Verein** erscheint auch auf dessen Seite. An die **Support E-Mail** gehen Fragen der Teilnehmer. Bleibt sie leer, gehen sie an die allgemeine Adresse der Veranstaltung oder des Vereins.

!!! warning "Nation und GPS"
    Ohne Nation wird die Veranstaltung im INFO nicht unter dem Land gefunden. GPS-Koordinaten trägst du in der Reihenfolge **Breite, Länge** ein.

### Noch nicht zu sehen?

Bis eine sichtbar geschaltete Veranstaltung in der Übersicht im INFO und im ORM erscheint, können 30 Minuten vergehen. Beide laufen auf [eigenen Servern](../aufbau.md#warum-anderungen-nicht-sofort-uberall-ankommen), die ihre Daten erst abgleichen müssen. Plane das ein und schalte die Veranstaltung nicht erst kurz vor dem Termin sichtbar.

### Meldeschluss und Nachmeldungen

Enden die Online-Meldungen später als der Meldeschluss der Ausschreibung, etwa für Nachmeldungen, trägst du beim Meldezeitraum das spätere Datum ein. Den höheren Preis regelst du über die [Gebühren](gebuehren.md).

## Dokumente und Logos

- **Dokumente:** Ausschreibung, Segelanweisungen und weitere Unterlagen lädst du mit **Neues Dokument hinzufügen** hoch. Sie stehen dann im INFO zum Herunterladen.
- **Sponsoren:** Logos mit Link für die Veranstaltungsseite. Die **Gruppe** bestimmt, wo das Logo im INFO steht.
- **Rechtliche Hinweise:** Datenschutz-Info, Haftungsbeschränkung und Text für den ausgedruckten Haftungsausschluss (Disclaimer). Mit **Kopie vom Club Profil** übernimmst du die Texte eures Vereins.
- **ORM PDF Ausgaben:** Logos für die PDF-Listen aus dem ORM. Ohne eigenes Logo wird das Vereinslogo verwendet. Lade hier nur etwas hoch, wenn es für diese Veranstaltung nicht passt.

Die **Haftungsbeschränkung** ist ein Pflichtfeld. Segler müssen ihr zustimmen, bevor sie melden können.

## Zahlungen

- **Zahlungen akzeptiert von:** Auswahl aus den Zahlungsarten, die im Vereinsprofil hinterlegt sind, zum Beispiel Überweisung, PayPal oder Barzahlung. Mit **Nur Club/Verein** steht eine Zahlungsart nur euch beim Check-in zur Verfügung, nicht den Seglern.
- **Überweisungsinformationen:** Bankverbindung für die Segler, Pflichtfeld bei Zahlung per Überweisung
- **Spezifische PayPal eMail:** nur nötig, wenn das Geld an ein anderes PayPal-Konto gehen soll als im Vereinsprofil hinterlegt
- **Zahlungsziel:** Frist in Tagen
- **Standard Mehrwertsteuer:** Vorgabe für neue Artikel
- **Rechnungskürzel:** Vorsatz für die Rechnungsnummern, zum Beispiel `KW2014` für die Kieler Woche 2014. Pflichtfeld, höchstens 10 Buchstaben und Ziffern ohne Leerzeichen und Umlaute
- **Code für die Buchhaltung:** Buchungscode, mit dem ihr Zahlungen im Onlinebanking zuordnen könnt. Die **Veranstaltungsnummer** ist ein Teil davon.
- **Rechnungstext:** Text auf der gedruckten Rechnung

## In Bezug auf das Team

### Prüfung der Meldungen

Hier legst du fest, was beim Check-in geprüft wird. Die Tabelle hat zwei Spalten:

- **Prüfung der Meldung nach:** Diese Punkte müssen erfüllt sein, damit eine Meldung als angenommen gilt.
- **Syncronisieren ins ORM:** Diese Punkte müssen erfüllt sein, damit ein Boot an die Auswertung übergeben wird.

Zur Auswahl stehen **Status - OK**, **Bezahl-Status**, **Versichert**, **Disclaimer**, **Vermessungstatus**, **Lizenz** und drei eigene Punkte, die du selbst benennst, zum Beispiel für das Einverständnis der Eltern.

Je nach Version sind die Spalten englisch beschriftet: **Used Approvals** und **Needed for ORM**. Hier müssen **Status - OK** und **Bezahl-Status** erfüllt sein:

[![Tabelle der Prüfpunkte: Status - OK und Bezahl-Status sind für die Meldung und für das ORM angehakt](../bilder/portal-pruefpunkte.png){ .bildschirm width=866 height=470 loading=lazy }](../bilder/portal-pruefpunkte.png)

Bei einer neuen Veranstaltung können mehrere Punkte schon angehakt sein, auch für das ORM. Entferne, was ihr nicht prüft, sonst bleiben Boote beim Check-in hängen.

!!! warning "Ohne Haken kommt jedes Boot ins ORM"
    Ist in der Spalte **Syncronisieren ins ORM** nichts gewählt, wird jede Meldung sofort freigegeben, auch wenn sie noch nicht bezahlt ist. Wähle mindestens einen Punkt, zum Beispiel **Status - OK**.

### Sailor App

Mit **Ist zulässig** gibst du die [SailorApp](../segler/sailorapp.md) für die Teilnehmer frei. Für einzelne [Klassen](klassen.md#einstellungen-fur-die-meldungen) kannst du sie wieder abschalten.

### Nationen mit eigenen Segler-IDs

Wähle nur Länder aus, deren nationale Segler-ID ihr wirklich braucht. Sie wird dann bei der Meldung abgefragt.

## Check-in Einstellungen

- **Info-Dokumente zur Meldung aktivieren:** Segler laden Check-in-Bericht, Disclaimer und Laufzettel vorab aus ihrem Konto herunter und bringen sie unterschrieben mit. Auf Check-in-Bericht und Disclaimer steht ein QR-Code. Er zeigt beim Einchecken, ob sich die Daten seit dem Ausdruck geändert haben. Der Laufzettel listet auf, was für eine gültige Meldung zu erledigen ist.
- **On-Site Self Check-In:** Segler checken vor Ort selbst ein, per QR-Code oder NFC-Chip an einem PC oder Tablet.
- **Online Self Check-In:** Segler checken im PORTAL über ihr Konto ein.

## Weiter

Als Nächstes legst du die [Klassen](klassen.md) an.
