# FontaDesk – Regeln der Trefferliste (Version 1, ENTWURF)

> Entwurf vom 11.12.2026. Gilt erst ab dem ersten Live-Tag; das Datum wird hier eingetragen, bevor es losgeht.
> Danach werden Regeln nur zum 1. eines Monats geändert und vorher angekündigt.

## 1. Wann es Einschätzungen gibt
- Zwei pro Handelstag: **08:00** und **14:30** Berliner Zeit.
- Nur diese zwei zählen. Zusätzliche Kommentare im Stream werden nicht gewertet.
- Fällt eine Einschätzung aus (Technik), wird sie als „ausgefallen“ eingetragen und **nicht nachgeholt**.

## 2. Was eine Einschätzung enthält
Richtung (bullisch / neutral / bärisch) für **4 h** und **24 h**, Sicherheit (niedrig / mittel / hoch),
Kurs zum Zeitpunkt (Bid), ATR(14) auf H4 und D1 **zum Zeitpunkt**, kurze Begründung, verwendetes KI-Modell, Regel-Version.

## 3. Wie gewertet wird
- Verglichen wird nur der **Kurs am Ende** des Zeitraums (Bid, Schluss der M1-Kerze) mit dem Kurs beim Start.
- Zeiträume zählen in **Handelszeit**: 24 h ab Freitag 14:30 endet Montag 14:30. Liegt das Ende in einer Handelspause, gilt der erste Kurs danach.
- **Schwelle:** 0,25 × ATR(14) – H4 für 4 h, D1 für 24 h – mit dem gespeicherten ATR-Wert.
- **Bullisch/bärisch:** Treffer, wenn der Kurs mindestens die Schwelle in die richtige Richtung gelaufen ist; Fehler, wenn mindestens die Schwelle in die falsche Richtung; dazwischen „kein Urteil“ (wird angezeigt, zählt aber nicht).
- **Neutral:** Treffer, wenn die Bewegung kleiner als die Schwelle bleibt. Neutral wird **getrennt** ausgewiesen und nicht mit Münzwurf verglichen, sondern damit, wie oft Gold zu dieser Uhrzeit ohnehin ruhig blieb.
- 4 h und 24 h werden **getrennt** ausgewertet.

## 4. Kennzahlen
- Trefferquote (nur bullisch/bärisch, ohne „kein Urteil“) mit 95-%-Vertrauensbereich und Anzahl.
- Punkte in ATR-Einheiten: + Bewegung in Richtung der Einschätzung, − dagegen.
- Trefferquote je Sicherheitsstufe.
- Pflicht-Vergleiche: Münzwurf (50 %), „Richtung des Vortags fortsetzen“, „immer long“.

## 5. Aussagekraft
Vor **100** gewerteten Einschätzungen gibt es keine Aussage „das Desk ist gut“.
Als „besser als Zufall“ gilt erst (einseitig, 95 %): 100 Wertungen ab 59 %, 200 ab 56,5 %, 500 ab 54 %.

## 6. Julia-EA-Trades
- Gezählt wird jeder **abgeschlossene** Trade ab dem ersten Live-Tag (nicht rückwirkend).
- Teilverkäufe zählen zusammen als **ein** Trade (über die ursprüngliche Ticketnummer).
- Treffer = Trade schließt insgesamt **mit Gewinn nach Kosten** (Spread, Swap, Kommission).
- Immer zusätzlich das Ergebnis in **Cent**.
- Im Stream werden Julia-Trades **5 Minuten verzögert** gezeigt. Das ist kein Signal.

## 7. Fälschungssicherheit
- Jede Einschätzung wird **vor** Beginn ihres Zeitraums hier eingetragen.
- Jeder Eintrag enthält den Prüfwert (SHA-256) des vorherigen – ändert man einen alten Eintrag, bricht die Kette.
- Zusätzlich täglich ein OpenTimestamps-Zeitstempel der Tagesdatei.
- Nichts wird gelöscht. Fehler werden in `korrekturen.jsonl` ergänzt.

## 8. Monatsauswertung
Anzahl (abgegeben / gewertet / kein Urteil / neutral / ausgefallen), Quoten 4 h und 24 h, Punkte, Vergleiche,
Quote je Sicherheitsstufe, beste und schlechteste Einschätzung, Julia-Ergebnis, was wir ändern.

**Keine Anlageberatung. Kein Signal. Keine Empfehlung.**
