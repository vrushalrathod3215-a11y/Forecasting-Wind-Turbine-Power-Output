# Forecasting-Wind-Turbine-Power-Output
**Forecasting Wind Turbine Power Output** is a machine learning project that predicts turbine power generation using wind and weather data. It helps improve renewable energy planning and grid efficiency.
Here is a **professional GitHub README.md** for your project. You can copy-paste this directly into your GitHub repository.

---

# 🌬️ Forecasting Wind Turbine Power Output Using Machine Learning

## 📌 Project Overview

This project predicts the electrical power output of a wind turbine using machine learning techniques and SCADA (Supervisory Control and Data Acquisition) data. The system analyzes environmental and turbine operational parameters such as wind speed, wind direction, and theoretical power to accurately forecast active power generation.

Accurate wind power prediction helps improve renewable energy management, grid stability, and wind farm efficiency.

---

## 🎯 Objectives

* Analyze wind turbine SCADA dataset
* Perform data preprocessing and feature engineering
* Visualize relationships between wind speed and power output
* Train machine learning models (including XGBoost)
* Evaluate model performance using standard metrics
* Predict wind turbine power output accurately

---

## 📂 Project Structure

```
Forecasting_Wind_Turbine_Power_Output/
│
├── data/
│   └── WindTurbine_Data.csv
│
├── models/
│   ├── wind_power_model.pkl
│   ├── preprocess_input.pkl
│   └── model_metadata.pkl
│
├── WindTurbine_Prediction_AICTE.ipynb
│
└── Wind_Turbine_Scada_Dataset.csv
```

---

## 📊 Input Features

The model uses the following input parameters:

* Wind Speed (m/s)
* Wind Direction (°)
* Theoretical Power Curve (kW)
* Engineered Features:

  * Wind Speed Cubed
  * Rolling Wind Speed

---

## 🎯 Output

* LV ActivePower (kW) → Predicted wind turbine power output

---

## 🤖 Machine Learning Model Used

* XGBoost Regressor
* Feature Engineering
* Correlation Analysis
* Data Visualization

---

## 📈 Evaluation Metrics

The model performance is evaluated using:

* MAE (Mean Absolute Error)
* RMSE (Root Mean Squared Error)
* R² Score (Accuracy Measure)

---

## 📊 Visualization

The project includes:

* Wind Speed vs Power Output graph
* Theoretical vs Actual Power Curve
* Correlation Heatmap
* Feature importance analysis

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* XGBoost
* Jupyter Notebook

---

## 🚀 How to Run the Project

### Step 1: Clone Repository

```bash
git clone https://github.com/your-username/Forecasting_Wind_Turbine_Power_Output.git
```

### Step 2: Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost
```

### Step 3: Run Notebook

Open:

```
WindTurbine_Prediction_AICTE.ipynb
```

Run all cells.

---

## 🌍 Applications

* Wind farm performance optimization
* Renewable energy forecasting
* Smart grid management
* Energy planning and analysis

---

## 📌 Future Improvements

* Real-time prediction using live weather data
* Deep learning models (LSTM)
* Deployment using Streamlit or Flask
* Integration with IoT systems

---

## 👨‍💻 Author

**Vrushal Rathod**
Machine Learning & AI Enthusiast
India

---

If you want, I can also give:

* ⭐ Professional GitHub description (1 line)
* ⭐ Topics/tags for GitHub
* ⭐ LinkedIn project description
* ⭐ Resume project description (very important for placements)
