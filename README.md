# Used Car Price Prediction

A professional data science project designed to estimate the market value of used vehicles using real-world automotive data.

## Project Overview
This project showcases a comprehensive machine learning workflow for predicting used car prices, from raw data exploration to model evaluation. The goal is to create a reliable pricing tool to support business decisions in the used car market.

## Importance of This Project
Accurate vehicle pricing is critical in the automotive market, as it directly impacts:
- customer confidence,
- sales conversion,
- inventory valuation,
- and business profitability.

This project demonstrates how data science can transform historical listings into a practical predictive model.

## Summary
This project reflects strong analytical thinking, practical machine learning expertise, and the ability to transform complex, real-world data into a useful predictive solution. It is an excellent example of applied data science with a clear business impact.

## Implementation
- Data cleaning and preprocessing
- Handling missing values
- Outlier detection and filtering
- Feature engineering and categorical value standardization
- Exploratory data analysis (EDA)
- Comparison of multiple regression models
- Evaluation of prediction quality and model suitability

## Dataset
The project utilizes a large automotive industry dataset with over 354,000 records and 16 original features, including:
- Make
- Model
- Vehicle type
- Year of registration
- Mileage
- Horsepower
- Fuel type
- Transmission
- Price

## Demonstrated skills
This project highlights key data science and machine learning skills highly valued by recruiters:
- Python programming
- Pandas and NumPy for data manipulation
- Matplotlib and Plotly for visualization
- Scikit-learn for modeling and evaluation
- Experience with Advanced regressors such as LightGBM, XGBoost, and CatBoost
- Data cleaning and business-oriented problem-solving solution

## Technical Workflow
1. Load and inspect the vehicle dataset
2. Clean invalid or inconsistent records
3. Analyze distributions and identify outliers
4. Prepare features for model training
5. Train and compare multiple regression models
6. Evaluate the best-performing approach for price prediction

## Expected Commercial Value
This type of solution can be used to:
- estimate resale prices faster,
- improve price consistency,
- provide customers with instant valuation information,
- and reduce manual decision-making in used car sales.

## Project Structure
```
used-car-price-prediction/
├── data/
│   └── car_data.csv
├── .gitignore                              # Archivo para excluir carpetas temporales
├── used_car_price_analysis.ipynb           # Análisis, modelado y entrenamiento con CatBoost
├── README.md                               # Descripción del proyecto (este archivo)
└── requirements.txt                        # Librerías necesarias (pandas, catboost, etc.)
```

## Installation and Use

Follow these steps to replicate the project in your local environment:

1. **Clone the repository:**
```
git clone https://github.com/cristianguerrero-ds/used-car-price-prediction
cd used-car-price-prediction
```

2. **Create a virtual environment (Recommended):**
```tap
python -m venv venv

# On Windows (Git Bash):
source venv/Scripts/activate
```

3. **Install dependencies:**
```tap
pip install -r requirements.txt
```

## Conclusion
This workbook is not only a technical exercise but also a solid demonstration of how data-driven solutions can solve a real-world market problem in the automotive sector.
