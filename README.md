#Advanced Cryptocurrency Analysis & Forecasting

is a comprehensive cryptocurrency analysis platform that combines technical indicators, sentiment analysis, and multiple forecasting models (ARIMA, Prophet, LSTM) to provide deep insights into market trends.

## 🚀 Key Features

- **Multi-Model Forecasting**: Leverages ARIMA, Prophet, and LSTM (Long Short-Term Memory) neural networks for price prediction.
- **Technical Analysis**: Automatically calculates RSI, Moving Averages (SMA, EMA), MACD, and Bollinger Bands.
- **Sentiment Analysis**: Tracks market sentiment to provide a holistic view of asset performance.
- **Interactive Dashboard**: A sleek, premium web interface for visualizing historical data, indicators, and forecasts.
- **Real-time Search**: Initialize and analyze any cryptocurrency ticker on-demand.
- **Automated Data Pipeline**: Background processes handle data collection, preprocessing, and model training.

## 🛠️ Technology Stack

- **Backend**: Python, Flask, SQLAlchemy
- **Data & Models**: Pandas, NumPy, yfinance, statsmodels, Facebook Prophet, TensorFlow/Keras, Scikit-learn
- **Frontend**: HTML5, Vanilla CSS (Glassmorphism design), JavaScript (ES6+), Chart.js / Plotly
- **Database**: SQLite

## 📋 Prerequisites

- Python 3.8 or higher
- pip (Python package installer)

## 🏗️ Installation & Setup

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd antigravy
   ```

2. **Run the project**:
   The project includes a unified runner script that handles dependency installation, backend startup, frontend serving, and data initialization.
   ```bash
   python run_project.py
   ```

## 🖥️ Usage

Once started, you can access the platform at:
- **Dashboard**: [http://localhost:8080](http://localhost:8080)
- **API Status**: [http://localhost:5000/api/status](http://localhost:5000/api/status)

### Background Initialization
When you first run the project, `initialize.py` runs in the background to:
1. Fetch historical data for top assets (BTC, ETH, SOL, etc.).
2. Calculate technical indicators.
3. Train and generate forecasts using all three models.
Data will populate the dashboard automatically as it becomes ready.

## 📂 Project Structure

- `backend/`: Core logic including API endpoints and analysis modules.
  - `app.py`: Flask API server.
  - `data_collector.py`: Fetches data from market APIs.
  - `database.py`: Manages SQLite storage.
  - `models/`: Implementation of ARIMA, Prophet, and LSTM.
- `frontend/`: Web dashboard source files.
  - `index.html`: Main UI.
  - `css/style.css`: Modern glassmorphism styling.
  - `js/`: Frontend logic and chart rendering.
- `initialize.py`: Data pipeline and model training script.
- `run_project.py`: Main entry point for the entire system.

## 🛡️ License

This project is licensed under the MIT License - see the LICENSE file for details.
