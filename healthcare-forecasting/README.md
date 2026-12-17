# Forecasting Daily Primary-Care Consultations

This project studies daily consultations for influenza-like illness in **Lisboa e Vale do Tejo, Portugal**. It explores the time series and compares forecasting methods for a full week and for next-day service planning.

## Project file and data

`TrabalhoMétodosPrevisão_07042025(1).ipynb` contains the analysis, saved plots, forecasts, and evaluation results.

The notebook retrieves data from the [Portuguese National Health Service Transparency Portal](https://transparencia.sns.gov.pt/explore/dataset/atendimentos-nos-csp-gripe). The main saved series contains **136 daily observations**, from **21 October 2024 to 5 March 2025**, with no missing values or duplicate dates. It measures recorded consultations, rather than all infections in the population.

## What the notebook does

1. Downloads and prepares the daily consultation counts.
2. Checks data quality and explores the series.
3. Studies trend and weekly patterns using classical multiplicative decomposition and robust STL on log-transformed data.
4. Compares seasonal naive (`MSS`), AutoETS, and AutoARIMA forecasts using a seven-day seasonal period.
5. Evaluates a fixed split of 108 training days and 28 test days using MAE, MAPE, and RMSE.
6. Examines fitted residuals and produces seven-day forecasts with 80% and 95% prediction intervals.
7. Uses rolling cross-validation to evaluate forecasts four days after each cutoff, then produces a forecast for the daily-planning target.

## Main saved results

In the fixed test, **AutoETS has the lowest MAPE (33.9%)**, while **seasonal naive has the lowest MAE (44.64 consultations) and RMSE (66.64)**. The preferred method therefore depends on the error measure.

For the 10 rolling four-day-ahead forecasts, **AutoETS performs best on all three metrics**, with MAE of **37.55 consultations**, RMSE of **50.91**, and MAPE of **71.55%**.

Under the assignment's reporting schedule, data arrive at 18:00 for two days earlier. During working hours, the latest available observation is therefore three days old. Forecasting the following day requires a four-day horizon from that observation.

## Notes on interpretation

The saved plots show a strong weekly pattern. The weekly refit does not carry forward the explicit seasonal setting used during model comparison, and its residuals retain weekly dependence. Some prediction intervals also have negative lower bounds, which are not meaningful for consultation counts. These limitations are explained in the notebook without changing the executable code.

The study covers one region and fewer than five months. Its results describe this period and should not be treated as evidence of consistent accuracy throughout the year.

## Reading the project

Open the notebook in Jupyter or another notebook viewer to read its saved results without rerunning the cells. The code uses pandas, NumPy, Requests, Matplotlib, Plotly, statsmodels, StatsForecast, and utilsforecast. Running the extraction cells would request data from the live API again.

## Authors

David João Ferreira Veríssimo, Henrique Teixeira de Barros, and Patrícia Raquel Ferreira Domingues.
