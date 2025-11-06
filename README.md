# 📈 Stock Data Intelligence Dashboard

A comprehensive mini financial data platform that demonstrates data collection, cleaning, API development, and visualization capabilities. Built for an internship assignment showcasing full-stack data engineering skills.

## 🎯 Overview

This project provides:
- **Real-time stock data collection** using yfinance API
- **Data cleaning and metric computation** with Pandas
- **REST API** built with FastAPI
- **Interactive dashboard** with Chart.js visualization
- **SQLite database** for efficient data storage and caching

## ⚙️ Tech Stack

- **Backend**: Python 3.11+, FastAPI, SQLAlchemy
- **Data Processing**: Pandas, NumPy, yfinance
- **Database**: SQLite
- **Frontend**: HTML5, JavaScript, Chart.js
- **Deployment**: Docker (optional)

## 📁 Project Structure

```
stock-dashboard/
├── backend/
│   ├── app.py                 # FastAPI application & endpoints
│   ├── data_prep.py          # Data collection & preprocessing
│   ├── db.py                  # Database helper functions
│   ├── requirements.txt       # Python dependencies
│   ├── Dockerfile            # Docker configuration
│   └── tests/
│       └── test_api.py       # API tests
├── frontend/
│   ├── index.html            # Dashboard HTML
│   └── app.js                # Frontend JavaScript
├── data/
│   └── raw/                  # Raw data storage (optional)
├── README.md                 # This file
└── .gitignore                # Git ignore rules
```

## 🚀 Setup Instructions

### Prerequisites
- Python 3.11 or higher
- pip (Python package manager)

### Step 1: Clone and Navigate
```bash
git clone <repository-url>
cd stock-dashboard
```

### Step 2: Create Virtual Environment
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# Linux/Mac
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install Dependencies
```bash
cd backend
pip install -r requirements.txt
```

### Step 4: Prepare Data
Fetch and process stock data:
```bash
python data_prep.py
```

This will:
- Fetch 2 years of data for popular NSE stocks (INFY.NS, TCS.NS, RELIANCE.NS, etc.)
- Compute metrics (daily return, 7-day MA, 52-week high/low, volatility)
- Save to SQLite database (`backend/data/stocks.db`)

### Step 5: Run API Server
```bash
uvicorn app:app --reload --port 8000
```

The API will be available at:
- **API Base**: http://127.0.0.1:8000
- **Swagger Docs**: http://127.0.0.1:8000/docs
- **OpenAPI Schema**: http://127.0.0.1:8000/openapi.json

### Step 6: Open Dashboard
Open `frontend/index.html` in your web browser. The dashboard will automatically connect to the API running on port 8000.

**Note**: If you encounter CORS issues, ensure the API is running and the frontend is accessing it from the correct URL.

## 📡 API Endpoints

### 1. Get Companies
**GET** `/companies`

Returns list of all available stock symbols.

**Response:**
```json
{
  "companies": ["INFY.NS", "TCS.NS", "RELIANCE.NS"]
}
```

### 2. Get Stock Data (Last 30 Days)
**GET** `/data/{symbol}`

Returns last 30 days of stock data with all computed metrics.

**Example:**
```
GET /data/INFY.NS
```

**Response:**
```json
{
  "symbol": "INFY.NS",
  "data": [
    {
      "date": "2024-01-15",
      "open": 1500.0,
      "high": 1520.0,
      "low": 1495.0,
      "close": 1510.0,
      "volume": 1000000,
      "daily_return": 0.0067,
      "ma_7": 1505.0,
      "volatility": 0.25,
      "symbol": "INFY.NS"
    }
  ]
}
```

### 3. Get 52-Week Summary
**GET** `/summary/{symbol}`

Returns 52-week high, low, and average close price.

**Example:**
```
GET /summary/INFY.NS
```

**Response:**
```json
{
  "symbol": "INFY.NS",
  "high_52w": 1650.0,
  "low_52w": 1400.0,
  "avg_close": 1525.0
}
```

