# Data dictionary

Column definitions for the two CSV files in this repository, taken from their actual headers.

## songs.csv

One row per song. This is the file `taylor_sentiment_analysis.ipynb` reads.

| Column | Description |
| --- | --- |
| `Title` | Song title, including version markers where present (for example, Taylor's Version or From The Vault). |
| `Album` | Album or collection the song belongs to. Some values are soundtracks or other collections rather than standalone albums. |
| `Lyrics` | Full lyric text for the song, including section markers such as `[Verse]` and `[Chorus]`. |

The notebook derives two additional columns from `Lyrics` at analysis time; they are not stored in the CSV:

| Derived column | Description |
| --- | --- |
| `Polarity` | TextBlob sentiment polarity for the song's lyrics, from -1 (negative) to +1 (positive). |
| `Subjectivity` | TextBlob subjectivity for the song's lyrics, from 0 (factual) to 1 (personal or emotional). |

## lyrics.csv

One row per lyric line. The notebook does not read this file; it supports line-level analysis.

| Column | Description |
| --- | --- |
| `Song` | Song title the line belongs to. |
| `Album` | Album or collection the song belongs to. |
| `Lyric` | A single lyric line. |
| `Previous Lyric` | The line before `Lyric` in the song; blank at the start of a section. |
| `Next Lyric` | The line after `Lyric` in the song; blank at the end of a section. |
| `Multiplicity` | How many times the line repeats in sequence. |
