# Exploratory Data Analysis (EDA) — Titanic Dataset

This repository contains an exploratory data analysis performed on the Titanic dataset (file: `Titanic-Dataset.csv`) using Pandas and Matplotlib. All plots produced by the notebook are saved to the `eda_plots/` folder and are embedded/referenced below with brief explanations.

---

## Summary (key outputs)

- Dataset file: `Titanic-Dataset.csv`
- Shape: **891 rows × 12 columns**
- Columns: `PassengerId`, `Survived`, `Pclass`, `Name`, `Sex`, `Age`, `SibSp`, `Parch`, `Ticket`, `Fare`, `Cabin`, `Embarked`

Data types & non-null counts (from the notebook run):

- `PassengerId`: 891 non-null (int)
- `Survived`: 891 non-null (int)
- `Pclass`: 891 non-null (int)
- `Name`: 891 non-null (object)
- `Sex`: 891 non-null (object)
- `Age`: 714 non-null (float) — 177 missing values
- `SibSp`: 891 non-null (int)
- `Parch`: 891 non-null (int)
- `Ticket`: 891 non-null (object)
- `Fare`: 891 non-null (float)
- `Cabin`: 204 non-null (object) — 687 missing values
- `Embarked`: 889 non-null (object) — 2 missing values

Missing values report (top entries):

- `Cabin`: 687 missing
- `Age`: 177 missing
- `Embarked`: 2 missing

Key numeric columns analyzed: `PassengerId`, `Survived`, `Pclass`, `Age`, `SibSp`, `Parch`, `Fare`.

---

## Key derived outputs (from the notebook)

- Survival rate by Sex:
  - female: **0.7420**
  - male: **0.1889**

- Survival rate by Pclass:
  - 1st class: **0.6296**
  - 2nd class: **0.4728**
  - 3rd class: **0.2424**

- Survival rate by age groups (bins used: 0–12, 12–20, 20–40, 40–60, 60+):
  - (0, 12]: **0.5797**
  - (12, 20]: **0.3818**
  - (20, 40]: **0.3974**
  - (40, 60]: **0.3906**
  - (60, 120]: **0.2273**

- Top 10 highest fares (PassengerId, Name, Fare):

  1. 259 — Ward, Miss. Anna — 512.3292
  2. 738 — Lesurer, Mr. Gustave J — 512.3292
  3. 680 — Cardeza, Mr. Thomas Drake Martinez — 512.3292
  4. 89  — Fortune, Miss. Mabel Helen — 263.0000
  5. 28  — Fortune, Mr. Charles Alexander — 263.0000
  6. 342 — Fortune, Miss. Alice Elizabeth — 263.0000
  7. 439 — Fortune, Mr. Mark — 263.0000
  8. 312 — Ryerson, Miss. Emily Borie — 262.3750
  9. 743 — Ryerson, Miss. Susan Parker "Suzette" — 262.3750
 10. 119 — Baxter, Mr. Quigg Edmond — 247.5208

- Key inferences printed by the notebook:
  1. Female passengers had a much higher chance of survival.
  2. Passengers in 1st Class had significantly better survival rates.
  3. Age contains missing values and needs imputation for modeling.
  4. Fare has extreme right-tail outliers.
  5. No severe multicollinearity detected among numeric features.

---

## Plots (images saved in `eda_plots/`)

Note: open these images from the `eda_plots/` folder or view them in any Markdown preview that supports local image paths.

### Histograms

- `eda_plots/hist_PassengerId.png`
  - Explanation: Passenger IDs are uniformly distributed (they are identifiers). Histogram primarily confirms even spacing of IDs across the dataset and is not meaningful for modeling.

- `eda_plots/hist_Survived.png`
  - Explanation: Binary distribution showing the count of survivors (1) vs non-survivors (0). There are more non-survivors than survivors in this dataset.

- `eda_plots/hist_Pclass.png`
  - Explanation: Counts by passenger class (1, 2, 3). Third class (3) is the largest group in the dataset.

- `eda_plots/hist_Age.png`
  - Explanation: Age distribution is approximately right-skewed with most passengers between ~20–40 years. There is a noticeable group of children (0–12) and a long tail of older passengers.

