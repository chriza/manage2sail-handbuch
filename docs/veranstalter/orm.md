# Übergabe an das ORM

Das [ORM](https://orm.manage2sail.com/) ist der Bereich für Wettfahrten, Wertung und Ergebnisse. Die Meldungen kommen aus dem PORTAL und müssen übertragen werden.

## Production oder Shadow-Test?

Im echten System gibt es zwei ORM:

| System | Zweck |
| --- | --- |
| **Production ORM** | die echte Regatta |
| **Shadow-Test ORM** | Ausprobieren und Üben |

!!! danger "Echte Ergebnisse nur im Production ORM"
    Ergebnisse und Einstellungen aus dem Shadow-Test lassen sich nicht übernehmen.

Der Shadow-Test arbeitet mit den echten Meldungen aus dem PORTAL. So kannst du eine ungewohnte Wertung vor der Regatta ausprobieren. Willst du dagegen den ganzen Ablauf mit erfundenen Daten üben, nimm das [Testsystem](../aufbau.md#testsystem-zum-uben).

## Die Regatta fehlt im ORM

Eine neue Veranstaltung erscheint nicht sofort im ORM, denn PORTAL und ORM laufen auf [eigenen Servern](../aufbau.md#warum-anderungen-nicht-sofort-uberall-ankommen).

1. Prüfe im PORTAL, ob **Sichtbar im INFO** angehakt und gespeichert ist.
2. Warte bis zu 30 Minuten und lade die Liste im ORM neu.

Übertrage die Daten deshalb nicht erst am Morgen der Regatta zum ersten Mal.

## Meldungen übertragen

1. Prüfe im PORTAL, ob die Boote alle Punkte erfüllen, die unter [**Syncronisieren ins ORM**](regatta-anlegen.md#prufung-der-meldungen) gewählt sind.
2. Öffne die Regatta im ORM.
3. Wähle **Sync vom Portal**. Dafür brauchst du das Recht [**ORM Admin**](benutzer.md#benutzer-anlegen).
4. Starte die Übertragung:
    - **Synchronisiere Veranstaltungsdaten** (weißer Knopf) überträgt neue und geänderte Daten.
    - **Resynchronisiere die Veranstaltungsdaten** (roter Knopf) überträgt alle Daten noch einmal. Das dauert bei vielen Meldungen länger.
5. Prüfe in der Tabelle darunter, wie viele Einträge neu, aktualisiert oder gelöscht sind, und vergleiche die Zahl der Boote mit dem PORTAL.

Deine Einstellungen im ORM bleiben dabei erhalten.

Wiederhole das nach jeder Änderung im PORTAL. Teilnehmerdaten korrigierst du immer im PORTAL, danach synchronisierst du.

## Ein Boot fehlt im ORM

- Fehlt beim Check-in ein Punkt, der für das ORM verlangt ist? Bei [Booten, die nicht erscheinen](check-in.md#boote-die-nicht-erscheinen), ist das so gewollt.
- Wurde die Meldung abgelehnt?
- Wurde nach der letzten Änderung synchronisiert?

## Weiter

Als Nächstes richtest du [Wettfahrten und Ergebnisse](wertung.md) ein.
