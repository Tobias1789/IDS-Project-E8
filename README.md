# E8 – Lichess Chess Games Analysis
Authors: Tobias Välja, Tristan Paas

## Motivation and goal

Chess outcomes depend on player skill, opening choices and the moves played in the game.
We use Lichess game data to answer two questions:

1. **Prediction.** How well can we predict the result of a game (white win, draw or black win) from
   early-game information: the players' ratings, the chosen opening and the board position after the
   first moves? Which of these is the strongest predictor?
2. **Openings.** How popular are the most common openings, and how often does white win with them,
   across different rating tiers?

# Repository Structure
Chess_predictor.ipynb - The full analysis: data cleaning, board features, models, evaluation and all poster figures.

E8_poster.pdf – Project poster

games.csv – Lichess chess games dataset used in the project.

IDS2026_HW10_checkpoint.ipynb – CRISP-DM workflow covering data preparation, modeling, evaluation, and poster figures.

README.md – Project overview, structure, and reproduction instructions.
## How to reproduce

**Requirements:** Python 3.9+ and the following packages: pandas, numpy, scikit-learn, matplotlib, seaborn, python-chess, jupyter.

**Steps**
1. Clone the repository and enter the folder:
   ```
   git clone https://github.com/Tobias1789/IDS-Project-E8
   cd IDS-Project-E8
   ```
2. Install the packages:
   ```
   pip install pandas numpy scikit-learn matplotlib seaborn python-chess jupyter
   ```
3. Check that `games.csv` is in the same folder as the notebook. The notebook
   reads it with a relative path (`pd.read_csv("games.csv")`). If it is missing,
   download it from https://www.kaggle.com/datasets/datasnaek/chess.
4. Start Jupyter (`jupyter notebook`), open `Chess_predictor.ipynb` and choose
   **Kernel > Restart & Run All**.
