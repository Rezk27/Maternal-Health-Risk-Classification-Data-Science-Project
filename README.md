# Maternal Health Risk: When 55 % Duplicates Fake a Good Model

Classifying pregnancy risk (low, mid, high) from routine clinical measurements, and showing why published accuracies of 96–100 % on this dataset are not trustworthy.

**Course project, Data Science module, FH Aachen (summer semester 2026). Grade: 1.0**

## Key finding
562 of the 1,014 records (55 %) are exact duplicates. If they are kept, copies of 78 % of the test rows also appear in the training data, and accuracy rises from **0.65 to 0.84** without the model learning anything new. This leakage is the likely reason published studies report 96–100 % accuracy on this dataset.

| Setup | Test accuracy |
|---|---|
| Duplicates removed (honest evaluation) | 0.65 |
| Duplicates kept (leakage) | 0.84 |
| Published results on this dataset | 0.96–1.00 |

Final model: decision tree with balanced class weights, **macro-F1 0.60** on the held-out test set.

## Approach
1. **Exploratory data analysis:** descriptive statistics, boxplots with the 1.5×IQR rule, histograms, correlations, each step with written conclusions
2. **Data cleaning:** duplicate decision, removal of impossible values (heart rate 7 bpm), BodyTemp converted from °F to °C
3. **Modelling:** stratified train/test split, 5-fold cross-validation, logistic regression vs. decision tree vs. random forest, compared on macro-F1 because the classes are imbalanced
4. **Extra experiment:** `class_weight='balanced'` vs. unweighted models

## Repository structure
```
├── notebooks/maternal_health_risk_analysis.ipynb   full analysis with outputs
├── data/maternal_health_risk.csv                   dataset (UCI)
├── reports/report.pdf                              written report
├── reports/presentation.pdf                        presentation slides
├── requirements.txt
└── LICENSE
```

## How to run
```bash
git clone https://github.com/Rezk27/Maternal-Health-Risk-Classification-Data-Science-Project.git
cd Maternal-Health-Risk-Classification-Data-Science-Project
pip install -r requirements.txt
jupyter notebook notebooks/maternal_health_risk_analysis.ipynb
```

## Data
Maternal Health Risk dataset, [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/863/maternal+health+risk): 1,014 records, 6 features (Age, SystolicBP, DiastolicBP, BS, BodyTemp, HeartRate) and a 3-class target (RiskLevel). The dataset is the authors' work and is used here under its UCI license.

## Author
Mostafa Rezk · B.Eng. Medical Engineering, FH Aachen · [LinkedIn](https://www.linkedin.com/in/mostafa-rezk-7214a7341/)

Code licensed under MIT.
