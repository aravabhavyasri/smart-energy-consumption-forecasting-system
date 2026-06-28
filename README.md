# Smart Energy Consumption Forecasting System using Random Forest

A comprehensive data science project for predicting energy consumption using ARIMA (baseline) and Random Forest (final model) algorithms.

## 🏗️ System Architecture

```
React UI (Frontend)
   ↓
Spring Boot APIs (Backend)
   ↓
MongoDB (Database)
   ↓
Python ML Service (Flask)
   ↓
Random Forest Model
```

## 📋 Portals

1. **Admin Portal**: Dataset upload, model training, feature selection, accuracy comparison, user management
2. **Data Scientist Portal**: Dataset visualization, feature engineering, model training logs, metrics, feature importance
3. **Industry/User Portal**: Input parameters, view forecasts, download reports, graphs
4. **System/API Layer**: Java REST APIs, model inference, MongoDB data handling

## 🛠️ Tech Stack

- **Frontend**: React + Vite
- **Backend**: Java Spring Boot
- **ML Service**: Python (Flask) with scikit-learn, statsmodels
- **Database**: MongoDB
- **ML Models**: ARIMA (baseline), Random Forest (final)

## 📊 Dataset Features

- timestamp
- hour
- day
- month
- day_of_week
- temperature
- humidity
- is_weekend
- previous_hour_load
- previous_day_load
- energy_consumption (target)

## 🚀 Setup Instructions

For detailed setup instructions, see [SETUP.md](./SETUP.md)

### Quick Start

1. **Start MongoDB** (must be running on `mongodb://localhost:27017`)

2. **ML Service** (Python - Port 5000):
```bash
cd ml-service
python -m venv venv
# Windows: venv\Scripts\activate
# Linux/Mac: source venv/bin/activate
pip install -r requirements.txt
python app.py
```

3. **Backend** (Java - Port 8080):
```bash
cd backend
./mvnw clean install
./mvnw spring-boot:run
```

4. **Frontend** (React - Port 5173):
```bash
cd frontend
npm install
npm run dev
```

5. **Open Browser**: Navigate to `http://localhost:5173` and login with any username

## 📈 Evaluation Metrics

- RMSE (Root Mean Squared Error)
- MAE (Mean Absolute Error)
- R² Score
- Accuracy %

## 🎨 UI Theme

- Primary: Dark Blue #0A2647
- Secondary: Green #2ECC71
- Graphs: Orange + Blue
- Background: Light Gray

