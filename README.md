# The Bechdel Test in Indian Cinema

How has the representation of women in Hindi, Tamil and Telugu films changed since 1970? This project builds a dataset of Indian films, matches each one to its Bechdel Test result, and tracks the pass rate by decade, language and genre.

A film passes the Bechdel Test if it has at least two named women who talk to each other about something other than a man.

## Key findings

<p align="center">
  <img src="figures/pass_rate_by_decade.png" alt="Share of films passing (1.0) and not passing (0.0) the Bechdel Test in each decade from 1971 to 2020" width="75%">
</p>

- **The pass rate was flat for 30 years, then jumped.** Fewer than 10% of films from 1971 to 2000 pass. That rises to about 35% for 2001–2010 and about 41% for 2011–2020.
- **Language makes little difference.** Tamil, Telugu and Hindi films all average between 0.31 and 0.34, so the gap between industries is much smaller than the gap between decades.
- **Even in the most recent decade, most films do not pass.**

<p align="center">
  <img src="figures/score_by_language.png" alt="Average Bechdel Test score for Tamil, Telugu and Hindi films" width="65%">
</p>

The final notebook also looks at ratings against Bechdel results, genre breakdowns, and the trend alongside major social events in India.

## Method

1. **Collect** ([Bechdel_Web_scraping.ipynb](Bechdel_Web_scraping.ipynb)). Pull Hindi (7,955), Tamil (4,727) and Telugu (2,908) film records from the TMDB API, then look up each title on the [bechdeltest.com](https://bechdeltest.com) API.
2. **Clean** ([Bechdel_Preprocessing.ipynb](Bechdel_Preprocessing.ipynb)). Merge the three languages, remove duplicates and incomplete rows, and keep films released from 1970 onward, leaving about 5,900 films.
3. **Analyze** ([Bechdel_Test_final.ipynb](Bechdel_Test_final.ipynb)). Answer eight questions on trends by year, decade, language, genre and audience rating.

## Limitations

- **Missing scores are counted as "not passing".** Many Indian films have no entry on bechdeltest.com, and the analysis fills those gaps with 0. This pushes pass rates down, most of all for older and less widely reviewed films, so part of the rise after 2000 may reflect better coverage of recent films. Dropping unmatched films and comparing the two versions is the natural next step.
- Bechdel results are crowd-sourced, and the test measures presence, not the quality of a role.
- The dataset is not stored in this repository; the scraping notebook rebuilds it.

## Running it

```bash
pip install pandas numpy matplotlib seaborn requests
export TMDB_API_KEY=your_tmdb_key
jupyter notebook
```

Run the three notebooks in the order above. They were written in Google Colab, so file paths that start with `/content/` need to point to your local copies.

## Tech stack

Python · Pandas · Matplotlib · Seaborn · Requests · TMDB API · bechdeltest.com API
