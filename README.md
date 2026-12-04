# Country-Level CO2 Emissions Prediction

A machine learning project that predicts country-level CO2 emissions using historical data from Our World in Data.

## Features

- Automated data ingestion and cleaning
- Exploratory Data Analysis (EDA) visualizations
- Comparison of Mean Baseline, Linear Regression, and Random Forest models
- Flask API for country-specific and aggregate predictions
- Request count, error count, and latency monitoring
- File-based application logging
- Automated testing using pytest

## Technology Stack

- Python
- pandas and NumPy
- scikit-learn
- Matplotlib
- Flask
- pytest
- joblib

## Project Setup (Windows)

Run the following commands from the project root directory.

**1. Create a virtual environment**

```bash
python -m venv .venv
```

**2. Activate the virtual environment**

```powershell
.\.venv\Scripts\Activate.ps1
```

**3. Install dependencies**

```bash
python -m pip install -r requirements.txt
```

## Run the Project

### 1. Download and Prepare the Dataset

```bash
python -m src.data_ingestion
```

The cleaned dataset is saved to `data/cleaned_co2.csv`.

### 2. Train and Compare Models

```bash
python -m src.train_model
```

The training script compares a Mean Baseline, Linear Regression, and Random Forest model.

The selected model and evaluation metrics are saved under `artifacts/`, while generated charts are stored in `visualizations/`.

### 3. Start the API

```bash
python -m src.app
```

Open the following URL to check API health:

`http://127.0.0.1:5000/health`

Keep the API terminal open while sending requests from another terminal.

## API Usage

The prediction endpoint uses HTTP POST requests with JSON input.

### Predict Emissions for a Specific Country

PowerShell example:

```powershell
$body = @{
    country = "India"
    year = 2030
} | ConvertTo-Json

Invoke-RestMethod `
    -Uri "http://127.0.0.1:5000/predict" `
    -Method Post `
    -ContentType "application/json" `
    -Body $body
```

### Predict Aggregate Emissions for All Countries

```powershell
$body = @{
    country = "all"
    year = 2030
} | ConvertTo-Json

Invoke-RestMethod `
    -Uri "http://127.0.0.1:5000/predict" `
    -Method Post `
    -ContentType "application/json" `
    -Body $body
```

### Available API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Checks API, data, and model availability |
| GET | `/countries` | Lists available countries |
| GET | `/metrics` | Returns request counts, errors, and latency statistics |
| POST | `/predict` | Predicts emissions for a country or aggregate |

The prediction endpoint accepts years from 1800 through 2200. Invalid input returns HTTP 400.

## Model Evaluation

The current recorded random train/test split produced the following results:

| Model | RMSE | MAE | R2 |
|---|---:|---:|---:|
| Mean Baseline | 561.82 | 286.26 | -0.039 |
| Linear Regression | 138.31 | 35.18 | 0.937 |
| Random Forest | 36.48 | 9.62 | 0.996 |

Lower RMSE and MAE values indicate better performance, while a higher R2 score generally indicates a better fit.

These results are based on the current test split.

## Visualizations

Generated charts are stored in the `visualizations/` directory:

- `eda_co2_distribution.png`
- `eda_emissions_by_year.png`
- `actual_vs_predicted.png`
- `model_vs_baseline.png`

## Automated Tests

Run the test suite using:

```bash
python -m pytest -q
```

The current test suite contains nine passing tests covering:

- API behavior
- Prediction responses
- Model pipeline behavior
- Request metrics
- Test logging

## Data Source and Limitations

**Dataset:** Our World in Data CO2 and Greenhouse Gas Emissions.

**Source:** https://github.com/owid/co2-data

Review the source dataset's current license and terms and retain appropriate attribution.

Future predictions hold the latest known population and GDP values constant unless overridden for a single-country prediction.

The outputs are illustrative model estimates, not official forecasts.
