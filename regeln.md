# FontaDesk – Regeln der Trefferliste (Version 1, ENTWURF)

> Entwurf vom 11.12.2026 (geändert 11.12. abends: 6 Session-Einschätzungen + Tagesausblick, Marktpausen, Zeitumstellung; 12.12.: Abgabe 5 Minuten vorher, Kursquelle, X-Stimmung; 13.12.: Zweitmeinung Claude, Fontanelli EA, US-Realzins als Eingang). Von Fonta so bestätigt. Gilt erst ab dem ersten Live-Tag; das Datum wird hier eingetragen, bevor es losgeht.
> Danach werden Regeln nur zum 1. eines Monats geändert und vorher angekündigt.

## 1. Wann es Einschätzungen gibt
Pro Handelstag gibt es **6 Session-Einschätzungen** und **1 Tagesausblick** (Berliner Zeit).
Jede Session-Einschätzung gilt bis zur nächsten, damit sich nichts überlappt.

| Zeitpunkt | Name | gilt bis | Fensterlänge |
|---|---|---|---|
| 05:00 | Asien | 08:00 | 3 h |
| 08:00 | Asien-Bestätigung | 11:00 | 3 h |
| 11:00 | London | 13:00 | 2 h |
| 13:00 | London-Bestätigung | 14:30 | 1,5 h |
| 14:30 | New York | 18:00 | 3,5 h |
| 18:00 | New-York-Bestätigung | 22:00 | 4 h |
| 08:00 | **Tagesausblick** (eigene Zeile) | 08:00 nächster Handelstag | 24 h |

- **Abgabe 5 Minuten vor dem Fenster:** Jede Einschätzung wird 5 Minuten vor Fensterbeginn erstellt (z. B. 04:55 für 05:00) und sofort hier ins öffentliche Protokoll hochgeladen. Sie **muss vor Fensterbeginn** hier stehen. Steht sie nicht rechtzeitig hier, wird sie als „zu spät“ markiert und **nicht gewertet**.
- Bestätigungen werden ganz normal gewertet und dürfen die Richtung drehen.
- Nur diese Zeitpunkte zählen. Zusätzliche Kommentare im Stream werden nicht gewertet.
- Fällt eine Einschätzung aus (Technik), wird sie als „ausgefallen“ eingetragen und **nicht nachgeholt**.
- Fällt ein Fenster in eine **Marktpause** (Wochenende, Feiertage, Weihnachten/Neujahr), wird es als **„Markt geschlossen“** eingetragen und nicht gewertet.
- **Zeitumstellung:** Die Zeiten bleiben immer fest in Berliner Zeit. In den Wochen, in denen die USA und Europa zu unterschiedlichen Terminen auf Sommer- bzw. Winterzeit umstellen, verschieben sich die echten Handelssessions (vor allem New York) um eine Stunde gegenüber diesen Zeiten.

## 2. Wer einschätzt
- **Offizielle Einschätzung: xAI** (Modell Grok über die xAI-Schnittstelle).
- **Zweitmeinung: Claude** (Anthropic) – ab dem ersten Live-Tag öffentlich, damit niemand später nur die bessere KI zeigen kann.
- Beide bekommen **dieselbe Anweisung, dieselben Eingaben und denselben Zeitpunkt** und arbeiten **unabhängig** voneinander (keine sieht die Antwort der anderen). Der Prüfwert `eingabe_sha256` in beiden Einträgen zeigt, dass die Eingaben gleich waren.
- Sind sich beide nicht einig (andere Richtung), werden **beide** gezeigt, mit dem Hinweis **„uneinig“**. Offiziell gilt xAI.
- Einschätzungen erzeugt mit xAI und Claude, **keine Partnerschaft**.

## 2a. Was eine Einschätzung enthält
Richtung (bullisch / neutral / bärisch), Sicherheit (niedrig / mittel / hoch), Kurs bei der Abgabe (Bid, nur zur Information),
ATR(14) auf H1 und D1 **zum Zeitpunkt**, Fensterlänge, berechnete Schwelle, kurze Begründung, welche KI (xAI oder Claude), verwendetes KI-Modell, Regel-Version.

**Eingänge (für beide KIs gleich, nur Hinweise, keine Signale):** Technik (Trend MA 20/50, RSI, ATR, Drehpunkt), **Dollar & Zinsen** (Dollar-Index berechnet aus 5 Währungspaaren, ohne SEK; **US-Rendite 10 Jahre real** von FRED, Federal Reserve Bank of St. Louis, täglich), Wirtschaftskalender, News (Ton und Menge, GDELT Project), Stimmung (X, Privattrader Myfxbook) und Großanleger (CFTC COT, wöchentlich).

**Stimmung auf X:** wird **1× pro Handelstag um 14:20** (Berliner Zeit, vor der US-Session, weil X dort am aktivsten ist) abgerufen (Grok, X-Suche, letzte 24 Stunden) und mit Abrufzeit hier eingetragen. Alle folgenden Einschätzungen bis zum nächsten Abruf bekommen diesen Wert als einen Hinweis unter vielen. Ist der Wert älter als 26 Stunden (z. B. Montagmorgen), wird er nicht genutzt.

