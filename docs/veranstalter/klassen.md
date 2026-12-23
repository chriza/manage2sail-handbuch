# Klassen

Jede ausgeschriebene Klasse legst du einzeln an.

1. Öffne **Veranstaltung → Klassen**.
2. Klicke auf **Neue Klasse**.
3. Trage die Basisdaten ein. Der **Status** ist ein Pflichtfeld; beginne mit **Neu**.
4. Lege fest, was Segler beim Melden angeben müssen.
5. Klicke auf **Speichern**.
6. Setze den **Status** auf **Anmeldungen möglich**, sobald gemeldet werden darf.

## Status

Der Status bestimmt, ob Segler melden können. Mit **Status ändern** in der Klassenübersicht erreichst du ihn auch direkt.

| Status | Bedeutung |
| --- | --- |
| **Neu** | Klasse ist noch in Arbeit, melden ist nicht möglich |
| **Anmeldungen möglich** | Segler können melden |
| **Registrierung geschlossen, Veranstaltung läuft** | keine Meldungen mehr |
| **Beendet** | Veranstaltung ist vorbei |
| **Abgebrochen** | Klasse findet nicht statt |

Hake die Klassen an, wähle den neuen Status und klicke auf **Ändere Status von**:

[![Seite Status ändern: Klasse angehakt, Status Anmeldungen möglich gewählt, daneben der Knopf Ändere Status von](../bilder/portal-klassenstatus.png){ .bildschirm width=880 height=270 loading=lazy }](../bilder/portal-klassenstatus.png)

!!! tip "Segler können nicht melden?"
    Prüfe den Status der Klasse und den Meldezeitraum. Beides muss passen.

## Basisdaten

Auch hier erklärt das **?** neben den Feldern die Bedeutung.

- **Wertungsoptionen:** **Einheitsklasse** oder ein Vergütungssystem wie Yardstick, ORC oder IRC. Bei einer Einheitsklasse wählst du danach unter **Klasse** die Bootsklasse aus der Liste.
- **Zusätzliche Handicap-Wertung:** ein zweiter Rennwert, wenn ihr nach zwei Systemen werten wollt
- **Name:** ersetzt den Klassennamen in allen Listen. So kannst du dieselbe Klasse mehrfach anlegen, zum Beispiel „Optimist A“ und „Optimist B“.
- **Geschlecht:** offen, Männer, weiblich oder gemischt
- **Abweichende Daten:** nur nötig, wenn für die Klasse andere Tage oder Meldetage gelten als für die Veranstaltung
- **Ist Seminar:** für „Klassen“ ohne Wertung, zum Beispiel ein Seminar oder Training

## Einstellungen für die Meldungen

- **Minimale / Maximale Anzahl von Seglern** pro Boot, Steuermann oder Steuerfrau mitgezählt. Bei manchen Einheitsklassen ist das vorausgefüllt. Beim H-Boot blieben die Felder im Test leer; trage die Zahl dann selbst ein.
- **Weiche Obergrenze:** erwartete Zahl der Meldungen. Weitere Meldungen bleiben möglich und erscheinen in der Liste unterhalb einer Linie.
- **Notfallkontakttyp:** ein Kontakt für das Team, für jedes Crewmitglied oder beides
- **Verpflichtende Zahlung:** Das Boot ist erst gemeldet, wenn bezahlt wurde. [Nur bei Online-Zahlung verwenden](#verpflichtende-zahlung-nur-online).
- **Is Invitational:** Einladungsregatta. Segler können nicht selbst melden. Ihr legt die Meldung an und übertragt sie über die E-Mail-Adresse an das Konto des Seglers.
- **Ext. Registration URL:** Adresse, wenn für die Klasse auf einer anderen Website gemeldet wird. Die Meldeknöpfe führen dann dorthin, und zwar **unabhängig vom Status der Klasse**. Sie verschwinden erst nach Ende des Meldezeitraums.
- **Deaktiviere die Sailor App:** schaltet die SailorApp nur für diese Klasse ab.
- **Team- / Club-Name anstatt Segel Nr. wählen:** für Mannschaftsregatten wie die Liga, bei denen ein Boot einen Verein oder ein Land vertritt. **Eigene Team-Flagge zulassen** erlaubt dazu eine eigene Flagge.

### Verpflichtende Zahlung nur online

Setze den Haken bei **Verpflichtende Zahlung** nur, wenn die Segler ausschließlich mit Online-Bezahlmethoden wie PayPal zahlen können.

!!! warning "Nicht zusammen mit Überweisung oder Barzahlung"
    Bei diesen Zahlungsarten geht das Geld nicht direkt beim Melden ein. Die Meldungen landen dann immer im Status **Nicht komplett**.

Welche Zahlungsarten Segler wählen können, legst du in der Veranstaltung unter [Zahlungen](regatta-anlegen.md#zahlungen) fest. Eine Zahlungsart mit dem Haken **Nur Club/Verein** steht nur euch beim Check-in zur Verfügung.

## Pflichtfelder festlegen

In der **Benutzerkonfiguration** bestimmst du für jedes Feld, ob es abgefragt wird:

| Einstellung | Wirkung |
| --- | --- |
| **Sichtbar** | wird angezeigt, darf leer bleiben |
| **Steuermann/-frau erforderlich** | Pflicht für Steuerleute |
| **Steuermann/-frau und Crew erforderlich** | Pflicht für Steuerleute und Crew, nicht für Trainer |
| **Erforderlich** | Pflicht für alle, auch Trainer |
| **Nicht sichtbar** | wird nicht abgefragt |

!!! warning "Nur abfragen, was ihr braucht"
    Zur Auswahl stehen auch sensible Angaben wie Allergien, Medikamente oder Passnummer. Setze alles, was ihr nicht begründen könnt, auf **Nicht sichtbar**. Das verlangt auch der Datenschutz (DSGVO).

Voreingestellt sind Angaben wie Geburtstag, Geschlecht und Verein auf **Sichtbar**, medizinische Angaben und Passnummer auf **Nicht sichtbar**. Gehe die Liste trotzdem einmal durch.

Mit der **Notiz des Anmelders** fragst du etwas Zusätzliches ab. Den Hinweistext dazu gibst du selbst vor, etwa die Frage nach der Shirtgröße oder den Link zur Terminbuchung für die Vermessung. Unter **Platzierung der Notiz** musst du wählen, an welcher Stelle des Meldeformulars sie erscheint. Geht es um das Boot, passt der Schritt **Boote**.

Den **Confirmation E-Mail Free Text** hängt manage2sail an die Bestätigungsmail der Meldung an.

!!! note "National ID lässt sich nicht einstellen?"
    Wähle zuerst in den Veranstaltungsdetails unter [In Bezug auf das Team](regatta-anlegen.md#nationen-mit-eigenen-segler-ids) mindestens eine Nation aus.

## Anzeige im INFO

- **Nicht im INFO anzeigen** blendet die Klasse öffentlich aus.
- **Order by 'paid status', then Date on INFO** zeigt die Meldungen nach Bezahlstatus sortiert und danach nach Meldedatum.
- Boote mit offener Zahlung kannst du zeigen, markieren oder ausblenden.
- Den Geburtstag der Teilnehmer solltest du nicht anzeigen lassen.

## Yardstick und mehrere Gruppen

Bei Yardstick-Regatten genügt oft eine gemeinsame Klasse. Die Startgruppen teilt später die Wettfahrtleitung ein, Einzelwertungen für bestimmte Bootstypen lassen sich im ORM ergänzen.

Prüfe vor der Regatta die gemeldeten Yardstickzahlen, denn die Segler tragen sie selbst ein.
