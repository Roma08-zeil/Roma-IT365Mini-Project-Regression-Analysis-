README - ROMA Regression Mini Project (IT365 - G8)
==================================================
Generative AI Use, Study Behavior, Learning Confidence & Midterm Performance
Author  : Roma, [First Name] [MI]
Seed    : Workstation number 13
Sample  : 30 students drawn from 305 (pandas .sample(n=30, random_state=13))
Source  : Survey on Generative AI Use, Learning Confidence, & Academic Performance
          (collected November 6 - 18, 2026), file record_data.xlsx, sheet "data"

RESEARCH QUESTION
Are students' generative-AI study habits and confidence levels linearly
associated with their midterm exam performance?   (Y = midterm)

FILES IN THIS FOLDER
  Roma_LinearRegression.ipynb  Completed notebook, Parts A-H (runs top to bottom)
  Roma_Dataset.csv             Cleaned sample + encoded columns (30 rows x 23 cols)
  Roma_Dataset.xlsx            Same data as a formatted workbook with live formulas
                               (sheets: Cover, Roma_Dataset, Summary, Models)
  README.txt                   This file
  record_data.xlsx             Original dataset (needed to re-run Part A; not modified)

HOW TO RE-RUN
  1. Put record_data.xlsx in the same folder as the notebook.
  2. Open Roma_LinearRegression.ipynb and choose Kernel > Restart & Run All.
  3. Requires: pandas, numpy, matplotlib, seaborn, scipy, statsmodels, scikit-learn.
  The seed (13) is set once in Part A and reused for the 5-fold cross-validation.

COLUMNS ADDED TO THE ORIGINAL 19
  purpose_solve, purpose_summarize, purpose_understand
        Dummy (0/1) variables for ai_purpose. Reference group = practice.
  confidence
        Mean of conf_concepts, conf_solve, conf_assess (Cronbach's alpha = 0.850).
  Original columns are described in the data dictionary of the source README
  (frequency codes: 1 = Never ... 5 = Very often).

WHAT WAS DONE
  A  Reproducible personal sample (seed 13)
  B  Verified Likert encoding, dummy-coded ai_purpose, built confidence score,
     cleaned/validated data (0 rows removed, 30 kept)
  C  Descriptives, distributions, Pearson/Spearman correlations, scatterplots
  D  Simple regressions: Model 1 (ai_freq_n) and Model 2 (prelim)
  E  Multiple regressions: Models 3, 4 and 5 (+ VIF, standardized coefficients)
  F  Residual plots, Shapiro-Wilk, Breusch-Pagan, Durbin-Watson, Cook's distance
  G  5-fold cross-validation and a prediction with a 95% prediction interval
  H  Conclusion, limitations, cleaned dataset export

KEY RESULTS (n = 30)
  Model 1  midterm = 73.65 - 2.38*ai_freq_n   R2 = 0.009, p = 0.617 (not significant)
  Model 2  midterm = 15.41 + 0.665*prelim     R2 = 0.336, p = 0.0008
  Model 4 (preferred multiple model)
           midterm = -33.72 - 1.62*ai_freq_n + 4.27*ai_verify_n + 2.15*try_first_n
                     + 7.19*confidence + 0.364*prelim
           R2 = 0.484, adjusted R2 = 0.376, F-test p = 0.005, RMSE = 13.6
           Only confidence is significant at 0.05 (p = 0.034).
  5-fold CV: RMSE about 17.4 and negative CV R2 -> weak predictive performance.
  Diagnostics: residuals look normal and VIFs are below 1.6, but Breusch-Pagan
  (p = 0.018) suggests unequal variance and four influential students change
  the coefficients noticeably.

INTERPRETATION IN ONE LINE
  In this sample, how often students used AI was not linearly associated with
  their midterm score; prior performance (prelim) and confidence were.
  These are associations, not causal effects.

NOTES AND LIMITATIONS
  - Small sample (n = 30), self-reported survey data, one subject and semester.
  - Ordinal 1-5 codes are treated as numeric in the regressions.
  - grade is excluded as a predictor because it already contains the exam scores.
  - Different workstation numbers give different samples and slightly
    different results from the same original dataset.
