# Getting and Cleaning Data Course Project

This repository contains the R script and documentation for the Johns Hopkins University Getting and Cleaning Data course project using the UCI Human Activity Recognition Using Smartphones dataset.

## Files in This Repository
* `run_analysis.R`: Downloads and unzips the raw dataset (if not already present), merges the training and test datasets, extracts mean and standard deviation measurements, applies descriptive activity and variable names, and exports `TidyData.txt`.
* `CodeBook.md`: Describes the data source, variables, and transformations applied.
* `README.md`: Explains how the repository and script work.

## How to Run
1. Place `run_analysis.R` in your R working directory.
2. Ensure the `dplyr` package is installed (`install.packages("dplyr")`).
3. Run `source("run_analysis.R")` in R or RStudio.
4. The script will generate `TidyData.txt` (180 rows and 88 columns).
