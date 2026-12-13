# Titanic: Machine Learning from Disaster
A competition to create a machine learning model in order to predict the famous ship Titanic passengers' survival chance after the disaster that occurred in 1912.
## Overview
This competition, initiated by Kaggle (link [here](https://www.kaggle.com/competitions/titanic)), has no fix end date and has a rolling leaderboard and is intented to help participants practice the basics of Machine Learning.

Competitors can submit their results whenever they want and evaluate how well their models perform.
## Datasets
Kaggle provides two separate datasets in CSV format: 

- A training set (train.csv), which includes information about whether each passenger survived the disaster. 
- A test set (test.csv), which doesn't include survival information. The objective is to predict these missing outcomes using the trained model.
## Table of Contents
I chose to complete this task by using Jupyter Notebook, Pandas for data structure, Numpy for numerical calculations and statistics, scikit-learn to preprocess the data, create and evaluate the model

This  is the structure of the notebook:
```
1. Define the Problem
2. Exploratory Data Analysis
   - a. Import Packages, Libraries and Modules
   - b. Load the Data and Make EDA
      - Checking Data Types and Missing Values
3. Data Splitting and Preprocessing
   - a. Handling Missing Values
   - b. Encode Categorical Variables
4. Select a Machine Learning Algorithm
5. Train the Model
6. Evaluate the Model
7. Hyperparameters Tuning
8. Make Predictions on Kaggle Test Data
9. Create the Submission CSV
```

## Personal Observations
This project covers the entire machine learning workflow. From Exploratory Data Analysis all the way to the model evaluation.

It mobilizes several skills and is really interesting because it is based on real data, all the people listed in the datasets were actually aboard the Titanic.
## Results
I used a Random Forest Classifier to predict passenger survival.
- **Validation accuracy:** 82.68%
- **Kaggle competition score:** 0.77033

I also experimented with hyperparameter tuning using RandomizedSearchCV, but the initial model performed better on the validation set.

## Project files

You can see the notebook by following this link: [Titanic_Machine_Learning_from_Disaster.ipynb](Titanic_Machine_Learning_from_Disaster.ipynb).

In order to run the project, you should download the csv files from the page [here](https://www.kaggle.com/competitions/titanic/data) and save them in a folder named `data/`
