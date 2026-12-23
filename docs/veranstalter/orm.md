# Übergabe an das ORM

Das [ORM](https://orm.manage2sail.com/) ist der Bereich für Wettfahrten, Wertung und Ergebnisse. Die Meldungen kommen aus dem PORTAL und müssen übertragen werden.

## Production oder Shadow-Test?

| System | Zweck |
| --- | --- |
| **Production ORM** | die echte Regatta |
| **Shadow-Test ORM** | Ausprobieren und Üben |

!!! danger "Echte Ergebnisse nur im Production ORM"
    Ergebnisse aus dem Shadow-Test lassen sich nicht übernehmen.

## Die Regatta fehlt im ORM

Eine neue Veranstaltung erscheint nicht sofort im ORM, denn PORTAL und ORM laufen auf [eigenen Servern](../aufbau.md#warum-anderungen-nicht-sofort-uberall-ankommen).

1. Prüfe im PORTAL, ob **Sichtbar im INFO** angehakt und gespeichert ist.
2. Warte bis zu 30 Minuten und lade die Liste im ORM neu.

Übertrage die Daten deshalb nicht erst am Morgen der Regatta zum ersten Mal.

## Meldungen übertragen

1. Prüfe im PORTAL, ob die Boote alle Punkte erfüllen, die unter [**Syncronisieren ins ORM**](regatta-anlegen.md#prufung-der-meldungen) gewählt sind.
2. Öffne die Regatta im ORM.
3. Wähle **Sync from Portal**.
4. Starte die Übertragung:
    - **Synchronize** überträgt neue und geänderte Daten.
    - **Resynchronize** überträgt alle Daten noch einmal.
5. Vergleiche die Zahl der Boote mit dem PORTAL.

Wiederhole das nach jeder Änderung im PORTAL. Teilnehmerdaten korrigierst du immer im PORTAL, danach synchronisierst du.

## Ein Boot fehlt im ORM

- Fehlt beim Check-in ein Punkt, der für das ORM verlangt ist?
- Wurde die Meldung abgelehnt?
- Wurde nach der letzten Änderung synchronisiert?
