# 🧠 ML Classification Model Training

> *Train, compare, and understand machine learning models — without writing a single line of code.*

A Streamlit app that lets you upload your data, clean it, train multiple classification models side by side, and generate professional reports — all through a clean, interactive UI.

---

## 🚀 Quick Start

```bash
# Clone the repo
git clone https://github.com/Bilal-Ahmad-5/ML-Classification-Model-Training.git
cd classification-model-builder

# Set up environment
python -m venv venv
source venv/bin/activate        # macOS/Linux
venv\Scripts\activate           # Windows

# Install dependencies
pip install -r requirements.txt
```

Create a `.env` file:

```
DATABASE_URL=sqlite:///data.db
```

Then launch the app:

```bash
streamlit run app.py
```

---

## ✨ What It Does

| Step | Description |
|------|-------------|
| 📁 **Upload Data** | Load any CSV or Excel file and explore it instantly |
| 🧹 **Clean & Preprocess** | Handle missing values, scale features, encode categories |
| ⚙️ **Engineer Features** | Add, remove, or select the features that matter |
| 🤖 **Train Models** | Run 6 algorithms in parallel and compare results |
| 📊 **Evaluate** | Accuracy, F1, ROC-AUC, confusion matrices, and more |
| 📄 **Export Reports** | Generate stakeholder-ready summaries automatically |

---

## 🤖 Supported Models

Logistic Regression · Decision Tree · Random Forest · Gradient Boosting · SVM · KNN

All trained and compared side by side in one run. Optional **GridSearchCV** hyperparameter tuning available.

---

## 📊 Visual Insights

- Correlation heatmaps
- Class distribution plots
- Feature importance rankings
- ROC and Precision-Recall curves
- Confusion matrices

---

## 🧰 Tech Stack

| Layer | Tools |
|-------|-------|
| **UI** | Streamlit |
| **ML** | scikit-learn |
| **Data** | pandas, numpy |
| **Charts** | Plotly, Matplotlib, Seaborn |
| **Storage** | SQLAlchemy (SQLite / PostgreSQL) |

---

## 💡 Example Use Cases

- Benchmark 6 classifiers on your dataset in minutes
- Build performance comparison reports for business presentations
- Explore feature importance visually — no coding required
- Save and reload datasets and model results for ongoing analysis

---

## 🔮 What's Coming Next

- AutoML pipeline support
- XGBoost and LightGBM integration
- Model explainability with SHAP / LIME
- PDF and Excel report exports

---

## 🤝 Contributing

Fork it, improve it, open a pull request. All contributions welcome.

---

## 📄 License

MIT — free to use, modify, and build upon.
