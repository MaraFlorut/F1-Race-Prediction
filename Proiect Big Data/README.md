# 🏎️ Big Data Project – Predicting Formula 1 Drivers' Performance

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)  
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)  
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)  
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)  
![Matplotlib](https://img.shields.io/badge/Matplotlib-005C5C?style=for-the-badge)  
![Seaborn](https://img.shields.io/badge/Seaborn-0099CC?style=for-the-badge)  

---

## 📖 Description
This project aims to **predict the number of points scored by a Formula 1 driver in a race** using regression models and machine learning algorithms.  

The dataset used is **Formula 1 World Championship (1950–2024)**, available on Kaggle.  

Developed as part of the **Big Data** course.  

---

## ⚙️ Main Steps

### 1️⃣ Data Selection & Preprocessing
- Datasets used: `results.csv`, `races.csv`, `constructors.csv`  
- Removed missing values and DNF (Did Not Finish) races  
- Removed negative values and data prior to 2015 (different scoring system)  
- Converted categorical variables (`constructor_name`, `circuitId`) into numeric codes (label encoding)  
- Defined sets:  
  - `X = [grid, team_encoded, circuit_encoded, year]`  
  - `y = points`  

### 2️⃣ Models Used
- **Linear Regression** – explains ~40% of variance (R² = 0.4), RMSE ≈ 5.7  
- **Random Forest** – best performing model, RMSE < 5, higher R²  
- **Decision Tree** – weakest model, RMSE ≈ 6.7, R² = 0.15  

### 3️⃣ Visualizations
- Actual vs Predicted points  
- Residuals distribution  
- Feature importance ranking  

---

## 📊 Results
- **Random Forest** achieved the best performance for predicting driver points.  
- Starting grid position (`grid`) is the most important predictive feature.  
- The model can estimate podium positions reasonably well, but does not account for unpredictable events (accidents, weather, technical failures).  

---

## 🛠️ Technologies Used
- **Python 3.x**  
- **Pandas, NumPy** – data processing  
- **Scikit-Learn, Statsmodels** – regression and ML models  
- **Matplotlib, Seaborn** – visualizations  

---

## 🚀 Local Setup
1. Clone the repository:  
   ```bash
   git clone https://github.com/username/bigdata-f1-prediction.git
   cd bigdata-f1-prediction
   ```
2. Create and activate a virtual environment:  
   ```bash
   python -m venv venv
   source venv/bin/activate   # Linux/Mac
   venv\Scripts\activate    # Windows
   ```
3. Install dependencies:  
   ```bash
   pip install -r requirements.txt
   ```
4. Run the analysis and training scripts:  
   ```bash
   python main.py
   ```

---

## 📌 Future Work
- Improve accuracy with advanced ensemble models (XGBoost, LightGBM)  
- Hyperparameter tuning (GridSearchCV, RandomizedSearchCV)  
- Include more variables (weather, driver stats, pit stops, etc.)  
- Deploy as a web application for real-time predictions  

---

## 👨‍🎓 Authors
- **Floruț Mara-Ștefania**  
- **Petrica Alexandru-Nicolae**  

---

## ⚠️ Copyright
© 2025 Floruț Mara-Ștefania & Petrica Alexandru-Nicolae.  
This project was developed for academic purposes as part of the Big Data course.  
Unauthorized reproduction, distribution, or commercial use of this project is strictly prohibited.  
