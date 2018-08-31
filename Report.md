# Problem Description
The National Collegiate Athletic Association(NCAA) Basketball Tournament is not only a competition but also given an opportunity for college players to enter NBA, the world's most well-known professional Basketball league. We are given the historical data from 1985 to 2016 in regular season and try to predict every matchups in 2017 NCAA tournament.

This is a problem from Kaggle: https://www.kaggle.com/c/march-machine-learning-mania-2017

To see more details, please check the wiki: https://github.research.its.qmul.ac.uk/ec16544/DACourseWork2017/wiki
# Dataset
## Data Collection
## Features description
- W-L - number of wins and losses
- AdjEM - Adjusted Efficiency Margin.
- AdjO - Adjusted offensive efficiency. Points scored per 100 possessions.
- AdjD - Adjusted defensive efficiency. Point allowed per 100 possessions.
- AdjT - Adjusted tempo. Possessions per 40 minutes.
- Luck - Luck rating.
- SOS AdjEM - Strength of schedule. Adjusted Efficiency Margin.
- SOS OppO - Strength of schedule. Average AdjOE of opposing offenses.
- SOS OppD - Strength of schedule. Average AdjDE of opposing defenses.
- NCSOS AdjEM - Non-conference strength of schedule. Adjusted Efficiency Margin.

# Exploration
# Analysis
## Model Selection
### Linear Regression
### Logistic Regression
### Support Vector Machine
### Neural Network
## Cross Validation
### K-fold Cross Validation
### Proposed Cross Validation
# Result
# Future work
1. There is missing values when we were mapping the kenpom data to kaggle data because some of the teams changed their name, left the league or rejoin the league. The dataset is inconsistency with each other. If you could calculate the statistical data directly not only parse it, the missing value problem should be solved.

# Techniques
We are working on the project with several techniques that we have been taught in the lectures or we learned from previous study.



# Reference
1. http://www.kenpom.com/
2. https://cbbstatshelp.com/