# Module 05: Data Science Mini Project — Titanic Passenger Analysis

End-to-end exploratory data analysis (EDA) on a real-world public dataset (**RMS Titanic**, 891 passengers) for the Data Science Internship at **Codomax Digital Solutions**.

![Titanic EDA Summary](module5_linkedin_card.png)

## Project Overview
- **Dataset:** Titanic passenger manifest loaded from Seaborn's public dataset repository (mirroring Kaggle's classic Titanic dataset).
- **Data Cleaning:**
  - Imputed missing `age` values using the median age within each ticket class and sex group.
  - Imputed missing boarding ports (`embarked` / `embark_town`) with the most common port.
  - Converted `deck` from categorical to text and filled missing cabin letters as `"Unknown"`.
  - Kept identical feature rows rather than calling `drop_duplicates()`, since this public copy has no `Passenger_ID` column.
- **Feature Engineering:** Added `family_size`, `travel_group` (Solo / Small 2–4 / Large 5+), and `age_group` bands.
- **Visualizations:** Built a 6-panel notebook overview (`titanic_eda_overview.png`) and a LinkedIn summary graphic (`module5_linkedin_card.png`) covering ticket class, sex × class heatmap, age distribution, age groups, family size, and boarding port.

## Files Included
- `Module5_Titanic_Data_Science_Mini_Project.ipynb` — Complete notebook with code, tables, and charts.
- `titanic_raw.csv` — Unmodified source dataset exported directly in Colab.
- `titanic_cleaned.csv` — Cleaned dataset with helper columns.
- `titanic_eda_overview.png` — 6-panel exploratory chart grid.
- `module5_linkedin_card.png` — Dark summary dashboard card.

## Tools Used
Python 3 · Pandas · NumPy · Matplotlib · Seaborn · Google Colab
