# Regression Analysis on Real-World Datasets

Final project for the Data Analysis course at Istanbul Kültür University (Fall 2026).
It applies linear and logistic regression to two public datasets, from data cleaning to model evaluation.

| | Linear regression | Logistic regression |
|---|---|---|
| **Goal** | Predict concrete strength | Classify raisins as Kecimen or Besni |
| **Data** | 1,030 records, 8 variables | 900 records, 7 variables |
| **Test result** | R² 0.76, mean error 6.45 MPa | 91.1% accuracy, ROC-AUC 0.95 |
| **Notebook** | [01_linear_regression.ipynb](01_linear_regression.ipynb) | [02_logistic_regression.ipynb](02_logistic_regression.ipynb) |

## What I did
1. **Data cleaning:** checked missing values and outliers, and removed 25 duplicate concrete records.
2. **Exploratory data analysis:** summary statistics, histograms, box plots and correlation heatmaps.
3. **Modeling:** trained on 80% of the data and tested on the remaining 20%.
4. **Checking and improving:** tested the model assumptions and adjusted the variables where needed.

## Results
**Concrete strength.** Strength does not rise in a straight line with age, so I used the logarithm of age. Test R² rose from 0.58 to 0.80. I then removed the slag variable because it overlapped strongly with other ingredients. This lowered R² to 0.76 but made the coefficients easier to interpret.

![Actual and predicted concrete strength](images/concrete_actual_vs_predicted.png)

**Raisin types.** The final model uses area, eccentricity and extent. It classified 164 of 180 test raisins correctly.

![Confusion matrix for raisin types](images/raisin_confusion_matrix.png)

## Limitations
- The spread of the concrete model's errors still changes with the predicted value, and a few predictions are negative, which is not physically possible.
- The raisin model is sensitive to some influential records.

## Run it
```
pip install -r requirements.txt
jupyter notebook
```
Keep the two Excel files in the same folder as the notebooks. Notebook comments and labels are in Turkish. The full report is in [report_tr.pdf](report_tr.pdf) (Turkish).

## Data sources
- Yeh, I. C. (1998). [Concrete Compressive Strength](https://doi.org/10.24432/C5PK67). UCI Machine Learning Repository.
- Çınar, İ., Koklu, M. and Taşdemir, Ş. [Raisin](https://doi.org/10.24432/C5660T). UCI Machine Learning Repository.
