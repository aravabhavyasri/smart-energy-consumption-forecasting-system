# System Architecture - Smart Energy Consumption Forecasting System

## Overview

This system implements a comprehensive energy consumption forecasting solution using Random Forest (primary model) and ARIMA (baseline comparison) algorithms.

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                    React Frontend (Port 5173)                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ Admin Portal │  │Data Scientist│  │Industry User │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            │
                            │ HTTP/REST
                            ▼
┌─────────────────────────────────────────────────────────────┐
│          Spring Boot Backend (Port 8080)                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Controllers │  │   Services   │  │ Repositories │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
         │                                    │
         │                                    │
         ▼                                    ▼
┌─────────────────────┐          ┌─────────────────────┐
│     MongoDB         │          │  Python ML Service  │
│   (Port 27017)      │          │     (Port 5000)     │
│                     │          │                     │
│ - users             │          │ - Random Forest      │
│ - datasets          │          │ - ARIMA              │
│ - training_logs     │          │ - Model Training    │
│ - model_metrics     │          │ - Predictions       │
│ - predictions       │          │                     │
└─────────────────────┘          └─────────────────────┘
```

## Component Details

### 1. Frontend (React + Vite)

**Technology**: React 18, React Router, Recharts, Axios

**Portals**:
- **Admin Portal**: Dataset management, model training, accuracy comparison
- **Data Scientist Portal**: Visualizations, feature importance, training logs, metrics
- **Industry User Portal**: Input parameters, forecast viewing, report downloads

**Key Features**:
- Role-based access control
- Real-time data visualization
- PDF/CSV report generation
- Responsive UI with dark blue theme

### 2. Backend (Spring Boot)

**Technology**: Spring Boot 3.2, Spring Data MongoDB, WebFlux

**Key Components**:
- **Controllers**: REST API endpoints
  - `DatasetController`: Dataset upload and management
  - `ModelController`: Model training and metrics
  - `PredictionController`: Energy consumption predictions
- **Services**: Business logic
  - `MLService`: Communication with Python ML service
  - `DatasetService`: Dataset file handling
- **Repositories**: MongoDB data access
  - User, Dataset, TrainingLog, ModelMetrics, Prediction repositories

**API Endpoints**:
- `POST /api/dataset/upload` - Upload CSV dataset
- `GET /api/dataset/all` - Get all datasets
- `POST /api/model/train` - Train models
- `GET /api/model/metrics` - Get model metrics
- `GET /api/model/metrics/comparison` - Compare ARIMA vs RF
- `POST /api/predict` - Make prediction
- `GET /api/predict/history/{userId}` - Get prediction history

### 3. ML Service (Python Flask)

**Technology**: Flask, scikit-learn, statsmodels, pandas, numpy

**Models**:
- **Random Forest Regressor**: Primary model (n_estimators=100, max_depth=20)
- **ARIMA**: Baseline comparison model (order=(5,1,0))

**Endpoints**:
- `POST /train` - Train both models
- `POST /predict` - Make prediction using Random Forest
- `GET /metrics` - Get model metrics
- `GET /feature-importance` - Get feature importance scores

**Workflow**:
1. Load dataset from file path
2. Feature engineering and preprocessing
3. Train-test split (80-20)
4. Train Random Forest model
5. Train ARIMA model (baseline)
6. Calculate metrics (RMSE, MAE, R², Accuracy)
7. Save models using joblib
8. Return metrics and feature importance

### 4. Database (MongoDB)

**Collections**:

1. **users**: User accounts and roles
   ```json
   {
     "id": "string",
     "username": "string",
     "email": "string",
     "role": "ADMIN|DATA_SCIENTIST|INDUSTRY_USER",
     "createdAt": "datetime"
   }
   ```

2. **datasets**: Uploaded dataset metadata
   ```json
   {
     "id": "string",
     "filename": "string",
     "filePath": "string",
     "recordCount": "number",
     "uploadedBy": "string",
     "status": "UPLOADED|PROCESSING|READY"
   }
   ```

3. **training_logs**: Model training history
   ```json
   {
     "id": "string",
     "datasetId": "string",
     "modelType": "RANDOM_FOREST|ARIMA",
     "status": "IN_PROGRESS|COMPLETED|FAILED",
     "metrics": "object",
     "trainingStartedAt": "datetime"
   }
   ```

4. **model_metrics**: Model performance metrics
   ```json
   {
     "id": "string",
     "modelType": "RANDOM_FOREST|ARIMA",
     "rmse": "number",
     "mae": "number",
     "r2": "number",
     "accuracy": "number"
   }
   ```

5. **predictions**: User predictions
   ```json
   {
     "id": "string",
     "userId": "string",
     "predictedLoad": "number",
     "model": "RandomForest|ARIMA",
     "accuracy": "number",
     "inputFeatures": "object",
     "createdAt": "datetime"
   }
   ```

## Data Flow

### Training Flow
1. Admin uploads CSV dataset → Backend stores metadata in MongoDB
2. Admin triggers training → Backend calls Python ML service
3. ML service loads dataset, trains models, calculates metrics
4. ML service returns metrics → Backend stores in MongoDB
5. Frontend displays metrics and comparison charts

### Prediction Flow
1. Industry User inputs parameters → Frontend sends to Backend
2. Backend calls Python ML service with features
3. ML service loads trained model, makes prediction
4. ML service returns prediction → Backend stores in MongoDB
5. Frontend displays prediction and updates history

## ML Model Details

### Random Forest Regressor
- **Algorithm**: Ensemble of decision trees
- **Hyperparameters**:
  - n_estimators: 100
  - max_depth: 20
  - random_state: 42
- **Features**: 9 features (hour, day, month, day_of_week, temperature, humidity, is_weekend, previous_hour_load, previous_day_load)
- **Target**: energy_consumption (kWh)

### ARIMA Model
- **Type**: AutoRegressive Integrated Moving Average
- **Order**: (5, 1, 0) - AR(5), I(1), MA(0)
- **Purpose**: Baseline comparison to demonstrate Random Forest superiority
- **Input**: Time series of energy_consumption values

### Evaluation Metrics
- **RMSE**: Root Mean Squared Error (lower is better)
- **MAE**: Mean Absolute Error (lower is better)
- **R²**: Coefficient of Determination (higher is better, max 1.0)
- **Accuracy**: Percentage accuracy calculated as (1 - RMSE/mean) * 100

## Security Considerations

- Role-based access control (Admin, Data Scientist, Industry User)
- CORS configuration for frontend-backend communication
- File upload validation (CSV only)
- Input validation on prediction parameters

## Scalability Considerations

- Microservice architecture (separate ML service)
- Stateless backend design
- MongoDB horizontal scaling capability
- Model persistence using joblib
- Async training support (can be extended)

## Future Enhancements

- User authentication and authorization
- Real-time model retraining
- Batch prediction support
- Advanced feature engineering
- Model versioning
- API rate limiting
- Docker containerization
- Kubernetes deployment

