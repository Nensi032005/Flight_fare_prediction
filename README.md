# Flight Fare Price Prediction

## Project Overview

Flight Fare Price Prediction is a Machine Learning project developed to estimate airline ticket prices based on different flight-related features.

Flight ticket prices keep changing depending on several factors, such as airline, journey date, departure time, arrival time, flight duration, source, destination, and number of stops. Because of these changes, it can be difficult for passengers to decide when and at what price they should book their tickets.

The objective of this project is to analyze historical flight data and build a machine learning regression model that can predict flight ticket prices. The model can help travelers plan their journeys and assist airlines in understanding pricing patterns and making better pricing decisions.

## Problem Statement

Flight ticket prices are often unpredictable. The same flight may have different prices on different days due to changes in demand, airline pricing strategies, travel dates, and other factors.

The objective is to develop a machine learning model that predicts flight ticket prices using historical flight information.

This project focuses on analyzing flight data, identifying important factors affecting ticket prices, comparing different regression models, and selecting the best-performing model for price prediction.

## Objectives

- Analyze historical flight fare data using Exploratory Data Analysis (EDA).
- Understand the factors that influence airline ticket prices.
- Identify pricing patterns across different airlines, routes, and destinations.
- Clean and preprocess the dataset for machine learning.
- Perform feature engineering on date, time, and duration columns.
- Build and compare multiple regression models.
- Evaluate model performance using appropriate regression metrics.
- Select the best-performing model for flight fare prediction.
- Generate useful business insights and recommendations.

## Dataset Information

The dataset contains flight-related information used to understand and predict airline ticket prices.

**Dataset Details:**
- Total Records: 10,683
- Total Features: 11
- Target Variable: Price
- Problem Type: Regression

**Features Description:**

| Feature | Description |
|---|---|
| Airline | Name of the airline operating the flight. |
| Date_of_Journey | Date of the passenger's journey. |
| Source | City from where the journey starts. |
| Destination | City where the journey ends. |
| Route | Complete route followed by the flight. |
| Dep_Time | Scheduled departure time. |
| Arrival_Time | Scheduled arrival time. |
| Duration | Total time required to complete the journey. |
| Total_Stops | Number of stops during the journey. |
| Additional_Info | Additional information related to the flight. |
| Price | Flight ticket price (Target Variable). |

## Project Workflow

The project follows a complete machine learning workflow:

1. Data Collection and Loading
2. Data Understanding
3. Basic Data Exploration
4. Data Cleaning
5. Missing Values and Duplicate Handling
6. Feature Engineering
7. Exploratory Data Analysis (EDA)
8. Outlier Detection and Analysis
9. Feature Selection
10. Categorical Encoding
11. Train-Test Split
12. Feature Scaling
13. Model Building
14. Model Evaluation
15. Hyperparameter Tuning
16. Cross Validation
17. Model Comparison
18. Feature Importance Analysis
19. Business Insights
20. Final Model Selection

## Data Preprocessing and Feature Engineering

Several preprocessing techniques were applied to prepare the dataset for machine learning.

**1. Data Cleaning**
- Identified and removed 220 duplicate records.
- Handled missing values in the Route and Total_Stops columns.
- Verified the dataset after cleaning.

**2. Date and Time Feature Extraction**

The original date and time columns were converted into useful numerical features.

- Extracted Journey_Day and Journey_Month from Date_of_Journey.
- Extracted Departure Hour and Minute from Dep_Time.
- Extracted Arrival Hour and Minute from Arrival_Time.
- Converted Duration into Duration_Hours and Duration_Minutes.
- Removed the original columns after extracting the required information.

**3. Handling Total Stops**

Converted the Total_Stops column into numerical values ranging from 0 to 4.

**4. Categorical Encoding**

Applied Label Encoding to categorical features such as:
- Airline
- Source
- Destination
- Route
- Additional_Info

Label Encoding was used to convert categorical values into numerical representations before model training.

**5. Feature Scaling**

StandardScaler was applied to numerical features to bring them onto a similar scale.

## Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand flight fare patterns and relationships between different features.

The following analysis and visualizations were included:

