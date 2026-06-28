# Model Training Guide - Step by Step

## Problem: No .pkl file in models directory

If `ml-service/models/random_forest_model.pkl` file doesn't exist, you need to train the model first.

## Solution: Train the Model

### Step 1: Generate or Prepare Dataset

**Option A: Generate Synthetic Dataset (Recommended for Testing)**

```bash
cd ml-service
python generate_dataset.py
```

This will create `energy_consumption_dataset.csv` in the `ml-service` directory.

**Option B: Use Your Own Dataset**

Make sure your CSV has these columns:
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

### Step 2: Start All Services

Make sure these are running:

1. **MongoDB** - Running on port 27017
2. **ML Service** - Running on port 5000
   ```bash
   cd ml-service
   venv\Scripts\activate  # Windows
   python app.py
   ```
3. **Backend** - Running on port 8080
   ```bash
   cd backend
   mvn spring-boot:run
   ```
4. **Frontend** - Running on port 5173
   ```bash
   cd frontend
   npm run dev
   ```

### Step 3: Train Model Through Admin Portal

1. **Open Browser**: Go to `http://localhost:5173`

2. **Login as Admin**:
   - Click "Register" tab
   - Create account with role "Admin"
   - Or login if already registered

3. **Upload Dataset**:
   - Go to "Dataset Upload" tab
   - Click "Choose File"
   - Select your CSV file (e.g., `energy_consumption_dataset.csv`)
   - Click "Upload Dataset"
   - Wait for success message

4. **Train Model**:
   - Go to "Model Training" tab
   - You'll see your uploaded dataset
   - Click "Train Model" button next to your dataset
   - Wait for training to complete (1-2 minutes)
   - You'll see success message

5. **Verify Training**:
   - Check ML service terminal - should show "Models trained successfully"
   - Check `ml-service/models/` directory - should have `random_forest_model.pkl`
   - Go to "Accuracy Comparison" tab - should show metrics

### Step 4: Verify Model File Created

**Check in ML Service Terminal:**
```
Training Random Forest...
Training ARIMA...
Models trained successfully!
```

**Check File System:**
```bash
cd ml-service
dir models  # Windows
ls models   # Linux/Mac
```

You should see:
- `random_forest_model.pkl`
- `arima_model.pkl` (optional)

### Step 5: Now Try Prediction

After model is trained:
1. Logout from Admin portal
2. Login as "Industry User"
3. Go to "Energy Forecast" tab
4. Fill in the parameters
5. Click "Predict Energy Consumption"
6. Should work now! ✅

## Troubleshooting

### Training Fails
- Check ML service is running on port 5000
- Check dataset file path is correct
- Check dataset has all required columns
- Check ML service terminal for errors

### Model File Not Created
- Check `ml-service/models/` directory exists
- Check file permissions
- Check ML service has write access
- Retry training

### Prediction Still Fails After Training
- Restart ML service (to load the model)
- Check model file exists: `ml-service/models/random_forest_model.pkl`
- Check ML service logs for errors

## Quick Test

After training, test the model:

```bash
# In ML service terminal, you should see:
# "Model loaded successfully!" when making predictions
```

Or check health endpoint:
```bash
curl http://localhost:5000/health
```

Should return:
```json
{
  "status": "healthy",
  "model_loaded": true
}
```

