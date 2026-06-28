# Project Summary - Smart Energy Consumption Forecasting System

## Project Overview

This is a comprehensive **Data Science Project** that implements an energy consumption forecasting system using **Random Forest** (primary model) and **ARIMA** (baseline comparison). The system provides three distinct portals for different user roles and demonstrates end-to-end ML workflow from data ingestion to prediction.

## Key Features

### ✅ 4 Portals Implemented

1. **Admin Portal**
   - Dataset upload (CSV)
   - Model training trigger
   - Accuracy comparison (ARIMA vs Random Forest)
   - Training logs viewing
   - Dashboard with statistics

2. **Data Scientist Portal**
   - Feature importance visualization
   - Model metrics (RMSE, MAE, R², Accuracy)
   - Training logs
   - Dataset visualization capabilities

3. **Industry User Portal**
   - Input parameters for prediction
   - Real-time energy consumption forecast
   - Prediction history with graphs
   - PDF and CSV report downloads

4. **System/API Layer**
   - RESTful APIs (Java Spring Boot)
   - Model inference service (Python Flask)
   - MongoDB data persistence

## Technical Implementation

### Frontend (React + Vite)
- **Location**: `frontend/`
- **Port**: 5173
- **Features**:
  - Role-based routing
  - Recharts for data visualization
  - jsPDF for report generation
  - Dark blue theme (#0A2647) with green accents (#2ECC71)
  - Responsive design

### Backend (Spring Boot)
- **Location**: `backend/`
- **Port**: 8080
- **Features**:
  - REST API endpoints
  - MongoDB integration
  - File upload handling
  - ML service communication via WebFlux

### ML Service (Python Flask)
- **Location**: `ml-service/`
- **Port**: 5000
- **Models**:
  - **Random Forest Regressor**: Primary model (100 estimators, max_depth=20)
  - **ARIMA**: Baseline model (order=(5,1,0))
- **Features**:
  - Model training
  - Prediction inference
  - Metrics calculation
  - Feature importance extraction

### Database (MongoDB)
- **Collections**:
  - users
  - datasets
  - training_logs
  - model_metrics
  - predictions

## Dataset

### Required Features
- timestamp
- hour (0-23)
- day (1-31)
- month (1-12)
- day_of_week (0-6)
- temperature (°C)
- humidity (%)
- is_weekend (0 or 1)
- previous_hour_load (kWh)
- previous_day_load (kWh)
- energy_consumption (kWh) - **target variable**

### Dataset Generator
- **Script**: `ml-service/generate_dataset.py`
- Generates 365 days of synthetic hourly data
- Realistic patterns: daily cycles, weekend effects, seasonal variations

## ML Models

### Random Forest (Primary Model)
- **Type**: Ensemble learning
- **Algorithm**: Random Forest Regressor
- **Expected Accuracy**: ~97% (as per paper)
- **Advantages**: Handles non-linear patterns, feature importance

### ARIMA (Baseline)
- **Type**: Time series forecasting
- **Order**: (5, 1, 0)
- **Purpose**: Baseline comparison to demonstrate Random Forest superiority
- **Limitations**: Struggles with non-linear patterns

## Evaluation Metrics

All models are evaluated using:
- **RMSE**: Root Mean Squared Error
- **MAE**: Mean Absolute Error
- **R² Score**: Coefficient of Determination
- **Accuracy %**: Calculated as (1 - RMSE/mean) × 100

## Project Structure

```
AIML_12/
├── frontend/              # React application
│   ├── src/
│   │   ├── components/    # Portal components
│   │   ├── App.jsx
│   │   └── main.jsx
│   └── package.json
├── backend/               # Spring Boot application
│   ├── src/main/java/
│   │   └── com/energy/forecast/
│   │       ├── controller/
│   │       ├── service/
│   │       ├── repository/
│   │       └── model/
│   └── pom.xml
├── ml-service/            # Python ML service
│   ├── app.py            # Flask application
│   ├── generate_dataset.py
│   └── requirements.txt
├── README.md
├── SETUP.md
├── ARCHITECTURE.md
└── PROJECT_SUMMARY.md
```

## Quick Start

1. **Start MongoDB**: Ensure MongoDB is running on `localhost:27017`

2. **Start ML Service**:
   ```bash
   cd ml-service
   python -m venv venv
   venv\Scripts\activate  # Windows
   pip install -r requirements.txt
   python app.py
   ```

3. **Start Backend**:
   ```bash
   cd backend
   ./mvnw spring-boot:run
   ```

4. **Start Frontend**:
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

5. **Access Application**: Open `http://localhost:5173`

## Usage Workflow

1. **Login** as Admin
2. **Upload Dataset** (CSV format with required columns)
3. **Train Model** (triggers both ARIMA and Random Forest training)
4. **View Comparison** (see accuracy metrics for both models)
5. **Switch to Industry User** portal
6. **Input Parameters** (hour, day, temperature, etc.)
7. **Get Prediction** (energy consumption forecast)
8. **Download Reports** (PDF or CSV)

## Why This is a Data Science Project

✅ **Dataset Creation**: Synthetic data generation with realistic patterns  
✅ **Feature Engineering**: Temporal, weather, and historical features  
✅ **Statistical Model**: ARIMA for baseline comparison  
✅ **ML Model**: Random Forest for final deployment  
✅ **Evaluation Metrics**: RMSE, MAE, R², Accuracy  
✅ **Visualization**: Feature importance, metrics comparison, prediction graphs  
✅ **Real-world Application**: Energy consumption forecasting for industries

## Viva Preparation Points

1. **Architecture**: Explain the microservice architecture and data flow
2. **ML Models**: Discuss why Random Forest outperforms ARIMA
3. **Feature Engineering**: Explain each feature's importance
4. **Metrics**: Interpret RMSE, MAE, R² scores
5. **Real-world Impact**: How this helps industries reduce energy waste
6. **Scalability**: How the system can handle more data/users

## Notes

- The system uses a simplified authentication (username + role selection)
- For production, implement proper authentication (JWT, OAuth, etc.)
- Model files are saved in `ml-service/models/` directory
- Uploaded datasets are stored in `backend/uploads/datasets/`
- All predictions are logged in MongoDB for history tracking

