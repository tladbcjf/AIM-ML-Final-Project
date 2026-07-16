# Technical Presentation: Marketing Campaign Prediction

## Slide 1: Project Overview
- Objective: Predict customer response to marketing campaigns.
- Dataset: 2240 records with 29 features covering demographics and purchase history.

## Slide 2: Problem Framing & Metrics
- Task: Binary Classification.
- Primary Metric: AUC-ROC (handling imbalance).
- Secondary Metrics: F1-Score, Accuracy.

## Slide 3: Data Preprocessing
- Imputation: Median income for missing values.
- Feature Engineering: 'Age', 'Total_Mnt', 'Children', 'Enrollment_Days'.
- Data Cleaning: Handling categorical variables via One-Hot Encoding.

## Slide 3.5: Exploratory Data Analysis (EDA)
- Key distributions and relationships examined:
    - **Target Variable (Response) Distribution:** Revealed class imbalance.
    - **Income vs Response:** Higher income correlated with higher response rates.
    - **Total Spending vs Response:** Responders spent significantly more.
    - **Age Distribution by Response:** Showed varied response across age groups.
- Visualizations:
    - ![EDA Charts](eda_charts.png)

## Slide 4: Dimensionality Reduction (PCA)
- PCA performed to visualize class separation.
- Observations: Some overlap exists, but clear clusters of high-spenders are visible.
- Visualization:
    - ![PCA Plot](pca_plot.png)

## Slide 5: Model Selection & Training
- Models Tested: Random Forest, XGBoost.
- Training Strategy: Stratified split (80/20).

## Slide 6: Performance Comparison
- Random Forest: AUC 0.88, F1 0.51.
- XGBoost: AUC 0.89, F1 0.56.
- Choice: XGBoost selected for superior F1 performance.

## Slide 7: Feature Importance (SHAP)
- Top Drivers: Recency, Total Spending, and Enrollment duration.
- SHAP values provide global and local transparency.
- Visualization:
    - ![SHAP Plot](shap_plot.png)

## Slide 8: Fairness & Bias Audit
- Demographic Parity: Higher prediction rates in High Income groups (14% vs 7%).
- Audit conducted on Age and Income groups.

## Slide 9: Conclusion
- XGBoost provides a robust baseline.
- Future work: Hyperparameter tuning and collecting more data on low-income responders.