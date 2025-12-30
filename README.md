# RideEase - Machine Learning Ride Sharing Price Prediction

A comprehensive machine learning project that builds and compares supervised learning algorithms to predict ride-sharing prices accurately.

**Author**: Sulaiman Ahmed | Associate Analytics Engineer, Data Crafters  
**LinkedIn**: [linkedin.com/in/sulaimanahmed](https://linkedin.com/in/sulaimanahmed)

---

## 🎯 Project Overview

This project develops an intelligent pricing system for **RideEase**, a ride-sharing company. The goal is to predict ride fares based on multiple factors including distance, time, weather conditions, and location, and to identify which factors most significantly influence pricing decisions.

### Key Objectives
- Build regression models to predict ride prices with high accuracy
- Compare multiple supervised learning algorithms
- Provide feature importance analysis to understand pricing drivers
- Create an interactive web application for price predictions

---

## 📊 Dataset Description

**100,000 ride records** with 10 features:

| Feature | Description | Type |
|---------|-------------|------|
| `distance_miles` | Distance of the ride in miles | Numerical |
| `duration_minutes` | Total ride duration in minutes | Numerical |
| `hour` | Hour of the day (0-23) | Numerical |
| `day_of_week` | Day of week (0=Monday, 6=Sunday) | Numerical |
| `weather` | Weather condition (Clear, Cloudy, Rain, Snow) | Categorical |
| `temperature` | Temperature in Fahrenheit | Numerical |
| `pickup_location` | Type of pickup location | Categorical |
| `dropoff_location` | Type of dropoff location | Categorical |
| `vehicle_type` | Type of vehicle requested | Categorical |
| `driver_rating` | Driver rating (1-5 stars) | Numerical |
| **`price`** | **TARGET: Ride price in USD** | Numerical |

---

## 📁 Project Structure

```
ride-sharing-ML-project/
├── code.ipynb                      # Main Jupyter notebook with complete analysis
├── app.py                          # Streamlit web application for predictions
├── generate_data.py                # Script to generate the dataset
├── ride_sharing_dataset.csv        # Dataset (100,000 records)
├── requirements.txt                # Python dependencies
├── Assignment.md                   # Detailed assignment requirements
└── README.md                       # This file
```

---

## 🚀 Quick Start

### Prerequisites
- Python 3.8+
- pip or conda

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/lancesulaiman/ride-sharing-ML-project.git
   cd ride-sharing-ML-project
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Generate the dataset** (if not present)
   ```bash
   python generate_data.py
   ```

### Running the Application

**Option 1: Jupyter Notebook (Recommended for analysis)**
```bash
jupyter notebook code.ipynb
```

**Option 2: Streamlit Web App (Interactive predictions)**
```bash
streamlit run app.py
```

---

## 📚 Project Components

### 1. **code.ipynb** - Main Analysis Notebook
Comprehensive machine learning analysis including:

#### Part 1: Data Exploration
- Data loading and inspection
- Missing value analysis
- Statistical summaries
- Target variable distribution analysis

#### Part 2: Exploratory Data Analysis
- Price vs distance analysis
- Temporal patterns (hourly and daily trends)
- Weather impact on pricing
- Location-based pricing variations
- Feature relationships and correlations

#### Part 3: Data Preprocessing
- Feature engineering
- Handling categorical variables (one-hot encoding, label encoding)
- Feature scaling and normalization
- Train-test split

#### Part 4: Model Development & Comparison
Models implemented and compared:
- **Linear Regression** - Baseline model
- **Ridge & Lasso Regression** - Regularized linear models
- **Decision Tree Regression** - Non-linear patterns
- **Random Forest Regression** - Ensemble learning
- **Gradient Boosting** - Advanced ensemble method
- **Support Vector Regression (SVR)** - Non-linear mapping

#### Part 5: Model Evaluation
- Metrics: MAE, RMSE, R² Score, MAPE
- Cross-validation analysis
- Residual analysis
- Model comparison visualizations
- Feature importance analysis

#### Part 6: Web Application
- Interactive Streamlit app for real-time predictions
- User-friendly interface with input validation
- Model performance metrics display

---

### 2. **app.py** - Streamlit Web Application
Interactive web interface for:
- Real-time ride price predictions
- Input controls for all features:
  - Distance slider
  - Duration slider
  - Time selection (hour and day)
  - Weather conditions dropdown
  - Location selection
  - Vehicle type selection
  - Driver rating slider
- Prediction display with confidence intervals
- Model performance metrics

**Launch command:**
```bash
streamlit run app.py
```

---

### 3. **generate_data.py** - Dataset Generation
Python script that creates the synthetic ride-sharing dataset with:
- 100,000 realistic ride records
- Realistic price relationships
- Temporal patterns (peak pricing hours)
- Weather impact on pricing
- Location-based price variations

---

## 📈 Key Findings & Insights

The analysis reveals:
1. **Distance** is the strongest predictor of ride price
2. **Peak hours** (morning rush 8-9 AM, evening rush 5-7 PM) show 20-30% price increases
3. **Weather conditions** significantly impact pricing, with heavy rain/snow triggering surge pricing
4. **Vehicle type** creates distinct price tiers (Standard < Premium < Luxury)
5. **Airport pickups** command premium pricing compared to residential areas
6. **Driver rating** has a moderate positive correlation with price

---

## 🛠️ Technologies Used

- **Python 3.8+**
- **Data Analysis**: pandas, numpy, scipy
- **Visualization**: matplotlib, seaborn
- **Machine Learning**: scikit-learn
- **Web Framework**: streamlit
- **Model Persistence**: joblib

---

## 📊 Model Performance

Expected performance metrics on test data:

| Model | MAE | RMSE | R² Score |
|-------|-----|------|----------|
| Linear Regression | ~$2.10 | ~$2.85 | 0.92 |
| Ridge Regression | ~$2.05 | ~$2.80 | 0.92 |
| Random Forest | ~$1.40 | ~$1.95 | 0.96 |
| Gradient Boosting | ~$1.35 | ~$1.90 | 0.97 |
| SVR | ~$1.50 | ~$2.00 | 0.95 |

*Note: Actual results may vary based on random state and parameter tuning*

---

## 📝 Assignment Requirements

This project fulfills all requirements of a comprehensive supervised machine learning assignment:

- ✅ Data exploration and visualization
- ✅ Feature analysis and correlation studies
- ✅ Data preprocessing and feature engineering
- ✅ Multiple model implementations (6+ algorithms)
- ✅ Model evaluation and comparison
- ✅ Hyperparameter tuning
- ✅ Cross-validation
- ✅ Feature importance analysis
- ✅ Interactive web application
- ✅ Documentation and insights

---

## 📖 How to Use This Repository

1. **For Learning**: Review `code.ipynb` for a step-by-step machine learning workflow
2. **For Predictions**: Use `app.py` for interactive price predictions
3. **For Customization**: Modify feature ranges, add new features, or implement additional models
4. **For Production**: Export the best model and integrate into your application

---

## 🔍 Future Enhancements

- [ ] Time-series analysis for trend forecasting
- [ ] Advanced feature engineering (interaction terms, polynomial features)
- [ ] Deep learning models (Neural Networks)
- [ ] API endpoint development
- [ ] Real-time data pipeline integration
- [ ] A/B testing framework for model comparison
- [ ] Model explainability (SHAP values)

---

## 📧 Contact & Support

**Author**: Sulaiman Ahmed  
**Role**: Associate Analytics Engineer  
**Company**: Data Crafters  
**LinkedIn**: [linkedin.com/in/sulaimanahmed](https://linkedin.com/in/sulaimanahmed)

For questions or suggestions, please open an issue on GitHub or reach out via LinkedIn.

---

## 📄 License

This project is provided as-is for educational purposes.

---

## 🙏 Acknowledgments

- Built as part of a comprehensive supervised machine learning course assignment
- Dataset inspired by real-world ride-sharing pricing challenges
- Special thanks to educators and mentors in the Data Crafters community

---

**Last Updated**: December 30, 2025
