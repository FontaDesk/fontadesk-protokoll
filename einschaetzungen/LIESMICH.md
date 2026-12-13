Hier entstehen ab dem ersten Live-Tag die Monatsdateien `JJJJ-MM.jsonl` (eine Zeile pro Eintrag, nur anhängen).
Sie werden automatisch hochgeladen: jede Einschätzung 5 Minuten vor ihrem Fenster, der Startkurs zum Fensterbeginn.

| `art` | Bedeutung |
|---|---|
| `session` / `tag` | die Einschätzung (Status `abgegeben`, `ausgefallen` oder `markt_geschlossen`), mit Modellname. Feld `ki`: `xai` (offiziell) oder `claude` (Zweitmeinung, Kennung endet auf `_claude`) |
| `startkurs` | Bid-Kurs zum Fensterbeginn (MT4-Brokerkurs, Schluss der M1-Kerze), `bezug` = Einschätzung |
| `x_stimmung` | Stimmung zu Gold auf X, 1× pro Handelstag (14:20), mit Abrufzeit und Anzahl gelesener Beiträge |
| `zu_spaet` | Einschätzung stand nicht vor Fensterbeginn hier → wird nicht gewertet |

Jede Zeile hat `vorher_hash` und `hash` (SHA-256). Ändert jemand eine alte Zeile, passt die Kette nicht mehr.
