# E8 – Lichess Chess Games Analysis
Authors: Tobias Välja, Tristan Paas

# Motivation and Goal
Chess outcomes depend on player skill, opening choices, and moves played throughout the game. Our goal is to explore Lichess game data to build a machine learning model to estimate game outcome probabilities (white win, draw, black win) from early-game information such as ratings, openings, and opening moves.

# Repository Structure
games.csv – Lichess chess games dataset used in the project.

IDS2026_HW10.ipynb – CRISP-DM workflow covering data preparation, modeling, evaluation, and poster figures.

README.md – Project overview, structure, and reproduction instructions.

## How to reproduce

**Requirements:** Python 3.9+.

**Steps**
1. Clone the repository and enter the folder:
   `git clone https://github.com/Tobias1789/IDS-Project-E8`
   `cd IDS-Project-E8`
2. Check that `games.csv` is in the same folder as the notebook. The notebook
   reads it with a relative path (`pd.read_csv("games.csv")`). If it is missing,
   download it from https://www.kaggle.com/datasets/datasnaek/chess.
3. Start Jupyter (`jupyter notebook`), open `IDS2026_HW10.ipynb` and choose
   **Kernel > Restart & Run All**. 

**What the notebook does, in order**
1. Cleans the raw data and builds the `prepared` table (Section 1).
2. Splits it 80/20 into train and test sets (`random_state=1`, stratified by outcome).
3. Fits the baseline, the Random Forest and the logistic regression (Section 2).
4. Compares them on the test set and draws the figures (Sections 3 and 4).

**How to check you got the same result**
- `prepared.shape` should be (18814, 10).
- Baseline test RMSE should be about 0.425.
- Because all random steps use a fixed `random_state`, the split and the
  Random Forest results should match ours (small differences are possible with
  other library versions).
