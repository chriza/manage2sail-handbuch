# Aufbau von manage2sail

manage2sail besteht aus mehreren Bereichen mit eigenen Adressen. Wer weiß, welcher Bereich wofür da ist, findet sich deutlich schneller zurecht.

| Bereich | Wofür | Wer | Anmeldung |
| --- | --- | --- | --- |
| [INFO](https://www.manage2sail.com/de-DE) | Veranstaltungen suchen, Meldelisten, Bekanntmachungen und Ergebnisse lesen | alle | nein |
| [PORTAL](https://portal.manage2sail.com/de-DE/login/signin) | Regatten anlegen, melden, Meldungen verwalten, Check-in | Segler und Veranstalter | ja |
| [ORM](https://orm.manage2sail.com/) | Wettfahrten, Wertung, Ergebnisse und Bekanntmachungen verwalten | Wettfahrtleitung, Auswertung, Jury | ja |
| [SailorApp](https://juryterminal.manage2sail.com/) | Anträge während der Regatta stellen | Teilnehmer, wenn der Veranstalter sie freigibt | ja, eigene Zugangsdaten |

## Wie die Bereiche zusammenhängen

1. Der Verein legt die Regatta im **PORTAL** an. Sie sollte dort genau das abbilden, was in der Ausschreibung steht.
2. Segler melden im **PORTAL**. Der Verein prüft die Meldungen beim Check-in.
3. Die Auswertung überträgt die Meldungen ins **ORM**. Dort wird abgebildet, was in den Segelanweisungen steht: Anzahl der Wettfahrten, Streicher, Wertung.
4. Veröffentlichte Ergebnisse und Bekanntmachungen erscheinen in **INFO**.

!!! tip "Merksatz"
    PORTAL = Ausschreibung, ORM = Segelanweisungen, INFO = was die Öffentlichkeit sieht.

Änderungen im PORTAL erscheinen nicht von selbst im ORM. Sie müssen [synchronisiert](veranstalter/orm.md) werden.
