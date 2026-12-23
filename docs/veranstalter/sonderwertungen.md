# Besondere Wertungen

!!! note "Stand dieser Seite"
    Menüs und Bezeichnungen wurden im Dezember 2026 im Testsystem abgeglichen. Die Abläufe stammen aus einer älteren Anleitung und sind noch nicht vollständig nachgeprüft. Probiere sie vor der Regatta im [Testsystem](../aufbau.md#testsystem-zum-uben) aus.

Richte besondere Wertungen vor der Regatta ein und teste sie im [Shadow-Test ORM](orm.md#production-oder-shadow-test).

## Altersgruppen und andere Kategorien

Mit Kategorien wertest du einen Teil des Felds zusätzlich, zum Beispiel U17, Frauen oder Corinthian.

1. Lege die Kategorie im Setup der Klasse unter **Allgemein** an.
2. Ordne die Boote unter **Mehr → Vermessung / Kontrolle** der Kategorie zu.
3. Füge im Reiter **Wertung** mit **+** eine weitere Wertung hinzu und benenne sie wie die Kategorie.
4. Wähle benutzerdefinierte Einstellungen und die Kategorie.
5. Lege fest, wie die Plätze gezählt werden:

| Verfahren | Wirkung |
| --- | --- |
| **Auszugswertung** (Pick-Wertung) | Boote behalten ihre Plätze aus dem Gesamtfeld. Die Reihenfolge ist dieselbe wie im Gesamtergebnis. |
| **Neue Platzberechnung** | Die Boote der Kategorie bekommen in jeder Wettfahrt eigene Plätze ab 1. Die Reihenfolge kann vom Gesamtergebnis abweichen. |

??? example "Warum sich die Reihenfolge ändern kann"
    Punkte in drei Wettfahrten, in Klammern die Plätze innerhalb der Kategorie:

    | Boot | Wf 1 | Wf 2 | Wf 3 | Gesamtfeld | Kategorie |
    | --- | --- | --- | --- | --- | --- |
    | A | 5 (1) | 9 (2) | 8 (2) | **22** | 5 |
    | B | 12 (2) | 7 (1) | 6 (1) | 25 | **4** |

    Im Gesamtfeld liegt A vorn, mit neuer Platzberechnung B.

Welches Verfahren gilt, muss in der Ausschreibung oder den Segelanweisungen stehen.

## Yardstick

Im PORTAL:

1. Wähle bei der [Klasse](klassen.md) als Wertungsoption **Yardstick**.
2. Prüfe beim Check-in die gemeldeten Zahlen im Reiter **Bootsparameter**. manage2sail hat keine Yardsticktabelle hinterlegt.

Im ORM:

1. Setze im Setup der Klasse den Haken bei **Benutzerdef.-/Handicap-Klasse**.
2. Lege bei Bedarf Startgruppen mit eigener Startzeit an und teile die Boote unter **Mehr → Vermessung / Kontrolle** ein.
3. Stelle im Reiter **Wertung** das Verrechnungssystem ein.
4. Trage bei jeder Wettfahrt die **Startzeit** ein. Ohne sie lässt sich keine berechnete Zeit ermitteln.
5. Gib die Zielzeiten ohne Doppelpunkte ein, zum Beispiel `140530` für 14:05:30 Uhr.

Unter **Gesamtergebnis** kannst du dir die Zeiten zur Kontrolle anzeigen lassen.

## Startgruppen oder Gruppensegeln?

| | Startgruppen | Gruppensegeln |
| --- | --- | --- |
| **Wofür** | mehrere Starts bei Wertung nach berechneter Zeit | große Felder von Einheitsklassen |
| **Plätze** | jeder Platz einmal im gemeinsamen Ergebnis | jede Gruppe hat ihren eigenen ersten Platz |

Für Gruppensegeln wählst du im Setup ein Format wie Qualifikations- und Finalserie und legst die Gruppen an, üblicherweise mit Farben wie Gelb und Blau. Die Boote teilst du bei den Wettfahrten ein, zum Beispiel per Zufall oder nach dem bisherigen Ergebnis. Im PORTAL ist nichts einzustellen.

Hänge die Einteilung rechtzeitig aus, damit alle ihren Start kennen.

## Pokalwertung über mehrere Regatten

Eine Pokalwertung fasst mehrere Regatten zusammen, auch von verschiedenen Vereinen, etwa für eine Jahreswertung. Im ORM findest du sie in der Übersicht der Regatten unter **Cups Management**. Der DSV muss sie für euren Verein erst freischalten.

Du legst Zeitraum und Punktsystem fest, wählst die Regatten aus und veröffentlichst das Ergebnis. Die Ergebnisse der einzelnen Regatten ändern sich dadurch nicht.
