# Mathematical Modeling and Prediction of Student Academic Performance Using the Least Squares Method

BSIT 400 group project.

**Group members:** Shishir Sharma, Prasun Rimal, Saksham Smith Sunar

## Overview
We estimate a student's `Exam_Score` with a multiple linear regression equation whose coefficients are calculated with the **Least Squares Method**, implemented explicitly in NumPy by solving the normal equations:

```
β = (XᵀX)⁻¹ XᵀY   (solved as XᵀXβ = XᵀY)
```

The data is split 80% training / 20% testing (`random_state=42`). Coefficients and variable selection use the training data only; all reported errors are on the unseen test data.

## Dataset
[Student Performance Factors (Kaggle, lainguyn123)](https://www.kaggle.com/datasets/lainguyn123/student-performance-factors): 6,607 students, 20 columns. One record with `Exam_Score = 101` was removed (maximum assumed to be 100). We have not confirmed how the data was collected.
The CSV is **not included** in this repository. Download it from Kaggle and place it next to the notebook.

## Models
| | Model 1 | Model 2 |
|---|---|---|
| Inputs | 5 numerical (Hours_Studied, Attendance, Previous_Scores, Tutoring_Sessions, Physical_Activity) | Model 1 plus 11 categorical variables |
| Test MAE | 1.24 | 0.41 |
| Test RMSE (95% CI) | 2.04 (1.56 to 2.53) | 1.52 (0.76 to 2.14) |
| Test R² | 0.68 | 0.83 |
| Mean R² over 100 random splits | 0.60 | 0.74 |

Sleep_Hours was dropped (t-value −0.73; no change in cross-validation error). School_Type and Gender were dropped from Model 2 for the same reason. Model 2 had the lower RMSE in all 100 splits.

**Model 1 equation**
```
Exam_Score = 40.8919 + 0.2887·Hours_Studied + 0.1980·Attendance + 0.0486·Previous_Scores
             + 0.4871·Tutoring_Sessions + 0.1272·Physical_Activity
```
Model 2 coefficients are printed in the notebook.

## Limitations
- The equation shows association, not cause.
- Effects are assumed straight-line and additive.
- Categories are coded 0, 1, 2, which assumes equal steps between levels.
- A few very high scores are badly under-predicted.

## Repository layout
```
notebook/       BSIT400_Full_Model.ipynb  (all code, from data checks to prediction demo)
figures/        graphs used in the analysis
presentation/   slides (PDF)
docs/           speaking notes and likely questions
requirements.txt
```

## How to run
**Google Colab:** upload `notebook/BSIT400_Full_Model.ipynb` and the downloaded CSV, then choose Runtime → Run all.

**Locally:**
```
pip install -r requirements.txt
jupyter notebook notebook/BSIT400_Full_Model.ipynb
```
(place the CSV in the same folder as the notebook)

The last cell is a prediction demo: change the student's values and run it to get an estimated score.
