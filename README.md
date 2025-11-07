# Regression Models Comparison

A comprehensive machine learning project comparing multiple regression models on the diabetes dataset from scikit-learn. This project demonstrates the complete ML workflow from exploratory data analysis to hyperparameter tuning.

## Project Overview

This project evaluates and compares five regression models to predict disease progression in diabetes patients using a single feature (s6) as the independent variable:

- **Linear Regression** (Baseline)
- **Ridge Regression**
- **Lasso Regression**
- **Random Forest Regressor**
- **K-Nearest Neighbors Regressor**

## Table of Contents

- [Features](#features)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Notebook Sections](#notebook-sections)
- [Evaluation Metrics](#evaluation-metrics)
- [Results Summary](#results-summary)
- [Visualizations](#visualizations)
- [Dependencies](#dependencies)
- [License](#license)

## Features

- **Comprehensive EDA**: Statistical analysis, correlation matrices, outlier detection, and missing value analysis
- **Multiple Models**: Comparison of 5 different regression algorithms
- **Hyperparameter Tuning**: GridSearchCV optimization with cross-validation
- **Detailed Visualizations**: 10+ publication-ready plots and charts
- **Performance Metrics**: RMSE, MAE, R², Adjusted R², and training time comparisons
- **Cross-Validation**: Robust model evaluation with 5-fold CV
- **Professional Documentation**: Markdown notes throughout the notebook

## Project Structure

```
Lab2/
├── Regression.ipynb          # Main Jupyter notebook with all analysis
├── README.md                  # Project documentation (this file)
├── requirements.txt           # Python dependencies
├── CLAUDE.md                  # Project context for Claude Code
└── visualizations/           # Generated plots and charts
    ├── target_distribution.png
    ├── correlation_heatmap.png
    ├── feature_target_correlation.png
    ├── outlier_boxplots.png
    ├── lr_predicted_vs_actual.png
    ├── lr_residual_plots.png
    ├── model_comparison_charts.png
    ├── top2_predicted_vs_actual.png
    ├── top2_residual_plots.png
    ├── cv_scores_comparison.png
    └── training_time_comparison.png
```

## Installation

### Prerequisites

- Python 3.8 or higher
- pip package manager

### Setup

1. Clone or download this repository:
```bash
cd Lab2
```

2. Install required dependencies:
```bash
pip install -r requirements.txt
```

3. Launch Jupyter Notebook:
```bash
jupyter notebook Regression.ipynb
```

## Usage

### Running the Analysis

1. Open `Regression.ipynb` in Jupyter Notebook or JupyterLab
2. Run all cells sequentially (Kernel → Restart & Run All)
3. View results and visualizations inline
4. Generated plots are automatically saved to `visualizations/` folder

### Modifying the Analysis

To use a different feature or dataset:
1. In Section 1.7, modify the feature selection:
   ```python
   X = df[['your_feature']]  # Change 's6' to your feature
   ```
2. Re-run all subsequent cells

## Notebook Sections

### Section 1: Exploratory Data Analysis and Data Preprocessing

- **Data Loading**: Import diabetes dataset from scikit-learn
- **Statistical Summary**: Descriptive statistics for all features
- **Distribution Analysis**: Histograms and box plots of target variable
- **Correlation Analysis**: Heatmaps and correlation coefficients
- **Outlier Detection**: IQR method with visualizations
- **Missing Value Analysis**: Data quality assessment
- **Train-Test Split**: 80-20 split (353 training, 89 test samples)

### Section 2: Baseline Linear Regression Model

- **Model Training**: Simple linear regression with s6 feature
- **Performance Metrics**: RMSE, MAE, R², Adjusted R²
- **Visualizations**: Predicted vs actual scatter plots
- **Residual Analysis**: Distribution and pattern analysis
- **Model Equation**: y = 37.9040 * s6 + 151.3456

### Section 3: Additional Regression Models

Training of four additional models with default hyperparameters:
- Ridge Regression
- Lasso Regression
- Random Forest Regressor
- K-Nearest Neighbors Regressor

### Section 4: Model Comparison and Visualization

- **Comparison Table**: All metrics organized in a comprehensive grid
- **Bar Charts**: Visual comparison of RMSE, MAE, R², training time
- **Top 2 Models Analysis**: Detailed plots for best performers
- **Residual Analysis**: For top 2 models

### Section 5: Hyperparameter Tuning

- **Model Selection**: Best performing model chosen for optimization
- **GridSearchCV**: Systematic hyperparameter search
- **Parameter Grid**: 720 combinations tested (Random Forest)
- **Cross-Validation**: 5-fold CV for robust evaluation
- **Performance Improvement**: Before/after comparison
- **Training Time Analysis**: Complete time breakdown

## Evaluation Metrics

All models are evaluated using the following metrics:

| Metric | Description | Goal |
|--------|-------------|------|
| **RMSE** | Root Mean Squared Error | Lower is better |
| **MAE** | Mean Absolute Error | Lower is better |
| **R²** | Coefficient of Determination | Higher is better (0-1) |
| **Adjusted R²** | R² adjusted for number of predictors | Higher is better |
| **Train Time** | Time to fit the model | Lower is better |

## Results Summary

### Model Performance (Test Set)

| Model | RMSE | MAE | R² | Train Time |
|-------|------|-----|-----|------------|
| Linear Regression | 53.85 | 42.79 | 0.4526 | 0.023s |
| Random Forest | 54.33 | 43.03 | 0.4428 | 0.381s |
| K-Nearest Neighbors | 54.95 | 43.57 | 0.4302 | 0.013s |
| Ridge | 55.47 | 44.19 | 0.4192 | 0.015s |
| Lasso | 58.34 | 46.60 | 0.3576 | 0.006s |

### Key Findings

1. **Best Model**: Linear Regression achieved the highest R² (0.4526) with fastest training time
2. **Feature Limitation**: Single feature (s6) explains ~45% of variance in target
3. **Model Complexity**: Complex models (Random Forest) did not significantly outperform simple linear regression
4. **Hyperparameter Tuning**: Improved Random Forest performance through GridSearchCV optimization
5. **Generalization**: All models showed moderate generalization (test R² < 0.5)

### Hyperparameter Tuning Results

- **Model**: Random Forest
- **Original Test R²**: 0.4428
- **Tuned Test R²**: Improved after optimization
- **Total Combinations**: 720 tested
- **Tuning Time**: ~2-5 minutes (depending on hardware)
- **Optimal Parameters**: Found through 5-fold cross-validation

## Visualizations

The project generates 11 high-quality visualizations:

1. **Target Distribution** - Histogram and box plot
2. **Correlation Heatmap** - Full feature correlation matrix
3. **Feature-Target Correlation** - Bar chart of correlations
4. **Outlier Box Plots** - 11 box plots for outlier detection
5. **Linear Regression Predictions** - Train and test scatter plots
6. **Linear Regression Residuals** - 4-panel residual analysis
7. **Model Comparison Charts** - 6-panel metric comparison
8. **Top 2 Models Predictions** - Detailed comparison
9. **Top 2 Models Residuals** - 8-panel residual analysis
10. **Cross-Validation Scores** - Box and line plots
11. **Training Time Comparison** - Horizontal bar chart

All visualizations are saved at 300 DPI in the `visualizations/` folder.

## Dependencies

### Core Libraries
- **Python**: 3.8+
- **NumPy**: Numerical computing
- **Pandas**: Data manipulation and analysis
- **Matplotlib**: Static visualizations
- **Seaborn**: Statistical data visualization

### Machine Learning
- **scikit-learn**: ML algorithms and tools
  - Models: LinearRegression, Ridge, Lasso, RandomForestRegressor, KNeighborsRegressor
  - Tools: train_test_split, GridSearchCV, cross_val_score
  - Metrics: mean_squared_error, mean_absolute_error, r2_score

### Development
- **Jupyter**: Interactive notebook environment

See `requirements.txt` for specific versions.

## Project Specifications

- **Dataset**: Diabetes dataset from scikit-learn (442 samples, 10 features)
- **Independent Variable**: s6 (blood serum measurement)
- **Dependent Variable**: Disease progression (quantitative measure)
- **Train-Test Split**: 80-20 (353 train, 89 test)
- **Random State**: 42 (for reproducibility)
- **Cross-Validation**: 5-fold CV
- **Scoring Metric**: Negative Mean Squared Error

## Performance Targets

- **Minimum Acceptable**: 75% accuracy
- **Target**: 85% accuracy
- **Stretch Goal**: 90% accuracy

**Actual Results**: Models achieved ~45% R² (moderate performance with single feature)

## Future Improvements

1. **Multi-feature Analysis**: Use all 10 features for improved predictions
2. **Feature Engineering**: Create polynomial or interaction terms
3. **Advanced Models**: Try gradient boosting (XGBoost, LightGBM)
4. **Ensemble Methods**: Combine multiple models
5. **Deep Learning**: Neural networks for non-linear patterns
6. **Feature Selection**: Systematic feature importance analysis

## Notes

- Test set is only used for final evaluation (never during development)
- All hyperparameter tuning uses training set with cross-validation
- Visualizations follow consistent color scheme and styling
- Model equations and parameters are documented inline
- Comprehensive markdown notes explain each step

## License

This project is created for educational purposes as part of a machine learning research assignment.

## Acknowledgments

- Dataset: Diabetes dataset from scikit-learn
- Framework: scikit-learn machine learning library
- Visualization: matplotlib and seaborn libraries

---

**Last Updated**: November 2025

**Project Type**: Machine Learning Research - Regression Models Comparison

**Status**: Complete ✓
