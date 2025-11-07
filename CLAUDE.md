# Cluade Code Project Context
This file provides context for Claude Code when working on the project

## Project Overview

**Project Type**: Machine Learning Research - Regression Models

**Project Goal**: Compare multiple types of regression models

## Project Context

This is a project where given a data set will use four regression models and compare the models using metrics.

## Project Directory Setup
- Lab2/
    - CLAUDE.md
    - Regression.ipynb
    - README.md
    - requirements.txt
    - visualizations/

## ML Preferences

### ML Framework and Tools
- **Primary Framework**: scikit-learn
- **Visualization**: matplotlib and seaborn
- **Hyperparameter Tuning**: GridSearchCV or RandomizedSearchCV

### Model Selection Philosophy
- Linear for a baseline model
- Random Forest model
- Ridge 
- K Nearest Neighbors
- Laso Regression

### Validation Strategy
- **CRITICAL**: Never touch the test set during development
- Use validation set for:
  - Hyperparameter tuning
- Only evaluate on test set once for final results

### Evaluation Metrics
- Compare models with RSME, MAE, R^2, adjusted R^2, and train time
- Should be orginized in a grid with the models as the rows and the metrics as the columns
- Example Grid

| Model          | RMSE    | MAE     | R²    | Train Time |
|----------------|---------|---------|-------|------------|
| Linear Reg     | ...     | ...     | ...   | ...        |
| Ridge          | ...     | ...     | ...   | ...        |

## File Setup
- The project will be written in one jupyter notebook
- The notebook will be written into 5 section
- The notebook will also have Markdown notes through out the file
- Vizualizations should be stored in the Vizualizations folder

### Section One
- **Will be used for Exploratory data analysis and data-preprocessing**
- Statistical summary of all features
- Distribution plots for target variable
- Correlation matrix/heatmap
- Identification of outliers
- Missing value analysis

### Section Two
- **Will be used for the baseline Linear Regression**
- Training and test performance metrics
- Visualization: Predicted vs. Actual values
- Residual plot

### Section Three
- **Will be used for the other four regression models**
- Train all four other regression models with default hyerparameters
- Record Training time
- Calculate Evaluation Metrics

### Section Four
- **Will be used for displaying the Evaluation metrics**
- Will have bar charts to Compare metrics accross models
- Will have Actual vs Predicted plot for top two models
- Residual plots for top 2 models

### Section Five
- **Will be used for hyperparameter tuning**
- Use the best performing model
- Use GridSearchCV or RandomizedSearchCV to tune hyperparameters
- document:
    - Initial Hyperparameters vs optimal tuned hyperparameters
    - Performence imporovment(before/after tuning)
    - Cross-Validation Scores
    - Training time comparison

## Data Sources

Diabetes Data set from Scikit-learn.

## Testing Strategy

### Unit Tests
- **Always unit test all functions to ensure compatability**
- Test data loading functions
- Test preprocessing functions
- Test model initialization
- Mock heavy operations (model training)

### Integration Tests
- Test full pipeline end-to-end
- Use small sample dataset
- Verify outputs are generated correctly

### Model Tests
- Sanity checks (model can overfit small dataset)
- Invariance tests (predictions stable for same input)
- Shape checks (correct output dimensions)

## Performance Targets

### Accuracy Goals
- **Minimum acceptable**: 75% accuracy
- **Target**: 85% accuracy
- **Stretch goal**: 90% accuracy

## Miscellaneous

### README
- The Readme should be updated everytime a change is made to the project
- The Redme will contain all pertinent information

### Requirements.txt
- The requriements.txt will be updated everytime a library is added or removed from the project

**Last Updated**: 2025-11-4

**Note**: This file should be updated whenever project goals, standards, or preferences change.