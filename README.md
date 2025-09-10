## Premier League Data Analysis and Prediction

### Overview
This project contains two components:

- Web scraping and data processing (Jupyter Notebook)
- Prediction and visualization (Python/Notebook)

---

## Web Scraping Notebook (`webscraping/webscraping.ipynb`)

### Purpose
Collect and process Premier League statistics from FBref.com for the 2023–2024 and 2024–2025 seasons.

### Key steps
- Import libraries (pandas)
- Data collection via `pandas.read_html` from FBref (standings and squad stats)
- Data processing:
	- Select key columns (Rank, Squad, Points, Wins, Draws, Losses, Goal Difference, Goals For, Goals Against, Expected Goals)
	- Process squad stats (# players, average age, possession %)
	- Merge standings with squad statistics across seasons
- Export processed data to CSV: `model/data/premier_league_standings_filtered.csv`

### Output
A consolidated dataset per team including:
- Current season performance metrics (Pts, W, D, L, GD, GF, GA, xG)
- 2024 squad characteristics (# players, age, possession %)
- 2025 projected squad characteristics

---

## Prediction & Visualization (`model/pl_next_winner.ipynb`)

### Purpose
Analyze the processed data to predict the next Premier League winner and produce supporting visuals.

### Key steps
- Load processed CSV data
- Filter for teams with complete 2025 data
- Compute year-over-year changes in squad characteristics

### Prediction model
- Linear Regression using factors such as:
	- Current Points (Pts)
	- Goal Difference (GD)
	- Expected Goals (xG)
	- 2025 Squad Age
	- 2025 Possession %
- Adds stochasticity to reflect prediction uncertainty

### Visualizations
- Current vs. predicted points comparison
- Key metrics for top teams (GD, Possession, xG)
- Squad age comparison (2024 vs. 2025)
- Predicted standings for next season

### Results (example)
- Identifies Liverpool as the predicted winner (given current data/assumptions)
- Includes comparisons of top contenders and a full predicted table

---

## How to Use
1. Open and run `webscraping/webscraping.ipynb` to scrape and process the latest data.
2. Open and run `model/pl_next_winner.ipynb` to train the model and generate predictions/plots.
3. Review the visualizations and tables for insights.

## Dependencies
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- Jupyter Notebook

## Data Source
All data is sourced from FBref: https://fbref.com/ (football statistics).

## Notes
The model is illustrative and based on historical metrics and projected squad characteristics. Actual outcomes are influenced by many unpredictable factors.

— Nabeel Shehu Murtala
