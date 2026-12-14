---
layout: default
title: SQLite mit Python
---

[Home](/) . [Technische Dokumentation](/#technische-dokumentation) . [Python](index.html)

# SQLite mit Python

## Beschreibung
Wie immer ist dies kein komplettes Tutorial.
Hier dokumentiere ich, wie ich SQLite in meinem [Aktien-Dashboard](https://github.com/paintner-tech/stock_dashboard) einsetze. Dort werden in der Ansicht "Mein Depot" alle Käufe, Verkäufe und Dividenden gespeichert.

SQLite ist eine Datenbank in einer einzigen Datei. Es gibt keinen Server, keinen Dienst und keinen Benutzer, die man einrichten muss.

Für ein kleines Projekt wie das Dashboard war das für mich die beste Lösung:

* das Modul `sqlite3` ist in Python schon eingebaut
* die ganze Datenbank ist eine Datei: `config/depot.db`
* Sichern = Datei kopieren
* trotzdem echtes SQL mit Tabellen, Fremdschlüsseln und Prüfungen (CHECK)

> **Hinweis:** `sqlite3` gehört zur Standardbibliothek. Es gehört also **nicht** in die `requirements.txt`, `pip install sqlite3` schlägt fehl.

Die Datenbank liegt nur lokal und steht in der `.gitignore`. Meine echten Buchungen landen so nicht auf GitHub.

# Aufbau der Datenbank

Gespeichert werden nur zwei Dinge: Wertpapiere und Buchungen.
Bestand, Einstand und Gewinne werden **nicht** gespeichert, sondern immer aus den Buchungen berechnet. So kann nichts auseinanderlaufen.

```sql
CREATE TABLE wertpapiere (
    id        INTEGER PRIMARY KEY,
    ticker    TEXT NOT NULL UNIQUE,
    name      TEXT NOT NULL,
    typ       TEXT NOT NULL DEFAULT 'Aktie',
    isin      TEXT,
    angelegt  TEXT NOT NULL
);

CREATE TABLE buchungen (
    id             INTEGER PRIMARY KEY,
    wertpapier_id  INTEGER NOT NULL REFERENCES wertpapiere(id) ON DELETE RESTRICT,
    art            TEXT NOT NULL CHECK (art IN ('Kauf', 'Verkauf', 'Dividende')),
    datum          TEXT NOT NULL,
    stueck         REAL,
    betrag         REAL NOT NULL CHECK (betrag >= 0),
    gebuehren      REAL NOT NULL DEFAULT 0 CHECK (gebuehren >= 0),
    steuern        REAL NOT NULL DEFAULT 0 CHECK (steuern >= 0),
    quellensteuer  REAL NOT NULL DEFAULT 0 CHECK (quellensteuer >= 0),
    notiz          TEXT,
    erfasst        TEXT NOT NULL
);

CREATE INDEX idx_buchungen_wertpapier ON buchungen(wertpapier_id, datum);
```

Ein paar Punkte, über die ich gestolpert bin:

* SQLite hat keinen eigenen Datumstyp. Ich speichere das Datum als Text im ISO-Format `2026-12-14`. Das lässt sich direkt sortieren und vergleichen.
* `CHECK` verhindert schon in der Datenbank falsche Werte, z. B. eine Buchungsart "Kaufen" oder negative Gebühren.
* `ON DELETE RESTRICT` verhindert, dass ein Wertpapier gelöscht wird, an dem noch Buchungen hängen.

# Verbindung öffnen

## Beispiel

```python
import sqlite3
from pathlib import Path

DEPOT_FILE = Path(__file__).parent / "config" / "depot.db"

def connect(path=DEPOT_FILE):
    path = Path(path)
    path.parent.mkdir(parents=True, exist_ok=True)
    conn = sqlite3.connect(path)
    conn.row_factory = sqlite3.Row
    conn.execute("PRAGMA foreign_keys = ON")
    migrate(conn)
    return conn
```

## Erklärung

* `sqlite3.connect()` legt die Datei an, wenn sie noch nicht existiert. Den Ordner muss man aber selbst anlegen, deshalb `mkdir`.
* `row_factory = sqlite3.Row` sorgt dafür, dass man Spalten mit Namen ansprechen kann: `row["ticker"]` statt `row[1]`.
* **Wichtig:** Fremdschlüssel sind in SQLite standardmäßig **aus**. `PRAGMA foreign_keys = ON` muss bei **jeder** Verbindung neu gesetzt werden. Ohne das wird `REFERENCES ... ON DELETE RESTRICT` einfach ignoriert.

Im Dashboard wird die Verbindung beim Aufbau der Seite geöffnet und am Ende immer wieder geschlossen:

```python
try:
    conn = db.connect()
except Exception as exc:
    st.error(f"Die Depot-Datenbank konnte nicht geöffnet werden: {exc}")
    return
try:
    # ... Tabs anzeigen, Buchungen lesen und schreiben
finally:
    conn.close()
```

# Schema-Versionen mit PRAGMA user_version

Irgendwann ändert sich die Tabelle. Bei mir kam z. B. später die WKN dazu. Die vorhandene `depot.db` muss dann automatisch angepasst werden, ohne dass Daten verloren gehen.

SQLite hat dafür ein freies Feld im Dateikopf: `PRAGMA user_version`. Darin steht bei mir, welche Version das Schema hat.

## Beispiel

```python
MIGRATIONEN = [
    # Version 1: Wertpapiere und Buchungen
    """
    CREATE TABLE wertpapiere ( ... );
    CREATE TABLE buchungen ( ... );
    """,
    # Version 2: WKN zum Wertpapier
    """
    ALTER TABLE wertpapiere ADD COLUMN wkn TEXT;
    """,
]

SCHEMA_VERSION = len(MIGRATIONEN)

def migrate(conn):
    version = conn.execute("PRAGMA user_version").fetchone()[0]
    if version > SCHEMA_VERSION:
        raise RuntimeError(
            f"Die Datenbank hat Version {version}, dieses Programm kennt nur bis "
            f"{SCHEMA_VERSION}. Bitte das Dashboard aktualisieren.")
    for nummer in range(version, SCHEMA_VERSION):
        # Schritt und neue Versionsnummer in einer Transaktion: ganz oder gar nicht
        conn.executescript("BEGIN;" + MIGRATIONEN[nummer] +
                           f";PRAGMA user_version = {nummer + 1};COMMIT;")
    return SCHEMA_VERSION
```

## Erklärung

* Neue Datenbank: `user_version` ist 0, es werden alle Schritte ausgeführt.
* Alte Datenbank mit Version 1: nur Schritt 2 wird ausgeführt.
* Jeder Schritt läuft zusammen mit dem Hochzählen der Version in **einer** Transaktion. Bricht etwas ab, bleibt die Datenbank auf dem alten Stand.
* Ist die Datenbank neuer als das Programm, wird abgebrochen statt irgendetwas kaputt zu machen.

> **Regel:** Bestehende Schritte nie ändern, nur neue hinten anhängen.

# Daten schreiben

## Beispiel: Wertpapier anlegen

```python
def wertpapier_anlegen(conn, ticker, name, typ="Aktie", isin=None, wkn=None):
    ticker = str(ticker).strip().upper()
    row = conn.execute("SELECT id FROM wertpapiere WHERE ticker = ?", (ticker,)).fetchone()
    if row:
        if isin or wkn:
            with conn:
                conn.execute("UPDATE wertpapiere SET isin = COALESCE(isin, ?), wkn = COALESCE(wkn, ?) "
                             "WHERE id = ?", (isin, wkn, row["id"]))
        return row["id"]
    with conn:
        cur = conn.execute(
            "INSERT INTO wertpapiere (ticker, name, typ, isin, wkn, angelegt) VALUES (?, ?, ?, ?, ?, ?)",
            (ticker, name, typ, isin, wkn, _jetzt()))
    return cur.lastrowid
```

## Erklärung

* **Immer `?` als Platzhalter verwenden**, nie die Werte mit f-Strings ins SQL bauen. So kann ein Name wie `O'Reilly` das SQL nicht kaputt machen (SQL-Injection).
* Die Werte werden als Tupel übergeben. Bei nur einem Wert das Komma nicht vergessen: `(ticker,)`
* `with conn:` macht automatisch `commit()` am Ende oder `rollback()` bei einem Fehler. Ohne commit ist die Änderung nach dem Schließen weg.
* `cur.lastrowid` liefert die `id` der neu angelegten Zeile.
* `COALESCE(isin, ?)` schreibt die ISIN nur, wenn noch keine da ist. Ein vorhandener Wert wird nicht überschrieben.

> **Achtung:** `with conn:` schließt die Verbindung **nicht**. Es geht nur um die Transaktion. Schließen muss man selbst mit `conn.close()`.

## Beispiel: Buchung anlegen

```python
with conn:
    cur = conn.execute(
        "INSERT INTO buchungen (wertpapier_id, art, datum, stueck, betrag, gebuehren, "
        "steuern, quellensteuer, notiz, erfasst) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?)",
        (wp_id, "Kauf", "2026-03-02", 10, 1850.00, 4.90, 0, 0, None, _jetzt()))
```

Vorher prüft das Dashboard in Python, ob die Buchung Sinn ergibt, z. B. dass nicht mehr Stücke verkauft werden als im Bestand sind. Das kann ein `CHECK` in SQLite nicht, weil dafür alle Buchungen eines Wertpapiers angeschaut werden müssen.

# Daten lesen

## Beispiel: Buchungen mit JOIN

```python
def buchungen(conn, wertpapier_id=None):
    sql = ("SELECT b.*, w.ticker, w.name FROM buchungen b "
           "JOIN wertpapiere w ON w.id = b.wertpapier_id")
    params = ()
    if wertpapier_id is not None:
        sql += " WHERE b.wertpapier_id = ?"
        params = (wertpapier_id,)
    return [dict(r) for r in conn.execute(sql, params)]
```

## Erklärung

* Der `JOIN` holt zu jeder Buchung gleich Ticker und Name des Wertpapiers dazu.
* Die `WHERE`-Bedingung wird nur angehängt, wenn sie gebraucht wird. Der Wert selbst geht aber trotzdem über `?`.
* `dict(r)` macht aus jeder `sqlite3.Row` ein normales Dictionary. Damit lässt sich danach in Python einfach weiterrechnen (z. B. FIFO für den Einstand) oder ein DataFrame bauen.

## Beispiel: Löschen nur ohne Buchungen

```python
def wertpapier_loeschen(conn, wertpapier_id):
    anzahl = conn.execute("SELECT COUNT(*) FROM buchungen WHERE wertpapier_id = ?",
                          (wertpapier_id,)).fetchone()[0]
    if anzahl:
        raise BuchungsFehler(f"Das Wertpapier hat noch {anzahl} Buchung(en) und kann nicht "
                             "gelöscht werden.")
    with conn:
        conn.execute("DELETE FROM wertpapiere WHERE id = ?", (wertpapier_id,))
```

Doppelt hält besser: Die Prüfung in Python liefert eine verständliche Meldung im Dashboard, `ON DELETE RESTRICT` in der Datenbank schützt zusätzlich.

# Testen mit einer eigenen Datenbank

Weil `connect()` den Pfad als Parameter hat, können die Tests eine eigene, leere Datenbank in einem temporären Ordner verwenden. Die echte `depot.db` wird dabei nicht angefasst.

```python
import tempfile
from pathlib import Path
import depot_db as db

tmp = tempfile.TemporaryDirectory()
conn = db.connect(Path(tmp.name) / "config" / "depot.db")

wp = db.wertpapier_anlegen(conn, "AAPL", "Apple")
db.buchung_anlegen(conn, wp, "Kauf", "2026-01-15", betrag=1500, stueck=10)

print(conn.execute("PRAGMA user_version").fetchone()[0])   # aktuelle Schema-Version
conn.close()
tmp.cleanup()
```

# Datenbank auf der Kommandozeile ansehen

Für das Dashboard braucht man nichts zusätzlich. Um selbst in die Datei zu schauen, gibt es das Programm `sqlite3`:

```bash
apt install sqlite3
```

Datenbank **nur lesend** öffnen, damit nichts versehentlich geändert wird:

```bash
sqlite3 -readonly -header -column config/depot.db
```

Nützliche Befehle darin:

```sql
.tables
.schema buchungen
SELECT * FROM wertpapiere;
SELECT b.datum, b.art, w.name, b.stueck, b.betrag, b.gebuehren, b.steuern
  FROM buchungen b JOIN wertpapiere w ON w.id = b.wertpapier_id
  ORDER BY b.datum;
PRAGMA user_version;
.quit
```

## Die Punkt-Befehle

Alles, was mit einem Punkt anfängt, ist kein SQL, sondern ein Befehl der sqlite3-Shell. Diese Befehle brauchen **kein** Semikolon am Ende. SQL-Befehle dagegen schon, sonst wartet die Shell mit `...>` auf mehr.

| Befehl | Bedeutung |
|------|-----------|
| `.help` | alle Befehle anzeigen |
| `.tables` | alle Tabellen anzeigen |
| `.schema` | CREATE-Befehle aller Tabellen anzeigen |
| `.schema buchungen` | CREATE-Befehl einer Tabelle |
| `.indexes buchungen` | Indizes einer Tabelle |
| `.databases` | welche Datei geöffnet ist |
| `.headers on` | Spaltennamen mit ausgeben |
| `.mode column` | Ausgabe als Spalten |
| `.mode box` | Ausgabe als Tabelle mit Rahmen |
| `.mode csv` | Ausgabe als CSV |
| `.mode markdown` | Ausgabe als Markdown-Tabelle |
| `.once datei.csv` | nur die nächste Ausgabe in eine Datei |
| `.output datei.txt` | alle Ausgaben in eine Datei |
| `.output` | Ausgabe wieder auf den Bildschirm |
| `.read datei.sql` | SQL-Befehle aus einer Datei ausführen |
| `.timer on` | Laufzeit jeder Abfrage anzeigen |
| `.show` | aktuelle Einstellungen anzeigen |
| `.quit` oder `.exit` | sqlite3 beenden |

### Beispiel: Tabellen und Aufbau ansehen

```
sqlite> .tables
buchungen    wertpapiere
sqlite> .indexes buchungen
idx_buchungen_wertpapier
sqlite> .schema wertpapiere
CREATE TABLE wertpapiere (
        id        INTEGER PRIMARY KEY,
        ticker    TEXT NOT NULL UNIQUE,
        name      TEXT NOT NULL,
        typ       TEXT NOT NULL DEFAULT 'Aktie',
        isin      TEXT,
        angelegt  TEXT NOT NULL
    , wkn TEXT);
```

Gut zu sehen: Die Spalte `wkn` wurde später mit `ALTER TABLE` angehängt (Schema-Version 2).

### Beispiel: schönere Ausgabe

```
sqlite> .mode box
sqlite> SELECT ticker, name, isin FROM wertpapiere;
┌────────┬───────────┬──────────────┐
│ ticker │   name    │     isin     │
├────────┼───────────┼──────────────┤
│ AAPL   │ Apple     │ US0378331005 │
│ MSFT   │ Microsoft │ US5949181045 │
└────────┴───────────┴──────────────┘
```

### Beispiel: Ergebnis direkt in eine CSV-Datei

```
sqlite> .headers on
sqlite> .mode csv
sqlite> .once dividenden.csv
sqlite> SELECT * FROM buchungen WHERE art = 'Dividende';
sqlite> .mode column
```

`.once` gilt nur für die nächste Abfrage, danach geht die Ausgabe wieder auf den Bildschirm.

### Beispiel: Abfragen aus einer Datei

Abfragen, die ich öfter brauche, lege ich in eine Datei, z. B. `abfragen.sql`, und lade sie mit:

```
sqlite> .read abfragen.sql
```

Oder ohne die Shell zu öffnen:

```bash
sqlite3 -readonly -header -column config/depot.db < abfragen.sql
```

Ein einzelner Befehl geht auch direkt:

```bash
sqlite3 -readonly config/depot.db ".tables"
```

## Nützliche Abfragen fürs Depot

Bestand je Wertpapier (Käufe minus Verkäufe):

```sql
SELECT w.name,
       SUM(CASE WHEN b.art = 'Kauf'    THEN b.stueck
                WHEN b.art = 'Verkauf' THEN -b.stueck
                ELSE 0 END) AS stueck
  FROM buchungen b JOIN wertpapiere w ON w.id = b.wertpapier_id
 GROUP BY w.name
HAVING stueck > 0;
```

Dividenden pro Jahr, brutto und netto:

```sql
SELECT substr(datum, 1, 4) AS jahr,
       ROUND(SUM(betrag), 2) AS brutto,
       ROUND(SUM(betrag - gebuehren - steuern - quellensteuer), 2) AS netto
  FROM buchungen
 WHERE art = 'Dividende'
 GROUP BY jahr
 ORDER BY jahr;
```

Hier sieht man, warum das Datum als ISO-Text gespeichert ist: `substr(datum, 1, 4)` liefert direkt das Jahr.

Gebühren insgesamt:

```sql
SELECT ROUND(SUM(gebuehren), 2) AS gebuehren_gesamt FROM buchungen;
```

Anzahl Buchungen je Art:

```sql
SELECT art, COUNT(*) AS anzahl FROM buchungen GROUP BY art;
```

> **Hinweis:** Die Zahlen hier sind nur zum Nachschauen. Einstand und Gewinne nach FIFO rechnet das Dashboard in Python, das geht in reinem SQL nur sehr umständlich.

Buchungen als CSV exportieren, z. B. für Excel:

```bash
sqlite3 -readonly -header -csv config/depot.db "SELECT * FROM buchungen" > buchungen.csv
```

Mit grafischer Oberfläche geht es mit dem **DB Browser for SQLite**:

```bash
apt install sqlitebrowser
```

Buchungen ändere ich aber nur im Dashboard. Nur dort wird geprüft, ob z. B. ein Verkauf mehr Stücke hätte als vorhanden.

# Sichern

Zum Sichern reicht es, die Datei `config/depot.db` zu kopieren, am besten wenn das Dashboard gerade nichts schreibt.

Sicherer ist der eingebaute Backup-Befehl, der funktioniert auch während die Datenbank benutzt wird:

```bash
sqlite3 config/depot.db ".backup '/backup/depot_$(date +%F).db'"
```

Das lässt sich gut als Cronjob einrichten, z. B. jeden Abend um 22 Uhr:

```bash
0 22 * * * sqlite3 /opt/stock_dashboard/config/depot.db ".backup '/backup/depot_$(date +\%F).db'"
```

> **Hinweis:** In der crontab muss `%` als `\%` geschrieben werden.

# Wichtige Punkte kurz

| Thema | Was ich mache |
|------|-----------|
| Platzhalter | immer `?`, nie f-Strings im SQL |
| Fremdschlüssel | `PRAGMA foreign_keys = ON` bei jeder Verbindung |
| Spalten per Name | `conn.row_factory = sqlite3.Row` |
| Speichern | `with conn:` für commit / rollback |
| Schließen | `conn.close()` im `finally` |
| Datum | Text im ISO-Format `JJJJ-MM-TT` |
| Schema-Version | `PRAGMA user_version` + Liste mit Migrationen |
| Sichern | `.backup` oder Datei kopieren |
