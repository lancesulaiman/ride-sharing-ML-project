# Supervised Machine Learning Assignment: Ride Sharing Price Prediction

**Created by Sulaiman Ahmed
Associate Analytics Engineer, Data Crafters
LinkedIn: linkedin.com/in/sulaimanahmed**


## Problem Statement

**RideEase**, a growing ride-sharing company, wants to build an intelligent pricing system to predict ride fares based on various factors such as distance, time, weather conditions, and location. Currently, they use a simple distance-based pricing model, but they believe that incorporating additional factors could lead to more accurate pricing and better customer satisfaction.

Your task is to develop a machine learning solution that can predict ride prices accurately and help the company understand which factors most significantly influence pricing decisions.

## Business Objectives

1. **Primary Goal**: Build a regression model to predict ride prices with high accuracy
2. **Secondary Goal**: Compare multiple supervised learning algorithms to identify the best performing model
3. **Tertiary Goal**: Create an interactive web application for stakeholders to test predictions
4. **Analysis Goal**: Provide insights on the most important features affecting ride pricing

## Dataset Description

The dataset contains **100,000 ride records** with the following **10 features**:

| Column | Description | Type |
|--------|-------------|------|
| `distance_miles` | Distance of the ride in miles | Numerical |
| `duration_minutes` | Total ride duration in minutes | Numerical |
| `hour` | Hour of the day (0-23) | Numerical |
| `day_of_week` | Day of week (0=Monday, 6=Sunday) | Numerical |
| `weather` | Weather condition | Categorical |
| `temperature` | Temperature in Fahrenheit | Numerical |
| `pickup_location` | Type of pickup location | Categorical |
| `dropoff_location` | Type of dropoff location | Categorical |
| `vehicle_type` | Type of vehicle requested | Categorical |
| `driver_rating` | Driver rating (1-5 stars) | Numerical |
| `price` | **TARGET**: Ride price in USD | Numerical |

## Assignment Structure

Complete this assignment step-by-step following the questions below:

---

## Part 1: Data Exploration and Understanding (20 points)

### Question 1.1: Initial Data Inspection (5 points)
Load the dataset and perform initial inspection:
- Display the first 10 rows
- Show dataset shape and info
- Check for missing values
- Display basic statistics for numerical columns

**Expected Output**: Data overview, missing value count, and summary statistics

### Question 1.2: Target Variable Analysis (5 points)
Analyze the target variable (`price`):
- Plot the distribution of prices using histogram and box plot
- Calculate key statistics (mean, median, std, min, max)
- Identify and discuss any outliers
- Check if the target variable is normally distributed

**Expected Output**: Price distribution plots and statistical insights

### Question 1.3: Feature Distribution Analysis (5 points)
Analyze the distribution of key features:
- Plot distributions for all numerical features
- Create count plots for categorical features
- Identify any skewed distributions or unusual patterns

**Expected Output**: Distribution plots for all features with observations

### Question 1.4: Correlation Analysis (5 points)
Perform correlation analysis:
- Calculate correlation matrix for numerical features
- Create a correlation heatmap
- Identify the top 3 features most correlated with price
- Discuss multicollinearity concerns

**Expected Output**: Correlation matrix, heatmap, and key findings

---

## Part 2: Exploratory Data Analysis (25 points)

### Question 2.1: Price vs Distance Analysis (5 points)
Analyze the relationship between price and distance:
- Create a scatter plot of price vs distance
- Calculate correlation coefficient
- Fit and plot a regression line
- Discuss the relationship strength and pattern

### Question 2.2: Temporal Patterns Analysis (10 points)
Analyze temporal patterns in pricing:
- Create box plots showing price distribution by hour of day
- Create box plots showing price distribution by day of week
- Identify peak pricing hours and days
- Calculate average price by time periods
- Discuss surge pricing patterns

**Expected Output**: Time-based pricing patterns and insights

### Question 2.3: Categorical Features Impact (10 points)
Analyze how categorical features affect pricing:
- Create box plots for price vs weather conditions
- Create box plots for price vs vehicle type
- Create box plots for price vs pickup/dropoff locations
- Calculate average price for each category
- Identify which categories command premium pricing

**Expected Output**: Category-wise pricing analysis and business insights

---

## Part 3: Data Preprocessing and Feature Engineering (20 points)

### Question 3.1: Handle Missing Values (5 points)
Handle missing values in the dataset:
- Identify columns with missing values
- Choose appropriate imputation strategies for each column
- Implement the imputation
- Justify your choice of imputation method

**Expected Output**: Clean dataset with no missing values

### Question 3.2: Encode Categorical Variables (5 points)
Encode categorical variables:
- Identify categorical columns that need encoding
- Choose appropriate encoding method (Label Encoding vs One-Hot Encoding)
- Implement the encoding
- Show before and after comparison

**Expected Output**: Dataset with all numerical features ready for modeling

### Question 3.3: Feature Scaling (5 points)
Apply feature scaling:
- Determine which features need scaling
- Choose appropriate scaling method (StandardScaler vs MinMaxScaler)
- Apply scaling only to training data
- Explain why scaling is important for ML models