## 3. Wie gewertet wird
- **Kursquelle:** Bid-Kurs aus dem **MT4 des Brokers** (MT4-Brokerkurs), jeweils der **Schluss der M1-Kerze**.
- **Startkurs** = Schluss der M1-Kerze, die genau zum Fensterbeginn endet (für 05:00 die Kerze 04:59–05:00). Gewertet wird ab diesem Kurs, nicht ab dem Kurs bei der Abgabe. Der Startkurs wird zum Fensterbeginn hier eingetragen.
- **Endkurs** = Schluss der M1-Kerze, die genau zum Fensterende endet. Verglichen wird nur Endkurs mit Startkurs.
- Die Serverzeit des MT4 weicht von der Berliner Zeit ab; die Kerzenzeiten werden vorher in Berliner Zeit umgerechnet.
- Fehlt die M1-Kerze zum Fensterbeginn (z. B. Kursaussetzer), wird das Fenster nicht gewertet.
- Der Tagesausblick zählt in **Handelszeit**: ab Freitag 08:00 endet er Montag 08:00. Liegt ein Ende in einer Handelspause, gilt der erste Kurs danach.
- **Schwelle Session-Einschätzungen:** ¼ × ATR(14, H1) × √(Fensterlänge in Stunden).
  Die Schwelle wächst mit der Wurzel der Zeit, weil Kursschwankungen ungefähr so mit der Zeit wachsen.
  Beispiel bei ATR(14, H1) = 10 $: 1,5 h → 3,06 $ · 2 h → 3,54 $ · 3 h → 4,33 $ · 3,5 h → 4,68 $ · 4 h → 5,00 $.
- **Schwelle Tagesausblick:** ¼ × ATR(14, D1). Beispiel bei ATR(14, D1) = 52 $ → 13 $.
- Es gilt immer der **gespeicherte** ATR-Wert vom Zeitpunkt der Einschätzung.
- **Bullisch/bärisch:** Treffer, wenn der Kurs mindestens die Schwelle in die richtige Richtung gelaufen ist; Fehler, wenn mindestens die Schwelle in die falsche Richtung; dazwischen „kein Urteil“ (wird angezeigt, zählt aber nicht).
- **Neutral:** Treffer, wenn die Bewegung kleiner als die Schwelle bleibt. Neutral wird **getrennt** ausgewiesen und nicht mit Münzwurf verglichen, sondern damit, wie oft Gold im selben Fenster ohnehin ruhig blieb.
- **Session-Liste und Tagesausblick werden getrennt ausgewertet und nie zusammengezählt.**

## 4. Listen und Kennzahlen (je Liste getrennt)
Eigene Zeilen in der Trefferliste, **nie zusammengezählt**:
- Sessions · **xAI** (offiziell)
- Sessions · **Claude** (Zweitmeinung)
- Sessions · **nur wenn beide einig** (nur Fenster, in denen xAI und Claude dieselbe Richtung hatten)
- Tagesausblick · xAI / Claude (getrennt)
- **Fontanelli EA** · Trades

Kennzahlen je Liste:
- Trefferquote (nur bullisch/bärisch, ohne „kein Urteil“) mit 95-%-Vertrauensbereich und Anzahl.
- Punkte in Schwellen-Einheiten: + Bewegung in Richtung der Einschätzung, − dagegen (so sind kurze und lange Fenster vergleichbar).
- Trefferquote je Sicherheitsstufe und je Session (Asien, London, New York, jeweils mit Bestätigung).
- Pflicht-Vergleiche: Münzwurf (50 %), „Richtung des vorigen Fensters fortsetzen“, „immer long“.

## 5. Aussagekraft
Vor **100** gewerteten Einschätzungen (je Liste) gibt es keine Aussage „das Desk ist gut“.
Als „besser als Zufall“ gilt erst (einseitig, 95 %): 100 Wertungen ab 59 %, 200 ab 56,5 %, 500 ab 54 %.
Hinweis: Eine Bestätigung hängt oft mit der Einschätzung davor zusammen. Die Zahlen sind deshalb eher etwas zu günstig.

## 6. Fontanelli-EA-Trades
**Fontanelli EA: zugekaufter Handels-EA mit eigenen Einstellungen.**
- Gezählt wird jeder **abgeschlossene** Trade ab dem ersten Live-Tag (nicht rückwirkend).
- Der EA eröffnet je Kursziel eine eigene Order. Orders gleicher Richtung, die innerhalb von 60 Sekunden eröffnet wurden, zählen zusammen als **ein** Trade.
- Treffer = Trade schließt insgesamt **mit Gewinn nach Kosten** (Spread, Swap, Kommission).
- Immer zusätzlich das Ergebnis in **Cent**.
- Im Stream werden Fontanelli-EA-Trades **5 Minuten verzögert** gezeigt. Das ist kein Signal.

## 7. Fälschungssicherheit
- Jede Einschätzung wird **vor** Beginn ihres Zeitraums hier eingetragen (automatisch, 5 Minuten vorher). Die Uhrzeit des Hochladens zeigt GitHub bei jeder Änderung.
- Jeder Eintrag enthält den Prüfwert (SHA-256) des vorherigen – ändert man einen alten Eintrag, bricht die Kette.
- Zusätzlich täglich ein OpenTimestamps-Zeitstempel der Tagesdatei.
- Nichts wird gelöscht. Fehler werden in `korrekturen.jsonl` ergänzt.

## 8. Monatsauswertung
Je Liste (siehe Abschnitt 4): Anzahl (abgegeben / gewertet / kein Urteil / neutral / ausgefallen / zu spät / Markt geschlossen), Quote, Punkte, Vergleiche,
Quote je Sicherheitsstufe und je Session, beste und schlechteste Einschätzung, Fontanelli-EA-Ergebnis, was wir ändern.

**Keine Anlageberatung. Kein Signal. Keine Empfehlung.**
