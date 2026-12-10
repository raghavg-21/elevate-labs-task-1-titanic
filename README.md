# Titanic data cleaning and preprocessing

Elevate Labs AI & ML Internship, Task 1. This notebook prepares passenger records for analysis using pandas and Matplotlib.

## Cleaning decisions

- **Missing values.** Filled 177 missing ages with the median of 28 and two missing boarding ports with Southampton, the most frequent port. Dropped the cabin column because 687 of 891 records were missing it.
- **Categorical encoding.** Encoded boarding ports as three indicator columns and recorded sex as male = 1 and female = 0.
- **Scaling.** Used min–max normalization for age and fare and retained the original measurements alongside the scaled values. The scaling range comes from the data before outlier removal.
- **Fare outliers.** Used a boxplot and the 1.5 × IQR rule. The upper fare cutoff was 65.63440. Excluding 116 fares above that cutoff left 775 of 891 passenger records. Some high fares may represent genuine tickets.

## Files and use

Open `task_1.ipynb` in a Python notebook environment with pandas and Matplotlib. Keep `titanic.csv` beside the notebook and run the cells in order. The notebook writes the result to `titanic_cleaned.csv`.

The assignment references the [Titanic dataset on Kaggle](https://www.kaggle.com/datasets/yasserh/titanic-dataset). A matching [public Titanic CSV](https://github.com/datasciencedojo/datasets/blob/master/titanic.csv) is also available.
