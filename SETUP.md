# Setup Guide - Smart Energy Consumption Forecasting System

## Prerequisites

1. **Java 17+** - Download from [Oracle](https://www.oracle.com/java/technologies/downloads/) or use OpenJDK
2. **Node.js 18+** - Download from [nodejs.org](https://nodejs.org/)
3. **Python 3.9+** - Download from [python.org](https://www.python.org/downloads/)
4. **MongoDB 6.0+** - Download from [mongodb.com](https://www.mongodb.com/try/download/community)

## Step-by-Step Setup

### 1. MongoDB Setup

1. Install MongoDB Community Edition
2. Start MongoDB service:
   ```bash
   # Windows
   net start MongoDB
   
   # Linux/Mac
   sudo systemctl start mongod
   ```
3. Verify MongoDB is running on `mongodb://localhost:27017`

### 2. Python ML Service Setup

**IMPORTANT: ML Service must be running for predictions to work!**

```bash
cd ml-service

# Create virtual environment
python -m venv venv

# Activate virtual environment
# Windows:
venv\Scripts\activate
# Linux/Mac:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Generate sample dataset (optional)
python generate_dataset.py

# Start ML service (keep this terminal open!)
python app.py
```

The ML service will run on `http://localhost:5000`

**Note:** Keep this service running in a separate terminal window while using the application. The service must be running for:
- Model training
- Making predictions
- Viewing metrics

### 3. Java Backend Setup

```bash
cd backend

# Build the project (requires Maven)
# If you don't have Maven installed, download Maven wrapper:
# Windows: Use Git Bash or PowerShell    (not working)
./mvnw clean install

# Run the application (not working)
./mvnw spring-boot:run


#this only work here in cmd
mvn spring-boot:run

```

The backend will run on `http://localhost:8080`

**Note**: If `mvnw` doesn't work on Windows, you can:
1. Install Maven separately
2. Use `mvn` instead of `./mvnw`

### 4. React Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Start development server
npm run dev
```

The frontend will run on `http://localhost:5173`

## Quick Start Workflow

1. **Start MongoDB** (if not running as a service)mvn spring-boot:run
2. **Start ML Service**: `cd ml-service && python app.py`
3. **Start Backend**: `cd backend && ./mvnw spring-boot:run`
4. **Start Frontend**: `cd frontend && npm run dev`
5. **Open Browser**: Navigate to `http://localhost:5173`
6. **Login**: Use any username and select a role (Admin, Data Scientist, or Industry User)

## First-Time Usage

1. **Login as Admin**
2. **Upload Dataset**: Go to "Dataset Upload" tab and upload a CSV file with the following columns:
   - timestamp, hour, day, month, day_of_week, temperature, humidity, is_weekend, previous_hour_load, previous_day_load, energy_consumption
3. **Train Model**: Go to "Model Training" tab and click "Train Model" on your uploaded dataset
4. **View Comparison**: Check "Accuracy Comparison" tab to see ARIMA vs Random Forest metrics
5. **Switch to Industry User**: Logout and login as "Industry User" to make predictions

## Dataset Format

Your CSV file should have these columns:
```
timestamp,hour,day,month,day_of_week,temperature,humidity,is_weekend,previous_hour_load,previous_day_load,energy_consumption
2023-01-01 00:00:00,0,1,1,0,15.5,65.0,0,1200.0,1150.0,1180.5
```

You can use the `generate_dataset.py` script to create a sample dataset.

## Troubleshooting

### ML Service not starting
- Check if port 5000 is available
- Verify Python version: `python --version` (should be 3.9+)
- Check if all dependencies are installed: `pip list`

### Backend not starting
- Check if port 8080 is available
- Verify Java version: `java -version` (should be 17+)
- Check MongoDB connection in `application.properties`

### Frontend not starting
- Check if port 5173 is available
- Verify Node.js version: `node --version` (should be 18+)
- Delete `node_modules` and run `npm install` again

### MongoDB connection issues
- Verify MongoDB is running: `mongosh` or `mongo`
- Check connection string in `application.properties`
- Ensure MongoDB is accessible on `localhost:27017`

## API Endpoints

### ML Service (Python - Port 5000)
- `GET /health` - Health check
- `POST /train` - Train models
- `POST /predict` - Make predictions
- `GET /metrics` - Get model metrics
- `GET /feature-importance` - Get feature importance

### Backend (Java - Port 8080)
- `POST /api/dataset/upload` - Upload dataset
- `GET /api/dataset/all` - Get all datasets
- `POST /api/model/train` - Train model
- `GET /api/model/metrics` - Get metrics
- `GET /api/model/metrics/comparison` - Get comparison
- `POST /api/predict` - Make prediction
- `GET /api/predict/history/{userId}` - Get prediction history

