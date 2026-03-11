# NYC Taxi Tip Prediction Project

This project analyzes NYC Yellow Taxi trip data and builds machine learning models to predict taxi tip behavior.  
Both regression and classification models are used to understand tipping patterns and predict whether a passenger will leave a high tip.

## Dataset

The dataset used in this project comes from the NYC Taxi & Limousine Commission (TLC).

Files used:
- Yellow Taxi Trip Data (January 2024)
- Taxi Zone Lookup Table

The data is automatically downloaded when the notebook/script is executed.

## Project Workflow

### 1. Data Download
The dataset is downloaded directly from the NYC TLC public data repository and stored in:


### 2. Data Preprocessing
The following steps are applied:

- Remove rows with missing critical values
- Filter invalid trips (negative fares, zero distance, etc.)
- Remove trips where dropoff occurs before pickup
- Keep only credit card payments

### 3. Feature Engineering

New features created include:

- **trip_duration_minutes**
- **trip_speed_mph**
- **pickup_hour**
- **pickup_day_of_week**
- **is_weekend**
- **log_trip_distance**
- **fare_per_mile**
- **fare_per_minute**

### 4. Target Variables

Two prediction tasks were created:

Regression:
- **tip_amount**

Classification:
- **high_tip** (1 if tip > 20% of fare, otherwise 0)

### 5. Data Splitting

The dataset is split into:

- Training set (70%)
- Validation set (15%)
- Test set (15%)

Stratified sampling is used for the classification target.

### 6. Models Trained

Regression Models:
- Linear Regression
- Random Forest Regressor

Classification Models:
- Logistic Regression
- Random Forest Classifier
- Tuned ExtraTrees Classifier
- Feedforward Neural Network (PyTorch)

### 7. Hyperparameter Tuning

RandomizedSearchCV with 5-fold cross validation was used to tune the tree-based classification model.

### 8. Evaluation Metrics

Regression:
- MAE
- RMSE
- R²

Classification:
- Accuracy
- Precision
- Recall
- F1 Score
- AUC-ROC

Additional evaluation includes:
- ROC curve comparison
- Confusion matrix
- Feature importance analysis
- Residual analysis for regression

### 9. Key Findings

- Tree-based models performed best for predicting high tips.
- Important features include trip distance, fare amount, and trip duration.
- Neural networks performed reasonably well but did not outperform tree-based models for this tabular dataset.

## How to Run

1. Install dependencies


2. Run the notebook or Python script.

The dataset will download automatically and the models will train.

## Folder Structure

project/
│
├── data/
│ └── raw/
│
├── requirements.txt
├── README.md
└── Assignment2_COMP3610.ipynb


## Libraries Used

- pandas
- polars
- numpy
- scikit-learn
- matplotlib
- PyTorch
- requests
- duckdb
