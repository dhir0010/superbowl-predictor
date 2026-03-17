# superbowl-predictor
A machine learning project that predicts the probability of NFL teams winning the Super Bowl using historical team statistics.
## Project Overview
This project uses historical NFL team statistics from 2002–2024 to train a machine learning model that predicts which teams are most likely to win the Super Bowl.
The model aggregates team performance metrics across a season and learns patterns from past Super Bowl winners.
## Technologies Used
Python, pandas for data processing, scikit-learn for machine learning, RandomForestClassifier for prediction
## Dataset
The dataset contains NFL team statistics from the regular season including:
Points scored, points allowed, offensive yards, defensive yards, game-by-game data from 2002-2024.
The data is aggregated by team and season before training the model.
## Model
A Random Forest classifier is trained to predict whether a team won the Super Bowl that season.
Random Forest was chosen because it handles nonlinear relationships well and works well with tabular sports statistics.
## Prediction
The trained model is then used to estimate the probability that selected teams will win the Super Bowl based on their most recent season statistics. The probabilities are normalized so they sum to 1.
## Future Improvements
Adding more features such as turnover and passing yards, using playoff data, and predicting playoff brackets instead of just the winner.
## Author
Created by a freshman data science student exploring machine learning.
