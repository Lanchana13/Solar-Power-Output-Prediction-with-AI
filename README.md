# ☀️ Solar Power Output Prediction with AI

A machine learning system that predicts horizontal photovoltaic (PV) power output 
across 12 real-world solar sites using Random Forest, LightGBM, and KNN models. 
Built on the Pasion et al. dataset with full EDA, feature engineering, and hyperparameter tuning.

## ✨ Highlights

- **Multi-site prediction** — Models trained and evaluated across 12 individual solar sites
- **3 ML models compared** — Random Forest, LightGBM, and KNN
- **Hyperparameter tuning** — RandomizedSearchCV for optimal model performance
- **Deep EDA** — Correlation heatmaps, site-level vs fleet-level analysis
- **Feature importance** — Ranked input features by predictive power
- **Key insight** — Site-level models outperform fleet-level models due to location-specific weather patterns

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core language |
| Pandas, NumPy | Data manipulation |
| scikit-learn | Random Forest, KNN, tuning |
| LightGBM | Gradient boosting model |
| Matplotlib, Seaborn | EDA and visualizations |
| Jupyter Notebook | Analysis and reporting |

## 📁 Project Structure
```
solar-power-prediction/
├── solar knn.ipynb           # KNN model — training & evaluation
├── solar lgbm.ipynb          # LightGBM model — training & evaluation
├── solar rf.ipynb            # Random Forest — training, tuning & evaluation
├── Pasion et al dataset.csv  # Real-world solar dataset (12 sites)
├── Solar.pdf                 # Project report
└── Solar energy.pptx.pdf     # Project presentation
```

## 📊 Models & Evaluation

Each notebook covers:
- Data loading and preprocessing
- Exploratory Data Analysis (correlation heatmaps per site)
- Feature engineering (season encoding, site location encoding)
- Model training with cross-validation
- Hyperparameter tuning via `RandomizedSearchCV`
- Evaluation: R², MAE, RMSE, MAPE
- Feature importance ranking

## 🔍 Key Findings

- **Ambient temperature and humidity** correlation with power output improves significantly at site level vs fleet level
- **Wind speed** correlation with power changes sign between site-level and fleet-level data — site-specific models are essential
- **Altitude and pressure** are perfectly correlated and can be treated as a single feature
- Site-specific encoding (location, season) meaningfully improves model accuracy

## 📄 Dataset

**Pasion et al. dataset** — Real-world horizontal PV power measurements across 12 geographic sites, including weather features: ambient temperature, humidity, wind speed, altitude, pressure, and irradiance.

## ⚙️ Setup & Installation
```bash
# 1. Clone the repository
git clone https://github.com/Lanchana13/Solar-Power-Output-Prediction-with-AI.git
cd Solar-Power-Output-Prediction-with-AI

# 2. Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install pandas numpy scikit-learn lightgbm matplotlib seaborn jupyter

# 4. Launch notebooks
jupyter notebook
```

## 📄 License

MIT
