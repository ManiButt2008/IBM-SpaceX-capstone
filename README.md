IBM Data Science Capstone: SpaceX Falcon 9 Landing Prediction
Overview
This project analyzes historical SpaceX Falcon 9 launch data to predict whether the first stage will land successfully, helping estimate launch costs and reusability outcomes.

Methodology
Data Collection: Gathered launch data using the SpaceX REST API and web scraping from Wikipedia.

Data Wrangling: Filtered for Falcon 9 launches, handled missing values, and created the target Class column.

Exploratory Data Analysis (EDA): Explored launch sites, payload mass, and orbit trends using SQL queries, Matplotlib, and Seaborn.

Interactive Analytics: Built Folium launch-site maps and a Plotly Dash dashboard for interactive filtering.

Predictive Analysis: Prepared features using one-hot encoding and StandardScaler, then tuned Logistic Regression, SVM, KNN, and Decision Tree models with 10-fold GridSearchCV.

Results
Logistic Regression, SVM, and KNN: 83.33% (0.8333) test accuracy

Decision Tree: 72.22% (0.7222) test accuracy