**Expected Output**: Scaled features with justification

### Question 3.4: Feature Engineering (5 points)
Create new features to improve model performance:
- Create at least 2 new features from existing ones (e.g., is_weekend, is_rush_hour)
- Create interaction features if meaningful
- Explain the business logic behind each new feature

**Expected Output**: Enhanced dataset with engineered features

---

## Part 4: Model Building and Comparison (25 points)

### Question 4.1: Train-Test Split (3 points)
Split the data appropriately:
- Split data into 80% training and 20% testing
- Ensure reproducibility with random_state
- Verify the split maintains target distribution


### Question 4.3: Linear Regression (4 points)
Implement and evaluate Linear Regression:
- Train the model
- Make predictions on test set
- Calculate RMSE, MAE, and R²
- Analyze residuals and model assumptions

### Question 4.4: Decision Tree Regression (4 points)
Implement and evaluate Decision Tree Regression:
- Train with default parameters first
- Evaluate performance
- Visualize the tree (first few levels)
- Identify important features

### Question 4.5: Random Forest Regression (5 points)
Implement and evaluate Random Forest Regression:
- Train with default parameters
- Evaluate performance
- Extract feature importance
- Compare with single Decision Tree performance

### Question 4.6: Voting Regressor (5 points)
Implement a Voting Regressor:
- Combine Linear Regression, Decision Tree, and Random Forest
- Use both hard and soft voting if applicable
- Compare ensemble performance with individual models
- Discuss the benefits of ensemble methods

**Expected Output**: Performance comparison table and model insights

---

## Part 5: Model Evaluation and Selection (15 points)

### Question 5.1: Performance Comparison (8 points)
Create comprehensive performance comparison:
- Build a comparison table with all models and metrics (RMSE, MAE, R²)
- Create visualizations comparing model performances
- Perform cross-validation for more robust evaluation
- Identify the best performing model

**Expected Output**: Model comparison table and performance visualizations

### Question 5.2: Model Interpretation (7 points)
Interpret the best performing model:
- For tree-based models: analyze feature importance
- For linear models: analyze coefficients
- Create visualizations showing feature importance
- Discuss business implications of the most important features
- Provide actionable insights for the ride-sharing company

**Expected Output**: Feature importance analysis and business recommendations

---

## Part 6: Streamlit Web Application (10 points)

### Question 6.1: Basic Streamlit App Structure (5 points)
Create a basic Streamlit application with:
- App title and description
- Sidebar for input parameters
- Main area for results display
- Professional styling and layout

### Question 6.2: Interactive Prediction Interface (5 points)
Implement interactive prediction functionality:
- Input widgets for all relevant features (sliders, selectboxes, etc.)
- Real-time prediction updates
- Display predicted price prominently
- Add input validation


**Expected Output**: A Basic Fully functional Streamlit application

---

## Deliverables

### 1. Jupyter Notebook (`assignment_solution.ipynb`)
- Complete solution with all code, outputs, and markdown explanations
- Well-documented code with comments
- Clear visualizations and insights
- All questions answered in order

### 2. Streamlit Application (`app.py`)
- Functional web application
- Professional appearance
- Error handling for edge cases
- Requirements file (`requirements.txt`)

### 3. Final Report (Optional - Extra Credit: 5 points)
- 2-3 page executive summary
- Key findings and recommendations
- Model comparison and final selection rationale
- Business impact and next steps

## Submission Guidelines

1. **File Naming**: Use format `YourName_ML_Assignment`
2. **File Types**: Submit `.ipynb`, `.py`, and `.txt` files
3. **Dataset**: Include the provided dataset file
4. **Documentation**: Include comments and markdown cells explaining your approach
5. **Reproducibility**: Set random seeds for consistent results

## Learning Outcomes

After completing this assignment, you will be able to:

1. ✅ Perform comprehensive exploratory data analysis
2. ✅ Implement data preprocessing and feature engineering techniques
3. ✅ Build and compare multiple supervised learning models
4. ✅ Evaluate model performance using appropriate metrics
5. ✅ Create ensemble models (Voting Classifier)
6. ✅ Develop interactive ML applications using Streamlit
7. ✅ Interpret ML models and provide business insights
8. ✅ Present ML solutions in a professional manner

## Common Issues and Troubleshooting

### Data Issues
- **Missing Values**: Use median for numerical, mode for categorical
- **Outliers**: Consider capping extreme values or using robust scaling
- **Skewed Data**: Apply log transformation if needed

### Modeling Issues
- **Poor Performance**: Check feature scaling and engineering
- **Overfitting**: Use cross-validation and regularization
- **Underfitting**: Try more complex models or feature engineering

## Resources and References

### Documentation
- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Streamlit Documentation](https://docs.streamlit.io/)

### Tutorials
- [Machine Learning with Scikit-learn](https://scikit-learn.org/stable/tutorial/index.html)
- [Streamlit Tutorials](https://docs.streamlit.io/library/get-started)

---

**Good luck with your assignment! Remember to start early, test frequently, and don't hesitate to experiment with different approaches.**