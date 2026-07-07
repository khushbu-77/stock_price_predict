# 📈 Stock Price Prediction using LSTM

> A deep learning model that predicts stock closing prices using Long Short-Term Memory (LSTM) neural networks trained on historical stock data fetched via Yahoo Finance.

---

## 📌 Table of Contents
- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Results](#results)
- [Key Learnings](#key-learnings)
- [Author](#author)

---

## 🧠 Overview

Stock price prediction is one of the most challenging problems in finance. This project leverages **LSTM (Long Short-Term Memory)** networks — a type of Recurrent Neural Network (RNN) — to capture temporal dependencies in historical stock data and forecast future closing prices.

The model is trained on historical closing prices and uses a sliding window approach to make predictions. Performance is evaluated using RMSE and MAE metrics.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.14 | Core language |
| TensorFlow / Keras | LSTM model building |
| Pandas & NumPy | Data manipulation |
| Matplotlib / Seaborn | Data visualization |
| yfinance | Stock data fetching |
| Scikit-learn | MinMaxScaler, metrics |

---

## 📁 Project Structure

```
stock_price_predict/
│
├── stock_prediction.ipynb    # Main Jupyter Notebook
├── model.h5                  # Saved trained LSTM model
├── requirements.txt          # Project dependencies
└── README.md                 # Project documentation
```

---

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/khushbu-77/stock_price_predict.git
cd stock_price_predict
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the Notebook
```bash
jupyter notebook stock_prediction.ipynb
```

---

## 📊 Results

- ✅ Predicted vs Actual closing prices visualized for stock (e.g., AAPL / GOOG)
- 📉 RMSE achieved: **~X.XX** *(update with your actual value)*
- 🗓️ Model trained on **60 days** of historical data as input sequence
- 📈 Prediction graph shows model closely follows actual price trend

---

## 💡 Key Learnings

- Time series data preprocessing using **MinMaxScaler**
- Building stacked **LSTM layers** in Keras for sequence modeling
- Creating input sequences with a **sliding window** approach
- Evaluating model with **RMSE** and **MAE** metrics
- Visualizing predicted vs actual stock prices using Matplotlib

---

## 📦 Requirements

```
tensorflow
keras
pandas
numpy
matplotlib
seaborn
scikit-learn
yfinance
jupyter
```

> Install all at once: `pip install -r requirements.txt`

---

## 🙋 Author

**Khushbu**  
📌 GitHub: [@khushbu-77](https://github.com/khushbu-77)  

---