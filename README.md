# 🎬 Fandango Movies Rating Analysis

An exploratory data analysis project examining whether Fandango's movie-page star displays aligned with its underlying average user ratings, and how those scores compared with Rotten Tomatoes, Metacritic, and IMDb in a historical 2015 dataset.

> **Project report:** [Read the full findings report (PDF)](reports/Fandango_Movies_Rating_Analysis_Report.pdf)

## Overview

When a platform both displays movie ratings and sells movie tickets, it is reasonable to ask how closely its displayed scores reflect the ratings submitted by users. This project explores that question using a FiveThirtyEight dataset collected in 2015.

The notebook uses Python to inspect and clean the data, compare displayed and underlying Fandango scores, explore relationships between critic and user ratings, normalize ratings from different platforms to a 0-5 range, and visualize the results.

**Important scope note:** this is an analysis of a historical 2015 snapshot. It should not be interpreted as a statement about Fandango's current rating system.

## Key findings

The figures below are taken from the supplied notebook outputs. The cross-platform findings use the **145 movies** retained by the inner join between the filtered Fandango data and the other-sites dataset.

| Finding | Result |
|---|---:|
| Fandango records inspected | 504 |
| Films with zero Fandango votes removed | 69 |
| Fandango records remaining after vote filter | 435 |
| Other-sites records | 146 |
| Movies in the final cross-platform merge | 145 |
| Mean Fandango displayed stars in matched sample | **4.09 / 5** |
| Mean underlying Fandango rating in matched sample | **3.84 / 5** |
| Mean displayed-minus-underlying gap | **+0.245 stars** |
| Median displayed-minus-underlying gap | **+0.2 stars** |
| Maximum displayed-minus-underlying gap | **+0.5 stars** |
| Correlation between displayed stars and underlying rating | **0.995** |

### Notable examples

- **Turbo Kid (2015):** 5.0 displayed stars versus a 4.0 underlying rating. The notebook shows only 2 votes for this title, so the example should be treated cautiously.
- **Taken 3 (2015):** 4.5 displayed stars and a 4.1 underlying Fandango rating. The five normalized external scores average to 1.86/5 in the notebook's calculation.

### Visual findings

**Displayed Fandango stars vs. underlying Fandango rating**

![Fandango displayed stars vs. underlying rating](reports/figures/fandango_display_vs_actual_distribution.png)

**Fandango displayed stars vs. Rotten Tomatoes critic scores**

![Fandango vs. Rotten Tomatoes critics](reports/figures/fandango_vs_rotten_tomatoes_critics.png)

**Rating distributions across platforms**

![Cross-platform rating distributions](reports/figures/cross_platform_rating_distributions.png)

## Project objectives

1. Inspect the structure and quality of the Fandango and other-sites datasets.
2. Explore the relationship between displayed stars, underlying Fandango ratings, and vote counts.
3. Quantify the difference between displayed stars and the underlying rating.
4. Compare Rotten Tomatoes critic scores with Rotten Tomatoes user scores.
5. Explore Metacritic critic/user scores and IMDb/Metacritic vote counts.
6. Normalize scores to a common 0-5 range for exploratory comparison.
7. Identify titles with the lowest Rotten Tomatoes critic scores and examine their cross-platform ratings.

## Tools and libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Repository structure

A clean structure for the repository is:

```text
Fandango-Movies-Rating/
├── README.md
├── Code.ipynb
├── requirements.txt
├── data/
│   ├── fandango_scrape.csv
│   └── all_sites_scores.csv
└── reports/
    ├── Fandango_Movies_Rating_Analysis_Report.pdf
    └── figures/
        ├── fandango_display_vs_actual_distribution.png
        ├── fandango_vs_rotten_tomatoes_critics.png
        ├── cross_platform_rating_distributions.png
        ├── matched_sample_average_scores.png
        ├── taken_3_comparison.png
        └── worst_ten_rating_distributions.png
```

