# The Bechdel Test in Indian Cinema

**Do women in Indian films ever talk to each other about anything except a man?**

This project looks at more than 5,600 Hindi, Tamil and Telugu films released from 1970 to 2023 to see how the representation of women on screen has changed, and what might be behind it.

**The short answer:** Indian films have become much better at giving women a voice, but the progress has not been steady, and most films still don't pass.

## What is the Bechdel Test?

The Bechdel Test comes from a 1985 comic strip by Alison Bechdel. It asks three simple questions about a film:

1. Are there at least two women in it? (Many versions, including this one, ask that they have names.)
2. Do they talk to each other?
3. Do they talk about something other than a man?

In this project a film scores **1** if it meets all three and **0** if it does not. The **pass rate** is the share of films that score 1.

It is a very low bar. Passing does not make a film feminist, and failing does not make it bad. Across thousands of films, though, it shows how often women get a conversation of their own.

## What I found

### 1. Films are about five times as likely to pass as they used to be

Fewer than 10% of films from each decade between 1971 and 2000 pass. That rises to about 35% for 2001–2010 and about 41% for 2011–2020.

<p align="center">
  <img src="figures/pass_rate_by_decade.png" alt="Share of films passing (1.0) and not passing (0.0) the Bechdel Test in each decade from 1971 to 2020" width="75%">
</p>

### 2. Progress peaked around 2010, then slipped

The decade averages hide a sharp rise and fall. The yearly pass rate climbed to about 78% in 2010, dropped to about 23% by 2018, and has moved between roughly 30% and 47% since 2020.

### 3. Social movements alone don't explain the change

The chart below marks four major events in India against the yearly pass rate. The big rise came before the 2012 Delhi protests and the 2018 Me Too movement, not after them. The rate fell after 2012 and recovered somewhat after 2018. This compares timing only, so it cannot show cause and effect.

<p align="center">
  <img src="figures/pass_rate_by_year_with_events.png" alt="Yearly Bechdel pass rate from 1970 to 2023, with lines marking the Emergency, economic liberalization, the 2012 Delhi protests and the Me Too movement" width="85%">
</p>

### 4. Passing makes no real difference to audience ratings

Films that pass and films that don't have the same median rating, about 6 out of 10. Giving women real conversations did not cost films their audience scores.

<p align="center">
  <img src="figures/ratings_by_result.png" alt="Box plot of audience ratings for films that do not pass (0.0) and pass (1.0), with nearly identical medians" width="60%">
</p>

### 5. The three industries are close

Tamil, Telugu and Hindi films all average between 31% and 34%. When a film was made matters far more than its language.

<p align="center">
  <img src="figures/score_by_language.png" alt="Average Bechdel Test score for Tamil, Telugu and Hindi films" width="65%">
</p>

## How it was done

1. **Collect** ([Bechdel_Web_scraping.ipynb](Bechdel_Web_scraping.ipynb)). Pull Hindi (7,955), Tamil (4,727) and Telugu (2,908) film records from the TMDB API, with title, year, genres and audience rating, and gather film transcripts through a web scraping pipeline.
2. **Clean** ([Bechdel_Preprocessing.ipynb](Bechdel_Preprocessing.ipynb)). Merge the three languages, remove duplicates and incomplete rows, and keep films released from 1970 onward.
3. **Score.** Run the cleaned transcripts through a custom NLP model that checks the three Bechdel questions and labels each film 1 (pass) or 0 (does not pass).
4. **Analyze** ([Bechdel_Test_final.ipynb](Bechdel_Test_final.ipynb)). Compare pass rates by year, decade and language, against audience ratings, and alongside major social events.

## Limitations

- **The transcript and NLP code is not in this repository yet.** The notebooks here cover the film records, cleaning and analysis. The scraping notebook also contains an earlier attempt to look scores up on [bechdeltest.com](https://bechdeltest.com), which returned "not found".
- **938 films have no score and are counted as "not passing".** This pulls pass rates down.
- **Film counts differ between charts.** The saved notebook outputs come from more than one version of the dataset, the smallest with just over 5,600 films. A clean re-run on the final version is the next step.
- **Some years have few films**, so single-year spikes, such as 1981, should be read with care.
- The test measures whether women get a conversation, not the quality of their roles.

## Running it

```bash
pip install pandas numpy matplotlib seaborn requests
export TMDB_API_KEY=your_tmdb_key
jupyter notebook
```

The dataset is not stored here, and the final notebook needs the scored version, so it will not run from start to finish without it. The notebooks were written in Google Colab, so file paths that start with `/content/` need to point to your local copies.

## Tech stack

Python · NLP · Web scraping · Pandas · NumPy · Matplotlib · Seaborn · TMDB API
