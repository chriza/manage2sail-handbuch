# manage2sail-Handbuch

Inoffizielles, deutschsprachiges Handbuch zur Bedienung von [manage2sail](https://www.manage2sail.com/de-DE) für Segler und Veranstalter.

**Lesen:** <https://chriza.github.io/manage2sail-handbuch/>

## Mitmachen

Fehler gefunden? Bitte ein [Issue](https://github.com/chriza/manage2sail-handbuch/issues) anlegen oder auf der jeweiligen Seite über das Stift-Symbol eine Änderung vorschlagen. Bitte keine Screenshots mit Namen oder Kontaktdaten echter Teilnehmer.

## Lokal ansehen

```
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
.venv\Scripts\mkdocs serve
```

Die Seiten liegen als Markdown in `docs/`, die Navigation steht in `mkdocs.yml`. Jeder Push auf `main` baut und veröffentlicht das Handbuch über GitHub Actions.
