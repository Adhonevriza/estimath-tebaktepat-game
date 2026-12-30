# EstiMath — TebakTepat!

An interactive Python number-guessing game built during **Statistical Computing (*Komputasi Statistika*)** coursework exploration. Inspired by NumPy random sampling originally practiced for Bootstrap resampling, the game lets players choose custom integer bounds, displays exact discrete uniform win probabilities, scores each guess by normalized proximity, and generates a styled `pandas` recap table at the end of a session.

## Key Concepts Demonstrated

- **Discrete Uniform Sampling:** Uses `np.random.default_rng().integers()` to sample a random integer uniformly across user-defined bounds `[a, b]` without allocating large intermediate lists.
- **Theoretical Probability:** Displays the exact single-round probability of guessing correctly:
  $$P(\text{exact match}) = \frac{1}{b - a + 1} \times 100\%$$
- **Proximity Accuracy Metric:** Scores how close each guess $\hat{y}$ is to the sampled integer $y$ across range width $(b - a)$:
  $$\text{Accuracy} = \left(1 - \frac{|y - \hat{y}|}{b - a}\right) \times 100\%$$
- **Input Safety & Clean Refactoring:** Uses dedicated helpers (`input_int`, `input_ya_tidak`, `input_tebakan`) with `try/except ValueError` checks, strict range validation (`a <= guess <= b`), and no `eval()` calls.
- **Gameplay Reporting:** Summarizes all rounds in a styled `pandas` DataFrame with green row highlights for exact matches and displays the session's mean accuracy.

## Repository Contents

| File | Description |
| :--- | :--- |
| `estimath_tebaktepat.ipynb` | Refactored Python notebook containing the full interactive game logic and styled HTML recap table. |

## How to Run

1. Open `estimath_tebaktepat.ipynb` in **Jupyter Notebook**, **JupyterLab**, or **Google Colab**.
2. Make sure `numpy` and `pandas` are installed:
   ```bash
   pip install numpy pandas
   ```
3. Run the notebook cell and follow the interactive prompts in the output pane.

## Future Improvements

- Add a persistent leaderboard saved to CSV or JSON.
- Track win streaks and cumulative expected vs. actual exact matches across sessions.
- Build a lightweight web UI (e.g., Streamlit or Gradio) for browser play without running a notebook.

## Author

**Evriza Ramadhan Maulana**  
Statistics Undergraduate, Institut Teknologi Sepuluh Nopember (ITS)  
[GitHub](https://github.com/Adhonevriza) · [LinkedIn](https://www.linkedin.com/in/evriza-ramadhan-maulana)
