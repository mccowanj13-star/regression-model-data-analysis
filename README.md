# 📈 Time Series Revenue Forecasting with Multiple Linear Regression

A Google Colab project that builds a time series forecasting model for Apple's quarterly revenue using Multiple Linear Regression. The project demonstrates how to incorporate trend, seasonality, dummy variables, and interaction terms to improve forecasting accuracy.

---

## 🚀 Features

- Import and clean quarterly financial data
- Visualize revenue trends over time
- Build a baseline time series regression model
- Incorporate seasonal dummy variables
- Add interaction terms to capture changing seasonal effects
- Generate confidence and prediction intervals
- Forecast future revenue using synthetic data

---

## 📊 Dataset

The project uses two datasets:

| File | Description |
|------|-------------|
| `qSales_2024.csv` | Historical quarterly sales data for multiple companies |
| `Synthetic data.csv` | Future observations used for forecasting |

For this project, only **Apple Inc. (AAPL)** is analyzed.

---

## 🛠️ Technologies Used

- Python 3
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Statsmodels

---

## 📂 Project Structure

```
.
├── Time_Series_Forecasting.ipynb
├── qSales_2024.csv
├── Synthetic data.csv
├── README.md
```

---

## 📈 Methodology

### 1. Data Preparation

- Load quarterly sales data
- Convert dates to datetime format
- Filter data for Apple (AAPL)

### 2. Exploratory Data Analysis

- Plot quarterly revenue over time
- Identify long-term trends and seasonal patterns

### 3. Feature Engineering

Create:

- **Time Variable**
  - Sequential quarter number

- **Release Dummy Variable**
  - Indicates Apple's first fiscal quarter

- **Interaction Term**
  - `Time × Release Dummy`

### 4. Model Development

Two forecasting models are created.

#### Model 1
Simple Linear Regression

```
Revenue = β₀ + β₁(Time)
```

#### Model 2
Multiple Linear Regression

```
Revenue = β₀
        + β₁(Time)
        + β₂(Release Dummy)
        + β₃(Time × Release Dummy)
```

The second model accounts for seasonal revenue changes and improves forecasting performance.

---

## 📉 Model Evaluation

The dataset is divided into:

- **75% Training Data**
- **25% Testing Data**

The models are evaluated by:

- Training using Ordinary Least Squares (OLS)
- Predicting testing observations
- Generating confidence intervals
- Comparing predicted and observed revenues

---

## 🔮 Future Forecasting

Future revenue is predicted by:

1. Creating a synthetic dataset of future quarters
2. Computing the required predictor variables
3. Applying the trained regression model
4. Producing revenue forecasts with prediction intervals

---

## 📷 Example Workflow

```
Load Data
     │
     ▼
Clean & Prepare Data
     │
     ▼
Visualize Revenue
     │
     ▼
Create Time Variable
     │
     ▼
Train Model 1
     │
     ▼
Add Dummy Variables
     │
     ▼
Train Model 2
     │
     ▼
Evaluate Performance
     │
     ▼
Forecast Future Revenue
```

---

## 📚 Learning Outcomes

This project demonstrates:

- Time Series Forecasting
- Multiple Linear Regression
- Feature Engineering
- Dummy Variables
- Interaction Terms
- Train/Test Splitting
- Confidence Intervals
- Revenue Forecasting using Python

---

## ▶️ Running the Project

1. Clone this repository

```bash
git clone https://github.com/yourusername/time-series-revenue-forecasting.git
```

2. Open the notebook in Google Colab.

3. Upload the required datasets:

- `qSales_2024.csv`
- `Synthetic data.csv`

4. Run all notebook cells in order.

---

## 📌 Results

The enhanced regression model successfully captures both the long-term upward trend in Apple's quarterly revenue and recurring seasonal fluctuations by incorporating dummy variables and interaction terms. The resulting model produces more realistic forecasts than a simple linear trend model.

---

## 👤 Author

**Jack McCowan**

AFM 244 – Business Analytics

University of Waterloo

---

## 📄 License

This project is intended for educational purposes.
