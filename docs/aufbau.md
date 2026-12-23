# Aufbau von manage2sail

manage2sail besteht aus mehreren Bereichen mit eigenen Adressen. Wer weiß, welcher Bereich wofür da ist, findet sich deutlich schneller zurecht.

| Bereich | Wofür | Wer | Anmeldung |
| --- | --- | --- | --- |
| [INFO](https://www.manage2sail.com/de-DE) | Veranstaltungen suchen, Meldelisten, Bekanntmachungen und Ergebnisse lesen | alle | nein |
| [PORTAL](https://portal.manage2sail.com/de-DE/login/signin) | Regatten anlegen, melden, Meldungen verwalten, Check-in | Segler und Veranstalter | ja |
| [ORM](https://orm.manage2sail.com/) | Wettfahrten, Wertung, Ergebnisse und Bekanntmachungen verwalten | Wettfahrtleitung, Auswertung, Jury | ja |
| CAM | Mitglieder, Ranglisten und Liga-Events führen | Klassenvereinigungen | nicht geprüft |
| [SailorApp](https://juryterminal.manage2sail.com/) | Anträge während der Regatta stellen | Teilnehmer, wenn der Veranstalter sie freigibt | ja, eigene Zugangsdaten |

## Wie die Bereiche zusammenhängen

1. Der Verein legt die Regatta im **PORTAL** an. Sie sollte dort genau das abbilden, was in der Ausschreibung steht.
2. Segler melden im **PORTAL**. Der Verein prüft die Meldungen beim Check-in.
3. Die Auswertung überträgt die Meldungen ins **ORM**. Dort wird abgebildet, was in den Segelanweisungen steht: Anzahl der Wettfahrten, Streicher, Wertung.
4. Veröffentlichte Ergebnisse und Bekanntmachungen erscheinen in **INFO**.

!!! tip "Merksatz"
    PORTAL = Ausschreibung, ORM = Segelanweisungen, INFO = was die Öffentlichkeit sieht.

## Warum Änderungen nicht sofort überall ankommen

INFO, PORTAL, ORM und CAM laufen auf eigenen Servern, zwischen denen die Daten abgeglichen werden. Deshalb erscheint nicht alles sofort überall:

- **Neue Veranstaltungen:** Es kann bis zu 30 Minuten dauern, bis eine sichtbar geschaltete Veranstaltung in der Übersicht im INFO und im ORM erscheint.
- **Benutzerrechte:** Änderungen kommen ebenfalls mit bis zu 30 Minuten Verzögerung im ORM an und gelten erst nach einer neuen Anmeldung.
- **Meldungen:** Sie kommen erst in die Auswertung, wenn du sie im ORM [synchronisierst](veranstalter/orm.md).

Fehlt eine neue Veranstaltung, warte den Abgleich ab. Lege sie nicht noch einmal an, denn löschen lässt sie sich nicht.
