# Religion in the Netherlands, 2036

Individual homework, *Religion in Europe, 2036* (Sociology, KSE).
Question: what will religion in the Netherlands look like in 2036: who will believe, who will belong, and who will practise?

**Short answer.** Religion keeps declining, mainly because each new generation is less religious than the last. The model gives roughly 29% belonging (range 21–32%), 11% monthly attendance (range 5.5–13%) and an average importance of God of 3.5 on a 1–10 scale (range 2.9–3.7) in 2036. Full text: [SCENARIO.md](SCENARIO.md).

## Data

EVS Trend File 1981–2017 (ZA7503, v3.0.0), GESIS Data Archive, https://doi.org/10.4232/1.14021. Country: Netherlands, five waves (1981, 1990, 1999, 2008, 2017), 7,173 respondents with a known birth year.

The data file is **not included** in this repository (about 227 MB, and it is distributed by GESIS). To reproduce the results, register at GESIS, download ZA7503 in SPSS (.sav) format, and upload the zip when a notebook asks for it.

## Variables

| Dimension | Variable | Definition used |
|---|---|---|
| Believing | `F063` | Importance of God in life, 1–10 (mean) |
| Belonging | `F024` | Belongs to a religious denomination (share) |
| Practice | `F028` | Attends services at least once a month (`F028` ≤ 3, share) |
| Cohort | `X002` | Year of birth (decades; before 1930 merged; 1980+) |
| Wave / year | `S002EVS`, `S020` | EVS wave and survey year |

## Contents

| File / folder | What it is |
|---|---|
| `religion_NL_part1.ipynb` | Loads the data, defines the three dimensions, builds cohort × wave tables and charts (Google Colab) |
| `religion_NL_part2.ipynb` | Forecast to 2036 with three scenarios and bootstrap intervals, plus the back-cast of 2017 (Google Colab) |
| `results/` | Part 1 output: tables (`table_*.csv`), cell sizes (`n_*.csv`), overall levels by wave, chart |
| `results2/` | Part 2 output: `forecast_2036.csv`, `backcast_2017.csv` and their charts |
| `SCENARIO.md` | One-page scenario for a general reader |
| `AI_log.md` | AI-use log |
| `MY_FORECAST.md` | My own forecast, written after the analysis |

## Method in brief

1. Respondents are grouped by birth cohort and survey wave; cells with fewer than 30 respondents are hidden.
2. For each dimension, one regression on birth cohort and survey year (OLS for importance of God, logistic for belonging and practice).
3. The 2036 population is assumed to keep the 2017 age structure; each person's birth year in 2036 is 2036 minus age.
4. Three scenarios for the period effect after 2017: `slow` (frozen), `base` (half of the estimated trend continues), `fast` (full trend continues). Intervals are 90% bootstrap intervals (200 resamples).
5. Back-cast: the same method fitted on waves up to 2008 predicts 2017. The model was too high in all three dimensions, so the final ranges in the scenario extend the lower end by the size of this error.

## Limitations

- Age, period and cohort effects cannot be separated exactly, so the linear model mixes them.
- Cohorts born after 1999 are not in the data; their level is extrapolated from the cohort trend.
- The Netherlands tested self-completed mixed-mode data collection in EVS 2017 (Luijkx et al. 2021, *European Sociological Review*), so part of the 2017 drop may be a method effect.
- The upper end of the ranges does not allow for a rebound like the one between 1999 and 2008.
- Bootstrap intervals cover sampling noise only.
