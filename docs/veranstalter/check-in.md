# Meldungen und Check-in

Unter **Check-in** verwaltest du alle Meldungen, vom Meldebeginn bis zur Regatta.

## Meldung finden

[![Check-in-Übersicht mit Suche, Filtern und drei Testbooten, davon zwei eingecheckt und eines ausstehend](../bilder/portal-check-in.png){ .bildschirm width=866 height=580 loading=lazy }](../bilder/portal-check-in.png)

Nutze das Suchfeld oder filtere nach Klasse, Bezahlkategorie, Nation, Geschlecht und Status. Voreingestellt ist **Nur aktive**, also gemeldete, ausstehende und eingecheckte Boote. Zurückgewiesene Meldungen siehst du erst, wenn du den Status umstellst.

| Status | Bedeutung |
| --- | --- |
| **Gemeldet** | Meldung ist da, noch kein Prüfpunkt erfüllt |
| **Ausstehend** | ein Teil der Prüfpunkte ist erfüllt |
| **Eingecheckt** | alle Prüfpunkte sind erfüllt |
| **Nicht komplett** | Meldung ist nicht abgeschlossen, zum Beispiel weil eine [verpflichtende Zahlung](klassen.md#verpflichtende-zahlung-nur-online) fehlt |
| **Zurückgewiesen** | vom Verein abgelehnt |
| **Abgebrochen** | Meldung wurde zurückgenommen |

Zwischen **Gemeldet**, **Ausstehend** und **Eingecheckt** wechselt der Status von selbst, je nachdem, welche [Prüfpunkte](regatta-anlegen.md#prufung-der-meldungen) erfüllt sind.

### Meldung hängt auf „Nicht komplett“

Prüfe zuerst die Zahlung: Ist das Geld eingegangen, [verbuche es](#zahlung-verbuchen). Danach ändert sich der Status.

!!! warning "Nach Meldeschluss ändert sich der Status nicht mehr"
    Ist der Meldezeitraum vorbei oder steht die Klasse auf **Registrierung geschlossen, Veranstaltung läuft**, bleibt die Meldung trotz verbuchter Zahlung auf **Nicht komplett**.

So bekommst du sie trotzdem weiter:

1. Notiere das Ende des Meldezeitraums und den Status der Klasse.
2. Verlängere den [Meldezeitraum](regatta-anlegen.md#grunddaten). Hat die Klasse abweichende Meldetage, verlängere sie dort.
3. Setze den [Status der Klasse](klassen.md#status) auf **Anmeldungen möglich**.
4. Prüfe oder verbuche die Zahlung der betroffenen Meldungen und kontrolliere ihren Status.
5. Stelle Meldezeitraum und Status der Klasse wieder zurück.

In der Zwischenzeit können Segler wieder online melden. Erledige die Schritte deshalb direkt nacheinander und sieh danach nach, ob neue Meldungen dazugekommen sind.

Stehen **alle** Meldungen auf „Nicht komplett“, ist bei der Klasse vermutlich **Verpflichtende Zahlung** gesetzt, obwohl ihr Überweisung oder Barzahlung anbietet.

## Boot einchecken

1. Klicke bei der Meldung auf **Bearbeiten**.
2. Vergleiche Segelnummer, Crew und Notfallkontakt mit den Angaben des Teams.
3. [Verbuche die Zahlung](#zahlung-verbuchen), falls sie noch offen ist.
4. Setze unter **Bestätigungen** die erledigten Punkte.
5. Klicke auf **Speichern & Schließen**.

[![Geöffnete Meldung mit Segelnummer, Bootsname und den Bestätigungen Status - OK und Bezahl-Status](../bilder/portal-meldung.png){ .bildschirm width=866 height=595 loading=lazy }](../bilder/portal-meldung.png)

**Status - OK** kannst du auch direkt in der Übersicht anhaken. Eine rote Sprechblase in der Übersicht zeigt, dass das Team eine Notiz hinterlassen hat.

Steht dort nicht **Eingecheckt**, fehlt noch ein Prüfpunkt.

## Zahlung verbuchen

Den **Bezahl-Status** kannst du nicht von Hand anhaken. Er ergibt sich aus der Rechnung.

1. Öffne in der Meldung den Reiter **Rechnungen**.
2. Öffne die vorhandene Rechnung. Gibt es keine, klicke auf **Neue Rechnung**; das Meldegeld ist dann schon eingetragen.
3. Prüfe bei einer neuen Rechnung die **Adresse des Empfängers**. Vorbelegt ist die angemeldete Person aus dem Regattabüro. Die Adresse des Teams übernimmst du mit **Adresse eintragen von**.
4. Wähle den **Zahlungstyp**, zum Beispiel **Barzahlung**. Ohne ihn passiert im nächsten Schritt nichts.
5. Klicke auf **Zahlung abschließen**. Über den Pfeil daneben lädst du die Rechnung gleich mit herunter.

Danach steht die Rechnung auf **Bezahlt**.

!!! tip "Rechnung bezahlt, Bezahl-Status leer?"
    Das kann passieren, wenn du die Rechnung gerade erst über **Neue Rechnung** angelegt hast. Öffne die Meldung noch einmal und klicke auf **Speichern & Schließen**. Danach stimmt der **Bezahl-Status** auch in der Übersicht. **Force PAID state** brauchst du dafür nicht.

!!! note "Bezahlt ohne Rechnung"
    Wurde außerhalb von manage2sail bezahlt und es gibt keine Rechnung, setzt **Force PAID state** den Bezahl-Status direkt. Solche Meldungen tragen in der Übersicht ein Ausrufezeichen. Gibt es eine Rechnung, verbuche immer dort.

## Zahlung löschen

Das brauchst du, wenn eine Zahlung falsch verbucht ist oder ein Team seine bezahlte Meldung zurücknehmen möchte.

1. Öffne in der Meldung den Reiter **Rechnungen**. Schneller geht es in der Übersicht über den Einkaufswagen.
2. Klicke bei der Rechnung auf **Zeige Bezahlungen**.
3. Klicke in der Zeile der **Zahlung** auf **Löschen** und bestätige mit **Ja**.

[![Reiter Rechnungen mit aufgeklappter Zahlung, in deren Zeile rechts die Schaltfläche Löschen steht](../bilder/portal-zahlung-loeschen.png){ .bildschirm width=980 height=340 loading=lazy }](../bilder/portal-zahlung-loeschen.png)

Die Rechnung bleibt erhalten und steht wieder auf **Nicht bezahlt**.

!!! warning "Nicht verwechseln"
    - **Zurückzahlen** ist dafür der falsche Weg. Es ist für Teams gedacht, die ihre [bezahlte Meldung ändern](#bezahlte-meldung-andern-lassen) möchten.
    - Bei unbezahlten Rechnungen gibt es auch in der Zeile der **Rechnung** ein **Löschen**. Das betrifft die Rechnung, nicht die Zahlung.

Geld fließt beim Löschen nicht. Eine Erstattung überweist der Verein selbst.

## Bezahlte Meldung ändern lassen

Ist eine Meldung bezahlt, kann das Team manches nicht mehr selbst ändern:

- Crewmitglieder hinzufügen, wenn das Meldegeld von der Anzahl der Crewmitglieder abhängt
- Regatta-Artikel nachbestellen, auch wenn sie kostenlos sind

Dafür gibt es **Zurückzahlen**:

1. Öffne in der Meldung den Reiter **Rechnungen**.
2. Klicke bei der bezahlten Rechnung auf **Zurückzahlen**.
3. Bestätige die Rückfrage mit **Ja**. Sie spricht von „stornieren“, die Meldung bleibt aber bestehen.
4. Sage dem Team Bescheid, dass es die Meldung jetzt ändern kann.

manage2sail schreibt dem Team den bisher bezahlten Betrag gut, und das Meldegeld gilt wieder als unbezahlt. Nach der Änderung zahlt das Team nur noch die Differenz.

Im Reiter **Rechnungen** stehen danach drei Einträge:

[![Reiter Rechnungen nach dem Zurückzahlen mit drei Einträgen über 60, minus 60 und 60 Euro](../bilder/portal-zurueckzahlen.png){ .bildschirm width=974 height=352 loading=lazy }](../bilder/portal-zurueckzahlen.png)

| Eintrag | Status | Bedeutung |
| --- | --- | --- |
| neue Rechnung | **Nicht bezahlt**, **Mit Kreditkarte** | Diese Rechnung gilt ab jetzt. Hier kommen die Änderungen des Teams hinzu. |
| Rechnung mit negativem Betrag | **Zurückzahlen** | Gegenbuchung zur ursprünglichen Rechnung |
| ursprüngliche Rechnung | **Zurückgezahlt**, **Bezahlt** | Die Zahlung des Teams bleibt hier verbucht. |

!!! info "„Mit Kreditkarte“ heißt hier: mit Guthaben"
    Das ist vermutlich ein Übersetzungsfehler. Laut ?-Info enthält die Rechnung ein Guthaben aus der stornierten Bestellung. Mit einer Kreditkarte hat das nichts zu tun.

!!! note "Es fließt kein Geld zurück"
    Trotz des Namens überweist manage2sail nichts. Lass die drei Einträge so stehen, sie gehören zusammen.

### Restbetrag verbuchen

Hat das Team die Differenz bezahlt, verbuchst du sie wie jede andere Zahlung:

1. Klicke im Reiter **Rechnungen** bei der neuen Rechnung auf **Bearbeiten**.
2. Vergleiche den Betrag bei **Zu bezahlen** mit dem Zahlungseingang. **TOTAL** ist die ganze Bestellung, **Kreditkarte** auch hier das Guthaben.
3. Prüfe den **Zahlungstyp** und klicke auf **Zahlung abschließen**.

[![Rechnung mit der Zeile Zu bezahlen 50 Euro, Total 110 Euro, Kreditkarte 60 Euro](../bilder/portal-restbetrag.png){ .bildschirm width=732 height=83 loading=lazy }](../bilder/portal-restbetrag.png)

Die neue Rechnung steht danach auf **Bezahlt**. Unter **Zeige Bezahlungen** ist nur die Differenz als Zahlung eingetragen.

### Doch zurücknehmen?

Möchte das Team nicht ändern, sondern die Meldung zurücknehmen, [lösche stattdessen die Zahlung](#zahlung-loschen).

## Meldung selbst erfassen

Für Meldungen vor Ort oder auf Papier:

1. Klicke auf **Neue Meldung**, wähle die Klasse und trage die Segelnummer ein.
2. Klicke auf **Speichern**. Erst dann erscheinen die Reiter für Crew und Rechnungen.
3. Klicke im Reiter **Mitglieder** auf **Steuermann**, trage Nachname und Vorname ein und klicke dort auf **Speichern**.
4. Klicke für jedes weitere Mitglied auf **Crew** und wiederhole das. Betreuer trägst du über **Trainer** ein.
5. Ergänze den Reiter **Notfallkontakte**.
6. Lege im Reiter **Rechnungen** eine Rechnung an. Das geschieht bei selbst erfassten Meldungen nicht automatisch.

So sieht der Reiter bei einem H-Boot aus, dessen drittes Crewmitglied noch nicht feststeht:

[![Reiter Mitglieder mit den Knöpfen Steuermann, Trainer und Crew, darunter eine Steuerfrau und ein Crewmitglied](../bilder/portal-crew.png){ .bildschirm width=866 height=357 loading=lazy }](../bilder/portal-crew.png)

!!! warning "Crew noch nicht bekannt? Feld leer lassen"
    Trage keine Platzhalter wie „N.N.“ oder „folgt“ ein. Lass die fehlenden Mitglieder weg und ergänze sie, sobald die Namen feststehen.

manage2sail speichert hier auch Meldungen ohne Steuermann oder mit weniger Personen, als die Klasse verlangt, und warnt nicht. Prüfe deshalb spätestens beim Check-in, ob die Crew vollständig ist.

Soll sich das Team danach selbst um die Meldung kümmern, übergib sie mit **Tools → Übertrage Team zu Segler** an das Konto des Seglers.

## Ablehnen, zurücknehmen, reaktivieren

Meldungen lassen sich nicht löschen.

- **Ablehnen:** Der Verein nimmt die Meldung nicht an.
- **Zurücknehmen:** Das Team zieht seine Meldung zurück.
- **Reaktiviere:** Die Meldung wird wieder aktiv.

!!! tip "Ein Team möchte eine bezahlte Meldung zurücknehmen"
    Segler können bezahlte Meldungen nicht selbst zurücknehmen. [Lösche dafür die Zahlung](#zahlung-loschen), damit die Meldung wieder als unbezahlt gilt. Danach kann das Team sie bis zum Meldeschluss [selbst zurücknehmen](../segler/meldung-verwalten.md#meldung-zurucknehmen). Kläre vorher, ob ihr das Meldegeld erstattet.

## Boote, die nicht erscheinen

Boote, die nicht zur Regatta kommen, musst du **nicht ablehnen**. Lass ihre Meldung einfach stehen und setze die Haken beim Check-in nicht.

Welche Meldungen an das ORM gehen, steuerst du in den Veranstaltungsdetails unter [**In Bezug auf das Team**](regatta-anlegen.md#prufung-der-meldungen) in der Spalte **Syncronisieren ins ORM**, je nach Version auch **Needed for ORM** genannt. Boote, denen dort ein verlangter Punkt fehlt, werden nicht übergeben.

!!! tip "Status - OK als Zeichen für „ist da“"
    Verlange für das ORM auch **Status - OK** und setze diesen Haken erst, wenn das Team wirklich eingecheckt hat. Reicht allein der **Bezahl-Status**, kommen auch Boote ins ORM, die bezahlt haben, aber nicht erschienen sind.

## E-Mails verschicken

| Schaltfläche | Empfänger |
| --- | --- |
| **Generelle eMail versenden** | Meldungen, die der aktuelle Filter in der Liste zeigt |
| **E-Mail an die selbst registrierten Teams senden** | Personen, die mit eigenem Konto gemeldet haben. Nur sie können ihre Meldung auch selbst bearbeiten. |
| **Eine E-Mail an die vom Club registrierten Teams verschicken** | Steuerleute der vom Verein erfassten Teams, nicht die Crew |

Du kannst auswählen, ob Registrator, Steuerleute, Crew oder Trainer die Nachricht bekommen. **Registrator** ist die Person, die gemeldet hat. manage2sail speichert verschickte E-Mails nicht. Schicke dir bei Bedarf selbst eine Kopie. Prüfe vor dem Absenden mit **Zeige Empfänger**, wer angeschrieben wird.

Nutzt ihr die [SailorApp](../segler/sailorapp.md), verschickst du hier auch deren Zugangsdaten. Dafür gibt es fertige Textbausteine. **Use Jury Terminal Template Email** fügt eine Mustermail ein und **löscht dabei den Text, den du schon geschrieben hast**.

## Listen und Berichte

Über den Meldungen findest du unter anderem **Meldeliste**, **Checkin-Liste**, **Crew-Liste**, **Bericht Regattaartikel** und **Bericht Kontakdaten**. Für die Meldeliste musst du vorher eine Klasse im Filter wählen. Bei vielen Meldungen kann ein Bericht bis zu einer Minute brauchen.

!!! warning "Personenbezogene Daten"
    Crew- und Kontaktlisten gehören nicht ans Schwarze Brett. Vernichte Ausdrucke nach der Regatta.

## Nach dem Check-in

Änderungen im PORTAL kommen erst nach einer [Synchronisierung](orm.md) bei der Auswertung an.