The notebook currently reads the CSV files from its working directory. If you move them into `data/`, update the two loading cells to:

```python
fandango = pd.read_csv("data/fandango_scrape.csv")
all_sites = pd.read_csv("data/all_sites_scores.csv")
```

**Filename check:** the supplied notebook expects `all_sites_scores.csv`. The original FiveThirtyEight file is commonly named `fandango_score_comparison.csv`. Either rename that file to match the notebook or update the notebook's `read_csv()` path. The code and actual repository filenames must match exactly.

## Data sources

The project is based on the FiveThirtyEight Fandango dataset associated with the article:

- [Be Suspicious Of Online Movie Ratings, Especially Fandango's](https://fivethirtyeight.com/features/be-suspicious-of-online-movie-ratings-especially-fandangos/)
- [FiveThirtyEight data repository - Fandango folder](https://github.com/fivethirtyeight/data/tree/master/fandango)

The dataset documentation states that the Fandango scrape was collected on **August 24, 2015**. The Fandango scrape contains movie title, displayed stars, underlying `ratingValue`, and vote count. The other-sites dataset contains Rotten Tomatoes critic/user scores, Metacritic critic/user scores, IMDb ratings, and vote counts.

## Methodology

1. Load both CSV files and inspect their columns, data types, missing values, and summary statistics.
2. Extract the release year from the movie title.
3. Explore Fandango's displayed `STARS`, underlying `RATING`, and `VOTES` fields.
4. Remove films with zero Fandango votes before analyzing the displayed-rating gap.
5. Calculate `STARS_DIFF = STARS - RATING`.
6. Compare Rotten Tomatoes critic and user scores and inspect their absolute differences.
7. Inner-join the cleaned Fandango data with the other-sites data on `FILM`.
8. Normalize external scores to a 0-5 range and compare the distributions.
9. Identify the ten lowest Rotten Tomatoes critic-rated films and inspect their normalized scores.

### Score normalization used in the notebook

| Source field | Conversion to 0-5 range |
|---|---:|
| Rotten Tomatoes critic score | divide by 20 |
| Rotten Tomatoes user score | divide by 20 |
| Metacritic critic score | divide by 20 |
| Metacritic user score | divide by 2 |
| IMDb user score | divide by 2 |

The notebook rounds the normalized per-film values to one decimal place.

## Run the project

1. Clone or download the repository.
2. Install the dependencies listed in `requirements.txt`.
3. Ensure both CSV files are in the expected location and that their names match the notebook's `read_csv()` paths.
4. Launch Jupyter Notebook or JupyterLab.
5. Open `Code.ipynb` and run the cells from top to bottom.

```bash
git clone https://github.com/harshkrsaw/Fandango-Movies-Rating-.git
cd Fandango-Movies-Rating-
pip install -r requirements.txt
jupyter notebook
```

## Limitations and interpretation

- The data is historical and reflects a 2015 snapshot, not present-day platform behavior.
- The cross-platform comparison is based on an inner join of 145 matching movie titles, not every film in either source dataset.
- Rotten Tomatoes' Tomatometer is the share of critics who gave a positive review; it is not an average star grade. Rescaling it to 0-5 makes the numeric ranges easier to plot, but does not make the score definitions identical.
- The analysis is descriptive. It shows differences in the observed data but does not establish intent, causality, or a reason for those differences.
- Some movies have small vote counts. Results for those titles may be unstable.

## Suggested future improvements

- Add explicit validation for missing values, duplicate titles, year extraction, and merge size.
- Export all presentation-ready plots into the `reports/figures/` directory.
- Add a short data dictionary and document any renamed source files.
- Pin package versions after confirming the environment used to run the notebook.
- Add a short executive-summary section and direct links to the report and key charts.

---

**Author:** @harshkrsaw  
**Project type:** Exploratory Data Analysis (EDA)  
**Focus:** Movie ratings, data cleaning, descriptive statistics, and visualization
