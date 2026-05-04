# California Housing Model Comparison

## Feature Engineering, Model Optimization & Performance Comparison

This project improves a house price prediction system by applying feature scaling, training multiple regression models, and comparing their performance to select the best model.


## Objective

* Apply proper data preprocessing (feature scaling)
* Train multiple machine learning models
* Compare performance using RMSE and R²
* Select the best-performing model


## Dataset

California Housing Dataset (scikit-learn)

**Target:** HousePrice (Median House Value)

**Features:**

* MedInc, HouseAge, AveRooms, AveBedrms
* Population, AveOccup, Latitude, Longitude


## Preprocessing

* Feature Scaling using **StandardScaler**
* Train/Test Split: **80/20**, `random_state=42`


## Models Used

* Linear Regression
* Ridge Regression
* Decision Tree Regressor (max_depth=5)


## Evaluation Metrics

* **RMSE (Root Mean Squared Error)**
* **R² Score**


## Results

| Model             | RMSE       | R²         |
| ----------------- | ---------- | ---------- |
| Linear Regression | 0.7455     | 0.5757     |
| Ridge Regression  | 0.7455     | 0.5758     |
| Decision Tree     | **0.7242** | **0.5997** |


## Best Model

**Decision Tree Regressor** performed best with lowest RMSE and highest R².


## Visualization

Actual vs Predicted scatter plot shows moderate alignment, indicating decent performance.


## Files Included

* AI_ML_Task2_Model_Comparison.ipynb
* Task2_Model_Comparison_Report.pdf
* README.md


## Future Improvements

* Random Forest, XGBoost
* Hyperparameter tuning
* Cross-validation
* Feature engineering enhancements


## Author

Rohan
AI/ML Task 2 Project