### 4. Compare Two Stocks
**GET** `/compare?symbol1={symbol1}&symbol2={symbol2}&days={days}`

Compares two stocks' normalized performance over specified days (default: 30, max: 90).

**Example:**
```
GET /compare?symbol1=INFY.NS&symbol2=TCS.NS&days=30
```

**Response:**
```json
{
  "symbol1": "INFY.NS",
  "symbol2": "TCS.NS",
  "days": 30,
  "data": [
    {
      "date": "2024-01-15",
      "INFY.NS_close": 1510.0,
      "INFY.NS_normalized": 100.0,
      "TCS.NS_close": 3500.0,
      "TCS.NS_normalized": 100.0
    }
  ]
}
```

## 📊 Metrics Explained

### Daily Return
```
Daily Return = (Close Price - Open Price) / Open Price
```
Measures the percentage change from opening to closing price.

### 7-Day Moving Average (MA7)
Smooths out price fluctuations by averaging the closing price over the last 7 days.

### 52-Week High/Low
The highest and lowest prices recorded over the last 252 trading days (approximately 1 year).

### Volatility Score
Annualized volatility calculated as:
```
Volatility = Standard Deviation of Daily Returns × √252
```
Higher values indicate more price volatility.

## 🎨 Dashboard Features

- **Company List**: Click any company to view its data
- **Interactive Charts**: 
  - Closing price trend
  - 7-day moving average overlay
- **52-Week Summary**: Quick stats display
- **Stock Comparison**: Compare two stocks side-by-side
- **Date Range Filter**: View last 30, 60, or 90 days

## 🐳 Docker Deployment (Optional)

### Build Docker Image
```bash
cd backend
docker build -t stock-dashboard-api .
```

### Run Container
```bash
docker run -p 8000:8000 stock-dashboard-api
```

## 🧪 Testing

Run API tests:
```bash
cd backend
pytest tests/test_api.py -v
```

## 📝 Notes & Insights

### Data Collection
- Uses **yfinance** library for reliable stock data fetching
- NSE stocks require `.NS` suffix (e.g., `INFY.NS`)
- Data is cached in SQLite for faster subsequent queries

### Data Cleaning
- Missing values handled with forward-fill and backward-fill
- Date columns properly converted to datetime format
- Outliers and anomalies preserved for analysis

### Performance Optimizations
- SQLite database caching reduces API calls
- Efficient Pandas operations for metric computation
- Frontend caching for better user experience

### Trade-offs & Limitations
- **SQLite**: Suitable for small to medium datasets; consider PostgreSQL for production
- **yfinance**: Rate limits may apply; consider implementing request throttling
- **Frontend**: Static HTML; consider React/Vue for more complex features

## 🔮 Future Enhancements

- [ ] Add authentication and user management
- [ ] Implement Redis caching for faster API responses
- [ ] Add ML-based price prediction (linear regression/ARIMA)
- [ ] Real-time data streaming with WebSockets
- [ ] Advanced analytics (correlation matrix, portfolio analysis)
- [ ] Mobile-responsive design improvements
- [ ] Deploy to cloud (Render, Heroku, AWS)

## 📄 License

This project is created for educational/internship purposes.

## 👤 Author

Created as part of internship assignment for Jarnox.

---

## 🎓 Assignment Checklist

- ✅ Data collection with yfinance
- ✅ Data cleaning and preprocessing
- ✅ Metric computation (daily return, MA7, 52w high/low)
- ✅ Custom metric: Volatility Score
- ✅ REST API with FastAPI
- ✅ All required endpoints implemented
- ✅ Swagger documentation
- ✅ Interactive dashboard with Chart.js
- ✅ Stock comparison feature
- ✅ Dockerfile for containerization
- ✅ Comprehensive README with setup instructions
- ✅ Basic API tests

---

**Submission Date**: [Your submission date]  
**Assignment**: Stock Data Intelligence Dashboard  
**Purpose**: Internship Application