- Flight Ticket Price Distribution
- Price Outlier Detection using Boxplot
- Airline-wise Average Ticket Price
- Source-wise Average Ticket Price
- Destination-wise Average Ticket Price
- Total Stops vs Ticket Price
- Flight Duration vs Ticket Price
- Correlation Heatmap
- Feature Importance Analysis

**Key Observations:**

- Flight ticket prices show a positively skewed distribution, with most flights falling within a moderate price range.
- Different airlines have noticeable differences in their average ticket prices.
- Ticket prices vary across departure cities and destinations.
- Flight duration has a positive relationship with ticket prices.
- The number of stops contributes to differences in flight fare patterns.
- Some higher-priced tickets were identified as outliers and retained because they represented possible genuine premium bookings.

## Technologies Used

| Category | Tools and Libraries |
|---|---|
| Programming Language | Python |
| Data Analysis | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Model Evaluation | MAE, MSE, RMSE, R² Score |
| Hyperparameter Tuning | RandomizedSearchCV |
| Cross Validation | 5-Fold Cross Validation |
| Development Environment | Jupyter Notebook, Google Colab |
| Version Control | GitHub |

## Machine Learning Algorithms

The following regression algorithms were implemented and evaluated:

1. **Linear Regression:** Used as a baseline model to understand the relationship between flight features and ticket prices.

2. **Decision Tree Regressor:** Used to capture non-linear relationships between flight characteristics and prices.

3. **Random Forest Regressor:** An ensemble learning algorithm that combines multiple decision trees to improve prediction performance and reduce overfitting.

4. **Gradient Boosting Regressor:** Builds decision trees sequentially to reduce prediction errors and improve model performance.

5. **Random Forest (Tuned):** Random Forest was further optimized using RandomizedSearchCV to find a better combination of hyperparameters.

## Model Comparison Report

Multiple regression models were compared using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R² Score.

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 2438.82 | 3388.99 | 0.4492 |
| Decision Tree | 779.00 | 1790.61 | 0.8462 |
| Random Forest | 669.90 | 1511.81 | 0.8904 |
| Gradient Boosting | 951.22 | 1647.27 | 0.8699 |
| Random Forest (Tuned) | 769.84 | 1568.76 | 0.8820 |

### Model Performance Observation

- Linear Regression provided a baseline performance with an R² Score of 44.92%.
- Decision Tree performed significantly better by capturing non-linear relationships.
- Random Forest achieved the highest R² Score and the lowest MAE and RMSE among the evaluated models.
- Gradient Boosting also provided good prediction performance.
- Hyperparameter tuning improved the optimization process, but the tuned model did not outperform the original Random Forest model on the test dataset.

### Final Model Selection

**Selected Model: Random Forest Regressor**

Random Forest Regressor was selected as the final model because it achieved the best overall performance.

- MAE: ₹669.90
- RMSE: ₹1,511.81
- R² Score: 0.8904 (89.04%)

The model explains approximately 89% of the variation in flight ticket prices and provides better prediction results compared to the other evaluated models.

## Business Insights

The analysis and model results provided several useful insights into flight ticket pricing.

**1. Flight Duration Has the Highest Impact**

Feature Importance analysis identified Duration_Hours as the most influential feature affecting flight ticket prices.

Business Impact:
- Helps understand the relationship between travel duration and ticket prices.
- Supports better fare estimation for different journeys.
- Helps airlines consider journey duration while planning pricing strategies.

**2. Airline Selection Influences Ticket Prices**

Different airlines follow different pricing strategies depending on their services, brand value, and operational costs.

Business Impact:
- Helps compare pricing patterns across airlines.
- Supports competitive pricing decisions.
- Helps customers evaluate different airline options.

**3. Journey Date Affects Pricing Patterns**

Journey_Day and Journey_Month were identified among the important features influencing flight fares.

Business Impact:
- Helps understand seasonal pricing patterns.
- Supports better travel and pricing planning.
- Helps airlines consider changes in travel demand.

**4. Route and Number of Stops Matter**

The selected route and number of stops contribute to differences in flight ticket prices.

