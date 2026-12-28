# ⚡ Household Electricity Consumption Forecasting

### Time Series Analysis and Machine Learning-Based Electricity Consumption Prediction

## 📌 Project Overview

This project focuses on developing a machine learning-based forecasting system to predict future household electricity consumption using historical electricity readings.

It also explores electricity consumption patterns across different time periods, including daily, weekly, and monthly intervals, to identify usage trends and variations.

The project uses the **Individual Household Electric Power Consumption** dataset from the UCI Machine Learning Repository.

The primary objective is to transform historical electricity readings into meaningful insights and develop a forecasting model that can estimate future energy consumption.

## 🎯 Objectives

- Develop a machine learning model to forecast future household electricity consumption.
- Analyze historical electricity usage and identify consumption trends.
- Identify daily, weekly, and monthly electricity consumption patterns.
- Perform data preprocessing and exploratory data analysis.
- Evaluate forecasting performance using appropriate statistical metrics.
- Visualize actual and predicted electricity consumption.

## 📂 Dataset

**Dataset:** Individual Household Electric Power Consumption

**Source:** UCI Machine Learning Repository

**Dataset Link:** https://archive.ics.uci.edu/dataset/235/individualhouseholdelectricpowerconsumption

### Dataset Information

| Attribute | Description |
|---|---|
| Location | Sceaux, France |
| Time Period | December 2006 – November 2010 |
| Total Records | 2,075,259 |
| Sampling Frequency | 1 minute |
| Number of Features | 9 |
| Missing Values | Present |

### Important Features

| Feature | Description |
|---|---|
| Date | Date of electricity measurement |
| Time | Time of electricity measurement |
| Global_active_power | Global active power consumption (kW) |
| Global_reactive_power | Global reactive power (kW) |
| Voltage | Average voltage (V) |
| Global_intensity | Average current intensity (A) |
| Sub_metering_1 | Kitchen electricity consumption |
| Sub_metering_2 | Laundry-room electricity consumption |
| Sub_metering_3 | Water heater and air conditioner consumption |

## 🛠️ Technologies Used

- **Python** – Primary programming language
- **Pandas** – Data manipulation and preprocessing
- **NumPy** – Numerical computations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Scikit-learn** – Machine learning and model evaluation
- **Google Colab** – Development environment

## ⚙️ Project Workflow

The project follows a structured machine learning workflow:

### 1. Data Collection
- Obtain the electricity consumption dataset from the UCI Machine Learning Repository.
- Load the dataset into the Python environment.

### 2. Data Preprocessing
- Handle missing values.
- Convert date and time columns into a datetime index.
- Convert measurement columns into numerical values.
- Prepare the dataset for time-series analysis.

### 3. Exploratory Data Analysis (EDA)
- Analyze historical electricity consumption.
- Visualize hourly and daily consumption trends.
- Examine weekly usage variations.
- Identify monthly and seasonal consumption patterns.

### 4. Feature Engineering
- Generate historical lag features.
- Calculate rolling averages.
- Extract calendar-based features such as day of the week and month.
- Prepare input variables for forecasting.

### 5. Model Development
- Develop machine learning models for electricity consumption forecasting.
- Train models using historical consumption data.
- Use chronological training and testing datasets.

### 6. Model Evaluation
Evaluate model performance using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Percentage Error (MAPE)

### 7. Future Consumption Forecasting
- Generate future electricity consumption predictions.
- Visualize forecasted consumption.
- Compare actual and predicted values.

## 📊 Expected Outcomes

The project aims to produce:

- A machine learning-based household electricity forecasting model.
- Daily, weekly, and monthly consumption analysis.
- Historical electricity consumption visualizations.
- Actual versus predicted consumption comparisons.
- Future electricity consumption forecasts.
- Quantitative model performance evaluation.

## 🚀 Getting Started

### Prerequisites

- Python 3.x
- Google Colab or Jupyter Notebook
- Basic understanding of Python and machine learning

### Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### Running the Project

1. Clone this repository:

```bash
git clone https://github.com/YOUR-USERNAME/household-electricity-forecasting.git
```

2. Navigate to the project directory:

```bash
cd household-electricity-forecasting
```

3. Open the Jupyter Notebook or import the notebook into Google Colab.

4. Install the required dependencies.

5. Execute the notebook cells sequentially to perform data preprocessing, analysis, model development, and forecasting.

## 📁 Project Structure

```text
Household-Electricity-Forecasting/
│
├── dataset/
│   └── household_power_consumption.txt
│
├── notebooks/
│   └── electricity_forecasting.ipynb
│
├── outputs/
│   ├── daily_analysis.png
│   ├── weekly_analysis.png
│   ├── monthly_analysis.png
│   └── forecasting_results.png
│
├── models/
│   └── trained_model.pkl
│
├── requirements.txt
│
└── README.md
```

*Note: The folder structure represents the intended project organization. Files will be added as development progresses.*

## 🔍 Applications

- Household electricity consumption monitoring.
- Energy usage trend analysis.
- Short-term electricity demand forecasting.
- Energy management and planning.
- Understanding household electricity consumption behaviour.

## ⚠️ Limitations

- The dataset represents a single household in France.
- The dataset contains historical readings from 2006 to 2010.
- Unexpected changes in household behaviour may affect prediction accuracy.
- Forecasting results depend on historical data quality and model performance.

## 🔮 Future Enhancements

- Develop an interactive electricity consumption dashboard.
- Compare multiple machine learning and time-series forecasting algorithms.
- Introduce advanced forecasting techniques.
- Implement anomaly detection for unusual consumption patterns.
- Extend forecasting to hourly and longer-term consumption.
- Explore real-time electricity consumption monitoring.

## 📚 References

1. UCI Machine Learning Repository – Individual Household Electric Power Consumption Dataset.
2. Scikit-learn Documentation – https://scikit-learn.org/
3. Pandas Documentation – https://pandas.pydata.org/docs/
4. Matplotlib Documentation – https://matplotlib.org/

---

**Project Domain:** Machine Learning | Time Series Forecasting | Energy Analytics

**Project Status:** In Progress

**Developed using:** Python and Google Colab
