<<<<<<< HEAD

# ACME Solar Production Prediction

## Overview
This project predicts solar energy production for the **ACME power station** using time-series modeling and advanced machine learning techniques.  
It aims to forecast solar output over long future horizons using environmental and exogenous signals without data leakage, ensuring realistic performance for production planning and optimization.

```
Project Structure
solar-production_prediction_acme/
├── data/ # Raw and processed datasets 
├── notebook/ # Jupyter notebook for EDA and modeling
├── results/ # prediction outputs
├── requirements.txt # Dependencies
└── README.md # Project documentation
```
---

## Workflow Summary

### 1. Data Integration
- Merged all station datasets on the `date` field into a unified time-series dataset.  
- Combined ACME outputs with weather features and external indicators for modeling.

### 2. Data Cleaning
- Imputed missing values with **training-period medians** to prevent future leakage.  
- Winsorized outliers using monthly **1st/99th percentile thresholds** to reduce extreme spikes.

### 3. Exploratory Analysis
- Conducted EDA to visualize temporal patterns (daily/seasonal cycles).  
- Plotted **ACF** up to 365 lags to detect yearly cyclic dependencies.  
- Built correlation heatmaps to examine relationships across stations/features.

### 4. Feature Selection & Reduction
- Removed redundant or highly correlated features.  
- Applied **PCA** on remaining station data — kept **PC1 and PC2** as main drivers of variance.

### 5. Feature Engineering
- Extracted date components (Year, Month, Day, Weekday, etc.).  
- Created **cyclical encodings** (sine/cosine) for time-based features to preserve continuity.

### 6. Train/Validation/Test Split
- Chronological split:  
  - Train: 1994–2005  
  - Validation: 2006–2007  
  - Test: 2008–2012  
- Maintained time order to avoid leakage and simulate real forecasting.

### 7. Scaling
- Standardized numerical features with **z-score normalization**.  
- Fitted scaler on training set only.

---

## Models Tested

| Model | Type | Purpose | Notes |
|-------|------|----------|-------|
| Linear Regression | Baseline | Benchmark for linear relationships | Simple & interpretable |
| Ridge/Lasso | Regularized Linear | Handle multicollinearity | α tuned via CV |
| Random Forest | Ensemble Trees | Non-linear interactions | 200 trees |
| XGBoost | Boosted Trees | Sequential error correction | Learning rate ≈ 0.05 |
| LightGBM | Gradient Boosting | Best performing model | Early stopping, subsample=0.8 |


## Model Evaluation
- **Metric:** Mean Absolute Error (MAE)  
- **Best Model:** LightGBM  
  - Outperformed others with lowest MAE  
  - Captured non-linear thresholds (e.g., humidity, irradiance)

**Key takeaways:
- PCA and weather drivers (VINI, PCs) provide strong predictive signal.  
- Chronological split and train-only preprocessing prevent leakage.  
- XGBoost achieves optimal bias-variance balance.


## Final Training & Prediction
- Refit **XGBoost** on Train + Validation data using best hyperparameters.  
- Predicted **ACME output** for 2008–2012 test years.  

## Future Improvements
- Integrate lag-based features with recursive strategies.  
- Compare with deep learning models (LSTM, Temporal Fusion Transformer).



## Tech Stack
- **Language:** Python  
- **Libraries:** pandas, numpy, scikit-learn, xgboost, lightgbm, matplotlib, seaborn  
- **Tools:** Jupyter Notebook, Git



## Author

Hildana Kebede
Hildana.kebede@student.ie.edu
https://www.linkedin.com/in/hildana-kebede/

=======
# Solar_Production_Prediction_ACME
>>>>>>> c34995b268a4ae1fddc3bc9bc05ff89167eeba07
