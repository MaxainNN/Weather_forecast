# Weather Prediction System

A comprehensive weather forecasting and analysis system built with Python, featuring machine learning predictions, interactive visualizations, and a weather prediction game.

## Features

- **Weather Data Management** - Sample weather data for 8 major cities worldwide (New York, London, Tokyo, Sydney, Dubai, Paris, Moscow, Rio de Janeiro)
- **ML-Based Predictions** - XGBoost models trained on historical data to predict future temperatures
- **Interactive Visualizations** - Dynamic dashboards using Plotly and Folium maps
- **7-Day Forecasts** - Temperature predictions with confidence intervals
- **Weather Insights** - Comfort index calculation and clothing recommendations
- **Weather Prediction Game** - Interactive game to test your weather prediction skills

## Requirements

```
langchain-google-genai
faiss-cpu
langchain
datasets
python-dotenv
pandas
numpy
matplotlib
seaborn
plotly
plotly_express
geopy
folium
geopandas
scikit-learn
xgboost
requests
beautifulsoup4
huggingface_hub
```

## Usage

1. Open `Weather_prediction.ipynb` in Jupyter Notebook or JupyterLab
2. Run cells sequentially to:
   - Install dependencies
   - Initialize the weather prediction system
   - Set your location for personalized forecasts
   - View interactive weather visualizations
   - Generate 7-day forecasts
   - Play the weather prediction game

## Main Components

### WeatherPredictionSystem Class

The core class providing:

- `train_prediction_models()` - Train XGBoost models for each city
- `predict_weather(city, days_ahead)` - Generate temperature predictions
- `set_user_location(city)` - Set location for personalized forecasts
- `get_weather_insights(city)` - Get weather statistics and recommendations
- `calculate_comfort_index(temp, humidity)` - Calculate comfort score (0-100)
- `generate_recommendation(temp, conditions)` - Get clothing suggestions

### Visualizations

- **Global Temperature Map** - Interactive scatter geo map
- **Temperature Comparison** - Bar charts comparing cities
- **Weather Conditions Distribution** - Pie chart of current conditions
- **Historical Temperature Trends** - Line graphs of past 30 days
- **Interactive Folium Map** - Clickable markers with weather details and heatmap
- **7-Day Forecast Charts** - Temperature predictions with confidence bands
- **Analytics Dashboard** - Temperature distribution, humidity correlation, wind analysis

## Model Performance

The system trains individual XGBoost models for each city, reporting:
- **MAE** (Mean Absolute Error) - Average prediction error in degrees Celsius
- **R-squared** - Model fit quality score

## License

This project is for educational purposes.