- `eda_plots/hist_SibSp.png`
  - Explanation: Most passengers have 0 or 1 siblings/spouses aboard. Higher values are rare.

- `eda_plots/hist_Parch.png`
  - Explanation: Most passengers have 0 parents/children aboard. Small counts for 1–2, and very few for larger values.

- `eda_plots/hist_Fare.png`
  - Explanation: Fare distribution is heavily right-skewed: many passengers paid low fares while a small number paid very high fares (outliers beyond 200–500).

### Boxplots

- `eda_plots/box_PassengerId.png`
  - Explanation: Boxplot of an identifier column; not meaningful for statistics beyond showing the ID range.

- `eda_plots/box_Survived.png`
  - Explanation: Binary variable boxplot — not informative for spread but included for completeness.

- `eda_plots/box_Pclass.png`
  - Explanation: Shows the spread of class codes (discrete categories); no continuous spread expected.

- `eda_plots/box_Age.png`
  - Explanation: Median age around late-20s/early-30s. There are several outliers at high ages (60+), visible as individual points.

- `eda_plots/box_SibSp.png`
  - Explanation: Shows that the majority are at 0 siblings/spouses; several high-value outliers (3,4,8) are visible.

- `eda_plots/box_Parch.png`
  - Explanation: Majority at 0; a sequence of outliers for higher counts of parents/children aboard.

- `eda_plots/box_Fare.png`
  - Explanation: Clear right-skew and many outliers at high fare values (including the ~512 fares). This confirms the heavy-tail seen in the Fare histogram.

### Pairwise (Scatter) matrix

- `eda_plots/scatter_matrix.png`
  - Explanation: Pairwise plots of `Age`, `Fare`, `SibSp`, `Parch` with marginal histograms. Observations:
    - `Fare` vs `Age` does not show a strong linear relationship; very high fares cluster across ages.
    - `SibSp` and `Parch` are discrete, low-valued features with many zeros.
    - No obvious strong multicollinearity among these numeric features.

### Correlation heatmap

- `eda_plots/correlation_matrix.png`
  - Explanation: A visual summary of Pearson correlations among numeric features.
    - `Fare` shows a positive correlation with `Survived` (moderate).
    - `Pclass` shows a negative correlation with `Survived` (higher class number = lower class; lower survival in 3rd class).
    - `SibSp` and `Parch` are positively correlated with each other (expected: family-related counts).

---

## How to reproduce

Requirements (used in the notebook):

- Python 3.8+ (the notebook kernel used Python 3.12 in this environment)
- pandas
- numpy
- matplotlib

To regenerate the outputs and plots:

1. Open `Exploratory_Data_Analysis_(EDA).ipynb` in Jupyter (or VS Code notebook) and run the cells. The plotting cell saves images into the `eda_plots/` folder.

2. Alternatively, from PowerShell you can run the notebook (if you have `nbconvert`/`papermill`) or run the equivalent script that loads `Titanic-Dataset.csv` and executes the plotting lines. Example (when adapted to a .py script):

```powershell
# Run the notebook interactively or run a script that saves images
# Example: open VS Code, open the notebook and run the cell.
```

---

## Files

- `Exploratory_Data_Analysis_(EDA).ipynb` — notebook that created these outputs and images
- `Titanic-Dataset.csv` — dataset used
- `eda_plots/` — folder containing generated images (see list below)

List of generated plot files (in `eda_plots/`):

- `hist_PassengerId.png`
- `hist_Survived.png`
- `hist_Pclass.png`
- `hist_Age.png`
- `hist_SibSp.png`
- `hist_Parch.png`
- `hist_Fare.png`
- `box_PassengerId.png`
- `box_Survived.png`
- `box_Pclass.png`
- `box_Age.png`
- `box_SibSp.png`
- `box_Parch.png`
- `box_Fare.png`
- `scatter_matrix.png`
- `correlation_matrix.png`

---

## Notes & next steps

- For modeling, consider imputing `Age` (177 missing) and encoding `Cabin`/`Embarked` (or dropping `Cabin` if too sparse).
- Consider transforming `Fare` (log transform) to reduce skew and limit the effect of outliers.
- Add additional visualizations (survival by Sex × Pclass, survival by Embarked, etc.) for deeper insights.

---


