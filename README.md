# Netflix U.S. Movie Comeback Analysis

**Amber Marquiss**

## Overview
This project uses Netflix's public Top 10 data to identify films that repeatedly return to the U.S. rankings and prioritize candidates for a hypothetical catalog promotion. It demonstrates data integration, feature engineering, transparent scoring, visual analysis and an executive marketing recommendation; it is not a trained recommendation model.

## Original findings
- The historical U.S. movie subset contains 1,460 title-week records and 708 unique title names between July 4, 2021 and April 14, 2024.
- 38 movies returned to the Top 10 at least once after missing a complete reporting week.
- The original analysis recommends a four-week promotional test featuring Sing 2, Despicable Me 2, The Boss Baby, Minions: The Rise of Gru and Trolls.
- The score is a ranking heuristic, not a forecast of future viewing, return on investment or promotional lift.

## Deliverables
- [Jupyter Notebook](netflix_movie_comeback_analysis.ipynb) — analysis, saved results and ranking.
- [Executive marketing pitch (PowerPoint)](reports/netflix_marketing_pitch.pptx) — original presentation with its embedded narration.
- [Data instructions](data/README.md) — source links and required workbook names.

## Data and methods
The [Netflix Top 10](https://www.netflix.com/tudum/top10/) country, global and Most Popular workbooks are used. Filter U.S. movie records, calculate gaps between weekly appearances, count comebacks and total listed weeks, and add global performance and first-91-day Most Popular status as supporting context. Candidates must have at least two comebacks. The ranking combines equally weighted percentile scores for comeback count and weeks listed. Visualizations include frequency charts, comparison plots, a word cloud and candidate score ranking.

## Reproduce locally
Install Python 3.10+ and run `python -m pip install -r requirements.txt` from this repository. Place the three workbooks listed in [data/README.md](data/README.md) in `data/`. Start Jupyter from the repository root and run all cells. The saved results reflect the original historical snapshot; later downloads may change eligibility, rankings and coverage. Source workbooks are not bundled.

## Limitations and next steps
Country-level data report ranks rather than U.S. viewing counts. Title matching can conflate or miss similar titles. Global viewing hours and Most Popular status are context, not U.S. promotional outcomes. A series of chart comebacks cannot establish what caused renewed attention. The equal-weight score is judgment-based, not a machine-learning model. No promotional test was executed; any future evaluation should use a comparable control or suitable experimental design and predefined success measures.

## Portfolio notes
Adapted from graduate coursework. The notebook has portable input paths and retains its original saved outputs. The original presentation is preserved. The duplicate notebook-export PDF and large video are not included; the complete analysis is visible in the notebook. The revised notebook was syntax-checked, not rerun on the absent historical workbooks.
