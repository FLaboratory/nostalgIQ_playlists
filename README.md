# NostalgIQ Playlists

Songlisten für das Musikquiz [NostalgIQ](https://github.com/FLaboratory/NostalgIQ).

| Datei | Inhalt | Songs |
| --- | --- | --- |
| [welthits.csv](welthits.csv) | International bekannte Songs | 3141 |
| [rock.csv](rock.csv) | Rock, Punk, Grunge, Britpop | 1139 |
| [metal.csv](metal.csv) | Metal, Nu Metal, Metalcore | 501 |
| [hiphop-rap.csv](hiphop-rap.csv) | Hip-Hop und Rap | 1020 |
| [deutschrap.csv](deutschrap.csv) | Deutschrap | 338 |
| [ndw.csv](ndw.csv) | Neue Deutsche Welle | 162 |
| [apres-ski-malle.csv](apres-ski-malle.csv) | Après-Ski- und Malle-Hits | 266 |
| [song-contest.csv](song-contest.csv) | Eurovision Song Contest | 320 |

Spalten: `Card#,Title,Artist,Year,URL`

## Zusatzdaten

Schlüssel ist die YouTube-ID. Sie gelten auch für die Listen von
[andygruber](https://github.com/andygruber/songseeker-hitster-playlists).

| Datei | Inhalt |
| --- | --- |
| [difficulty.json](difficulty.json) | Bekanntheit, geschätzt: 1 Kennt doch jeder, 2 Liebhaber, 3 Genre-Kenner |
| [refrains.json](refrains.json) | Länge und Beginn des ersten Refrains in Sekunden |
| [corrections.json](corrections.json) | Korrigierte Angaben, ersetzte und gesperrte Videos |

## Karten drucken

Mit dem [SongSeeker Card Generator](https://github.com/andygruber/songseeker-card-generator), mit diesen Listen nicht
getestet:

```
python card_generator.py rock.csv rock.pdf
```

Enthält eine Liste die Spalte `Indexed` (in Deutschland indizierte Songs), vorher entfernen. Derzeit ist keiner markiert,
geprüft wurde das nicht.

## Lizenz

[CC0 1.0](LICENSE) für die Listen und Zusatzdaten, nicht für Musik und Videos. Quelle: [Wikidata](https://www.wikidata.org/)
und eigene Ergänzungen. Fehler gern als Issue.