Business Impact:
- Helps compare direct and connecting flight options.
- Supports better route planning.
- Helps customers balance travel time and ticket cost.

**5. Machine Learning Supports Better Pricing Decisions**

The Random Forest model achieved an R² Score of 89.04%, demonstrating its ability to learn complex relationships between flight features and ticket prices.

Business Impact:
- Supports automated fare estimation.
- Helps airlines understand historical pricing patterns.
- Provides customers with estimated ticket prices for better planning.

## Challenges Faced and Solutions

During the development of this project, several challenges were encountered while preparing the dataset and building machine learning models.

**Challenge 1: Handling Missing Values**

Problem:

The dataset contained missing values in the Route and Total_Stops columns.

Solution:

Removed the incomplete records because the number of missing values was very small compared to the total dataset.

Outcome:

The dataset became clean and ready for further processing.

**Challenge 2: Converting Date and Time Features**

Problem:

Date, departure time, arrival time, and duration were stored in text format, which could not be directly used by regression algorithms.

Solution:

Extracted useful numerical features such as Journey_Day, Journey_Month, Departure Hour, Arrival Hour, and Duration_Hours.

Outcome:

The date and time information became suitable for machine learning.

**Challenge 3: Handling Categorical Variables**

Problem:

Features such as Airline, Source, Destination, Route, and Additional_Info contained categorical values.

Solution:

Applied Label Encoding to convert categorical values into numerical representations.

Outcome:

The categorical features became compatible with the selected machine learning algorithms.

**Challenge 4: Selecting the Best Regression Model**

Problem:

Different regression algorithms produced different prediction results, making model selection important.

Solution:

Implemented and compared Linear Regression, Decision Tree, Random Forest, and Gradient Boosting.

Outcome:

Random Forest achieved the best overall performance with an R² Score of 89.04%.

**Challenge 5: Improving Model Performance**

Problem:

There was a need to explore whether the Random Forest model could be further optimized.

Solution:

Applied RandomizedSearchCV with 5-fold cross-validation to test different hyperparameter combinations.

Outcome:

The optimized model achieved an R² Score of 88.20%. However, the original Random Forest model performed better on the test dataset.

**Challenge 6: Evaluating Model Reliability**

Problem:

A single train-test split may not provide a complete understanding of model performance.

Solution:

Performed 5-Fold Cross Validation to evaluate the Random Forest model across multiple data subsets.

Outcome:

The model achieved a mean cross-validation R² Score of 0.8867, indicating consistent performance across the validation folds.

**Challenge 7: Understanding Important Features**

Problem:

It was important to identify which flight-related features contributed most to ticket price prediction.

Solution:

Performed Feature Importance analysis using the Random Forest Regressor.

Outcome:

Duration_Hours, Airline, and Journey_Day were identified among the important features affecting flight fares.

## Conclusion

The main objective of this project was to develop a machine learning model that predicts airline ticket prices using historical flight information.

A complete data analysis and machine learning workflow was performed, including data cleaning, feature engineering, Exploratory Data Analysis, outlier analysis, model building, hyperparameter tuning, cross-validation, and model comparison.

Five model configurations were evaluated, and Random Forest Regressor achieved the best overall performance with an R² Score of 89.04%, MAE of ₹669.90, and RMSE of ₹1,511.81.

The analysis also highlighted the importance of flight duration, airline selection, journey dates, routes, and the number of stops in understanding ticket price variations.

Overall, this project demonstrates how machine learning can be used to estimate flight ticket prices and support better decision-making for passengers and airline businesses.

## Future Scope

There are several ways to improve this project in the future:

1. **Real-Time Flight Information:** Integrate real-time flight details, weather conditions, and airport information to improve prediction results.

2. **Additional Features:** Include airline ratings, seat availability, booking demand, holidays, and occupancy information.

3. **Advanced Machine Learning Models:** Experiment with XGBoost, LightGBM, and CatBoost to compare their performance with Random Forest.

4. **Web Application:** Deploy the trained model using Flask or Streamlit so users can enter flight details and receive estimated ticket prices.

5. **Regular Model Updates:** Retrain the model using updated flight data to keep predictions relevant to changing market conditions.

