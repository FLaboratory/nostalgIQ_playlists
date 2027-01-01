# NostalgIQ Playlists

Songlisten mit Titel, Interpret, Jahr und YouTube-Link, gemacht für das Musikquiz
[NostalgIQ](https://github.com/FLaboratory/nostalgiq). Dort sind sie schon enthalten.

| Datei | Inhalt | Songs |
| --- | --- | --- |
| [welthits.csv](welthits.csv) | Songs, die es in mindestens 15 Wikipedia-Sprachen gibt, dazu Klassiker | 1155 |
| [rock.csv](rock.csv) | Rock, Punk, Grunge und Britpop | 570 |
| [metal.csv](metal.csv) | Metal, Nu Metal und Metalcore | 451 |
| [song-contest.csv](song-contest.csv) | Beiträge zum Eurovision Song Contest | 204 |

## Format

`Card#,Title,Artist,Year,URL`, UTF-8 mit Kopfzeile. Mehrere Interpreten sind mit Komma getrennt.

Die Spalten sind dieselben wie in
[andygruber/songseeker-hitster-playlists](https://github.com/andygruber/songseeker-hitster-playlists). Für diese Listen
gibt es keine gedruckten Karten. Wer sie mit SongSeeker spielen will, braucht eigene Karten, deren QR-Code den
YouTube-Link aus der Spalte `URL` enthält.

## Herkunft

Die Daten stammen aus [Wikidata](https://www.wikidata.org/), rund 60 Klassiker sind von Hand ergänzt. Beim Erstellen
wurde jedes Video abgefragt: Es war vorhanden, und Titel und Interpret passten. Live-Aufnahmen, Cover und Remixe sind
aussortiert, soweit der Videotitel sie nennt. Je Interpret sind höchstens 12 Songs enthalten.

Videos können seitdem verschwunden oder in einzelnen Ländern gesperrt sein, und einzelne Jahre können falsch sein.
Korrekturen gern als Issue oder Pull Request.

## Lizenz

[CC0 1.0](LICENSE): frei nutzbar, auch ohne Namensnennung. Das gilt für die Listen, nicht für die Musik und die Videos.
