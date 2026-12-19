# sqlite-amalgamation

Die unveränderte SQLite-Amalgamation (`sqlite3.c` und `sqlite3.h`) aus dem
offiziellen Archiv von sqlite.org - damit sie sich als Git-Submodul auf
einem festen Tag einbinden lässt. Der offizielle Spiegel
`github.com/sqlite/sqlite` enthält nur den Quellbaum; die Amalgamation
entsteht daraus erst mit `make`.

Je Fassung ein Commit und ein Tag `version-X.Y.Z`. An den Dateien wird
nichts geändert.

## Fassung

| | |
|---|---|
| SQLite | 3.55.0 vom 2026-12-07 |
| Tag | `version-3.55.0` |
| Quelle | https://sqlite.org/2026/sqlite-amalgamation-3550000.zip |
| Größe des Archivs | 3.076.745 Bytes |
| SHA3-256 des Archivs | `d1ae05ff834bde94ce8d795034d3727ea12fae09711b96703539ba580b824214` (stimmt mit https://sqlite.org/download.html überein) |

| Datei | Bytes | SHA3-256 |
|---|---|---|
| `sqlite3.c` | 9.796.105 | `0ec0baba5c3f7d2a1b50193495f90d4336bf218d7d10ee29af0c7dedf16d3156` |
| `sqlite3.h` | 699.967 | `f821ac60994e722952dafe717d3a6c46cb10092e4d2ae426f96b5012408dcbf2` |

Die übrigen Dateien des Archivs (`shell.c`, `sqlite3ext.h`) fehlen hier mit
Absicht: Es geht nur um die Bibliothek.

## Selbst prüfen

```
openssl dgst -sha3-256 sqlite3.c sqlite3.h
```

Die Werte müssen mit der Tabelle übereinstimmen - und mit denselben Dateien
im Archiv von sqlite.org.

## Lizenz

SQLite ist gemeinfrei, siehe https://sqlite.org/copyright.html. Diese
README ebenso.

## Neue Fassung

1. Das Archiv `sqlite-amalgamation-*.zip` von https://sqlite.org/download.html
   laden und seine SHA3-256 mit der Seite vergleichen.
2. `sqlite3.c` und `sqlite3.h` ersetzen, die Tabellen oben anpassen.
3. Ein Commit `SQLite X.Y.Z`, ein Tag `version-X.Y.Z`.
