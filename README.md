# Titanic Survival Analysis (Python, Pandas & Seaborn)

End-to-end exploratory data analysis, feature engineering, and standalone visualizations on the Titanic dataset (891 rows, 16 columns after processing, 0 remaining missing values).

## Workflow & Transformations
- **Cleaning & Imputation:** Renamed `SibSp` and `Parch`, imputed `Embarked` (mode) and `Age` (median), added `Age_missing`, and created `Has_Cabin`.
- **Feature Engineering:** Calculated `Family_Size` (`Siblings/Spouses aboard + Parents/Children aboard + 1`), `Is_Alone`, and `Age_Group` (`pd.cut`).
- **Visualizations (Seaborn):**
  1. Survival rate by `Sex` (lollipop chart with bold labels and thicker stems)
  2. Survival rate by `Sex × Pclass` (heatmap)
  3. Survival rate by `Age_Group` (horizontal bar chart)
  4. Survival rate across `Family_Size` (line chart with markers)
  5. Age distribution by travel status & survival (jittered strip plot)
  6. Passenger count & survival by `Has_Cabin` (grouped count plot)

## Key Findings
- **Overall survival:** 38.38%
- **Sex × Class:** 96.81% (1st-class female) down to 13.54% (3rd-class male)
- **Age groups:** Highest in `Child (0-12)` (57.97%), lowest in `Senior (60+)` (22.73%)
- **Travel status:** Traveling with family outperformed traveling solo

## Repository Structure
- `titanic_analysis.py` (or `.ipynb`) — Cleaning, KPIs, and plotting script
- `Titanic-Cleaned.csv` — Optional exported cleaned dataset
- `charts/` — Saved PNG visualizations
