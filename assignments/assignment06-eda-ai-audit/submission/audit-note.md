# Table 1 Audit Note

## Cohort

Intended cohort is adults age 20-80 inclusive. However, the code filters for age 20-80, exclusive.

## Missingness

They don't check for missingness in specific variables and instead remove all rows with NA values, which excludes rows with data missing for variables we are not interested in.

## Planted Issues

| Issue | Category | Why it matters | Corrected approach |
|---|---|---|---|
| Analysis cohort doesn't filter for ages 20-80 inlcusive, despite the prose saying so.  | Correctness | Incorrect data filtering misrepresents the data. | filter should use `Age >= 20, Age <= 80` instead |
| The first path to load the csv is not relative and has backups to load whichever one works first. | Reproducibility | The path doesn't exist in a fresh codespace and the different paths could lead to different versions of the csv being loaded. | Use a single path relative to the project. |
| Overclaims a causal relationship between income and BMI.   | Interpretation | A descriptive summary cannot support a causal claim.| State that the comparison is purely descriptive and cannot establish a cause or population level effect. |
| The note above the code that reads in the file says it was downloaded from NHANES last week. | Stewardship | The data comes from a processed classroom dataset not raw NHANES data. It gives false data source. | State that the file is a local prepared classroom dataset, where it came from, and/or who made it.|
|Tabel-1 style summary code displays variance (`var`) instead of the SD like it says it does.  | Correctness | The standard deviation for the data looks way too high.| use `sd` in place of `var` in the code |

## AI-Use Check

AI was not used.
