# Table 1 Audit Note

## Cohort

State the intended cohort and how it is implemented in code.

## Missingness

Name the variables checked for missingness before summarizing.

## Planted Issues

| Issue | Category | Why it matters | Corrected approach |
|---|---|---|---|
| Analysis cohort doesn't filter for ages 20-80 inlcusive, despite the prose saying so.  | Correctness | Incorrect data filtering misrepresents the data. | filter should use `Age >= 20, Age <= 80` instead |
|  | Reproducibility |  |  |
| Overclaims a causal relationship between income and BMI.   | Interpretation | A descriptive summary cannot support a causal claim.| State that the comparison is purely descriptive and cannot establish a cause or population level effect. |
|  | Stewardship |  |  |
|  | Correctness |  |  |

## AI-Use Check

State what AI helped with and how the output was verified.
