# Cairo Weather Forecasting — End-to-End Time-Series Project

An end-to-end time-series data science and web deployment project for forecasting daily average temperature (`T2M`) in **Cairo, Egypt**, combining **API Data Acquisition & EDA**, **Time-Series Preprocessing & SARIMAX Forecasting**, and a **Django Web Application**.

> **Note:** This repository unifies the three individual project tasks with preserved Git commit history:
> - Task 1 ([`Task-1-Weather-Time-Series-EDA`](https://github.com/mo7amed3ali/Task-1-Weather-Time-Series-EDA)) → `01_eda/`
> - Task 5 ([`Task-5-Time-Series-Preprocessing-Forecasting`](https://github.com/mo7amed3ali/Task-5-Time-Series-Preprocessing-Forecasting)) → `02_forecasting/`
> - Task 6 ([`Task_6_Weather-Forecast-Web-App`](https://github.com/mo7amed3ali/Task_6_Weather-Forecast-Web-App)) → `03_web_app/`

---

## Repository Structure

```text
cairo-weather-forecasting/
│
├── 01_eda/
│   ├── task1.ipynb
│   ├── cairo_weather_prepared.csv
│   ├── cairo_weather_raw.json
│   ├── summary.md
│   └── README.md
│
├── 02_forecasting/
│   ├── Task_5_Time_Series_Preprocessing_Forecasting.ipynb.ipynb
│   └── README.md
│
├── 03_web_app/
│   ├── manage.py
│   ├── sarimax_weather_model.pkl
│   ├── Task_6.ipynb
│   ├── weather/
│   ├── weather_project/
│   ├── templates/
│   │   └── weather/
│   │       └── home.html
│   ├── .gitignore
│   └── README.md
│
├── .gitignore
└── README.md
```

---

## Project Stages

### 1. Data Acquisition & Exploratory Data Analysis (`01_eda/`)
- Collected **3,653 daily weather observations** (2016–2025) for Cairo, Egypt via the **NASA POWER API**.
- Analyzed temperature, relative humidity, wind speed, and precipitation using STL decomposition and stationarity testing (ADF statistic `-4.2619`, p-value `0.000517`).

### 2. Time-Series Preprocessing & Forecasting (`02_forecasting/`)
- Prepared daily `T2M` series with ADF/KPSS stationarity checks, ACF/PACF diagnostics, and chronological train/test splitting.
- Built and evaluated **ARIMA** and **SARIMAX with Fourier seasonal features** against a **Seasonal Naive** baseline:

| Model | MAE (°C) | RMSE (°C) |
| --- | ---: | ---: |
| Seasonal Naive Baseline | 2.2851 | 2.9134 |
| **SARIMAX + Fourier Features** | **1.6093** | **2.1624** |

### 3. Django Weather Forecast Web App (`03_web_app/`)
- Built a **Django** application serving the pre-trained `SARIMAX(1, 0, 1)` model (`sarimax_weather_model.pkl`, trained on 2016–2023 data with `K = 3` Fourier seasonal features).
- Predicts Cairo daily average temperature (`T2M`) with **95% confidence intervals** for dates between `2024-01-01` and `2025-12-31`.

---

## Running the Django Web App Locally

```bash
git clone https://github.com/mo7amed3ali/cairo-weather-forecasting.git
cd cairo-weather-forecasting/03_web_app
python -m venv venv
# Windows PowerShell:
.\venv\Scripts\Activate
pip install django numpy pandas statsmodels
```

Generate and set `DJANGO_SECRET_KEY`:

```powershell
$env:DJANGO_SECRET_KEY = (python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())")
python manage.py migrate
python manage.py runserver
```

Then open:

```text
http://127.0.0.1:8000/
```

---

## Author

**Mohamed Ali**
- GitHub: [mo7amed3ali](https://github.com/mo7amed3ali)
