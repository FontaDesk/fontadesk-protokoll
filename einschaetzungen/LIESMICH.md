Hier entstehen ab dem ersten Live-Tag die Monatsdateien `JJJJ-MM.jsonl` (eine Zeile pro Eintrag, nur anhängen).
Sie werden automatisch hochgeladen: jede Einschätzung 5 Minuten vor ihrem Fenster, der Startkurs zum Fensterbeginn.

| `art` | Bedeutung |
|---|---|
| `session` / `tag` | die Einschätzung (Status `abgegeben`, `ausgefallen` oder `markt_geschlossen`), mit Modellname |
| `startkurs` | Bid-Kurs zum Fensterbeginn (RoboForex-MT4, Schluss der M1-Kerze), `bezug` = Einschätzung |
| `zu_spaet` | Einschätzung stand nicht vor Fensterbeginn hier → wird nicht gewertet |

Jede Zeile hat `vorher_hash` und `hash` (SHA-256). Ändert jemand eine alte Zeile, passt die Kette nicht mehr.
