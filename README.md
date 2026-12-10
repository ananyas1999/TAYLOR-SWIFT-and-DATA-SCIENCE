# TAYLOR SWIFT and DATA SCIENCE 
Welcome to the Eras of Exploratory Analysis! From Fearless feature engineering to Reputation-level sentiment analysis, this is where Swiftie passion meets Python precision 



1. **SENTIMENT ANALYSIS**


Imagine reading Taylor’s lyrics and asking:
“Is this song happy or sad?”
“Is Taylor telling a personal story or stating a fact?”

Sentiment and subjectivity analysis helps us quantify those emotions and tones using Natural Language Processing (NLP). Here's what the two terms mean:

Sentiment Polarity -> Measures if the lyric feels positive, neutral, or negative | Ranges from -1 (very sad/angry) to +1 (very happy/loving)

Subjectivity -> Measures how personal or emotional the lyric is vs. just stating facts | Ranges from 0 (factual) to 1 (opinionated or emotional)

By doing sentiment and subjectivity analysis on Taylor Swift's lyrics, we're answering questions like:
Which albums are more emotionally uplifting or darker in tone?
Which albums contain the most deeply personal storytelling?
How has Taylor’s emotional tone shifted across her career and re-recordings?
Can fans or listeners get a quick idea of the "mood" of an album before listening?

Sentiment Polarity Chart
Albums like Hannah Montana: The Movie, The More Lover Chapter, and Folklore (Deluxe) have the most positive average sentiment.
Albums like Women in Music Pt. III, 1989 (Deluxe), and Fifty Shades Darker are on the more negative side. 
This tells us which albums feel emotionally lighter vs. darker overall.

ONE DRAWBACK I FACED HERE - SINCE THE REPOSITORY CONSISTS OF ALL SONGS BY TAYLOR, THERE ARE ALBUMS THAT ARE MOVIES AND NOT STANDALONE TAYLOR ALBUMS. 

Subjectivity Chart
Albums like Women in Music Pt. III and 1989 (Deluxe) are super subjective, meaning the lyrics are highly personal/opinion-based.
Hannah Montana: The Movie and The More Lover Chapter are on the less subjective side (more descriptive or storytelling-like).


USE CASE - 
If sentiment is about how happy or sad the lyrics feel,
and subjectivity is about how personal or emotionally raw they are,
then this project reveals the emotional personality of each Taylor Swift album.

Fans can use this to:
                    **Build custom playlists by mood (e.g., "positive vibes only" or "late night sad songs"), 
                    Understand Taylor’s emotional journey across the eras, 
                    Appreciate the depth and diversity of her songwriting**

## Repository contents

- `taylor_sentiment_analysis.ipynb` - the analysis notebook. It loads `songs.csv`, cleans the `Lyrics` text, scores each song with TextBlob, and charts average polarity and subjectivity by album.
- `songs.csv` - one row per song, with `Title`, `Album`, and full `Lyrics` columns. This is the file the notebook reads.
- `lyrics.csv` - a line-level version of the lyrics, with `Song`, `Album`, `Lyric`, `Previous Lyric`, `Next Lyric`, and `Multiplicity` columns. The notebook does not read this file; it is kept for line-level work.
- `DATA_DICTIONARY.md` - column definitions for both CSV files.
- `requirements.txt` - Python packages imported by the notebook.

## Method

1. Load `songs.csv` with pandas and strip whitespace from the `Lyrics` column, dropping rows with missing lyrics.
2. Score each song's lyrics with TextBlob, producing a polarity score (-1 to +1) and a subjectivity score (0 to 1).
3. Group by `Album` and average the two scores, then rank albums by polarity.
4. Visualize the album-level results with matplotlib, seaborn, and plotly charts.

## Running the notebook

Install the dependencies, then open the notebook from the repository root so the relative `songs.csv` path resolves:

```bash
pip install -r requirements.txt
jupyter notebook taylor_sentiment_analysis.ipynb
```

## Caveat

The dataset includes every song credited in the source data, so some `Album` values are soundtracks or other collections (for example, Hannah Montana: The Movie and Fifty Shades Darker) rather than standalone Taylor Swift albums. Album-level averages for those entries should be read with that in mind.
