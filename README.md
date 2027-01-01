# NostalgIQ Playlists

Songlisten mit Titel, Interpret, Jahr und YouTube-Link, gemacht für das Musikquiz
[NostalgIQ](https://github.com/FLaboratory/nostalgiq). Dort sind sie schon enthalten.

| Datei | Inhalt | Songs |
| --- | --- | --- |
| [welthits.csv](welthits.csv) | Songs, die in vielen Wikipedia-Sprachen vorkommen, dazu Klassiker | 3141 |
| [rock.csv](rock.csv) | Rock, Punk, Grunge und Britpop | 1139 |
| [metal.csv](metal.csv) | Metal, Nu Metal und Metalcore | 501 |
| [hiphop-rap.csv](hiphop-rap.csv) | Hip-Hop und Rap, 1979 bis heute | 826 |
| [deutschrap.csv](deutschrap.csv) | Deutschrap, 1980er bis heute | 255 |
| [song-contest.csv](song-contest.csv) | Beiträge zum Eurovision Song Contest | 320 |
| [ndw.csv](ndw.csv) | Neue Deutsche Welle | 36 |

## Format

`Card#,Title,Artist,Year,URL`, UTF-8 mit Kopfzeile. Mehrere Interpreten sind mit Komma getrennt.

Die Spalten sind dieselben wie in
[andygruber/songseeker-hitster-playlists](https://github.com/andygruber/songseeker-hitster-playlists).

## Karten für SongSeeker drucken

[SongSeeker](https://github.com/andygruber/songseeker) spielt den Song ab, dessen Karte man scannt. Fertige Karten gibt es
für diese Listen nicht, aber der [SongSeeker Card Generator](https://github.com/andygruber/songseeker-card-generator)
macht aus einer Liste ein PDF zum Ausdrucken. Nach seiner Installation (Python ab 3.11):

```
python card_generator.py rock.csv rock.pdf
```

Mit diesen Listen ist das noch nicht getestet. Die Spalten passen aber, es sollte also grundsätzlich funktionieren.

Die Listen sind ungefähr nach Bekanntheit sortiert. Für weniger Karten einfach die hinteren Zeilen löschen. Auch die
Zusatzspalte `Indexed` muss man gegebenenfalls vorher entfernen, falls eine Liste sie enthält.

## Indizierte Songs

Songs, die in Deutschland als jugendgefährdend indiziert sind, bekommen eine `1` in der Zusatzspalte `Indexed`. NostalgIQ
lässt sie weg, solange der Betreiber sie nicht mit `ALLOW_INDEXED=1` ausdrücklich zulässt. Derzeit ist kein Song markiert.
Ein Abgleich mit der amtlichen Liste hat nicht stattgefunden, Hinweise gern als Issue.

## Herkunft

Die Daten stammen aus [Wikidata](https://www.wikidata.org/), Klassiker und ein großer Teil der Rap-Listen sind von Hand ergänzt. Beim Erstellen
wurde jedes Video abgefragt: Es war vorhanden, und Titel und Interpret passten. Live-Aufnahmen, Cover und Remixe sind
aussortiert, soweit der Videotitel sie nennt. Je Interpret sind höchstens 20 Songs enthalten.

Videos können seitdem verschwunden oder in einzelnen Ländern gesperrt sein, und einzelne Jahre können falsch sein.
Korrekturen gern als Issue oder Pull Request.

## Lizenz

[CC0 1.0](LICENSE): frei nutzbar, auch ohne Namensnennung. Das gilt für die Listen, nicht für die Musik und die Videos.
