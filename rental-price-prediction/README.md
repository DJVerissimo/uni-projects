# Big Data: US Rental Price Prediction

This project uses PySpark to explore US rental listings and predict advertised rental prices. It prepares the data, studies property characteristics, and compares three regression models with two ways of encoding categorical variables.

## Project files

- `rental_price_analysis_and_modelling.ipynb`: Main notebook, combining data preparation and exploration with the regression model comparison and saved results.

## Dataset

The data comes from [US Housing Listings on Kaggle](https://www.kaggle.com/datasets/austinreese/usa-housing-listings). The Phase 3 import contains **384,980 rows and 22 columns**.

The target is `price`, measured in US dollars. Features include property area in square feet, bedrooms, bathrooms, property type, state, pet policies, and available facilities.

## What the notebooks do

1. Load the rental listings into Spark.
2. Remove selected columns, rename variables, and remove duplicate and incomplete rows.
3. Convert column types and encode categorical variables using label encoding and one-hot encoding.
4. Remove outliers using the interquartile range and exclude prices below $25.
5. Explore descriptive statistics, category distributions, and correlations.
6. Standardize price, area, bedroom count, and bathroom count.
7. Split the prepared data into 80% training and 20% test data.
8. Train decision tree, random forest, and multiple linear regression models for each encoding approach. The decision tree and linear regression use five-fold cross-validation to select hyperparameters.
9. Compare predictions using RMSE, R-squared, and MAE.

The final Phase 3 sample contains **98,584 listings**.

## Main results

The table below summarizes the saved test results with one-hot encoding.

| Model | RMSE | R-squared | MAE |
| --- | ---: | ---: | ---: |
| Decision tree | 0.7449 | 0.4497 | 0.5701 |
| Random forest | 0.7838 | 0.3907 | 0.6071 |
| Multiple linear regression | **0.6819** | **0.5389** | **0.5058** |

Multiple linear regression with one-hot encoding performs best among all six saved model results. It explains about **53.9%** of test-set price variation. One-hot encoding improves the saved results for all three models compared with label encoding.

Lower RMSE and MAE indicate smaller errors; higher R-squared indicates a better fit. Because price is standardized, RMSE and MAE are **not dollar amounts**.

## Reading the results

Open the notebook in Jupyter or another notebook viewer to read the saved outputs without running the cells. The workflow uses PySpark, pandas, NumPy, Matplotlib, and Seaborn. The CSV is loaded from a local path and is not included in this folder.

The results describe a filtered sample, rather than all US rental listings. Preprocessing is performed before the train/test split, which lets test-data information influence preparation and limits how confidently the scores describe performance on new data.

## Authors

David João Ferreira Veríssimo, Henrique Teixeira de Barros, and Patrícia Raquel Ferreira Domingues.
