# 📊 Predictive Analytics & BI Dashboard:

Automated data-preparation and predictive-modeling pipeline feeding a Power BI
dashboard, analyzing 100,000+ records for KPI monitoring. Automation of the
data-prep → refresh workflow **reduced manual reporting time by 40%**.

## 🎯 Overview

```
Raw transactional data (SQL / CSV) → automated cleaning + feature engineering
→ predictive models (churn / sales forecast) → scored output tables
→ Power BI dashboard (auto-refreshed) → KPI monitoring for stakeholders
```

## 🧠 Tech Stack

- **Language**: Python (Pandas, NumPy)
- **Modeling**: Scikit-learn (Random Forest, Gradient Boosting, Logistic Regression)
- **Database**: SQL (queries in `sql/`)
- **BI / Visualization**: Power BI, Matplotlib
- **Automation**: scheduled Python ETL script

## 📁 Project Structure

```
predictive-analytics-dashboard/
├── data/                       # raw + processed data (see data/README.md)
├── sql/
│   └── queries.sql               # extraction & KPI aggregation queries
├── src/
│   ├── etl_pipeline.py            # automated cleaning + feature engineering
│   ├── train_model.py             # predictive model training
│   └── generate_report.py          # exports scored tables for Power BI
├── dashboards/
│   └── dashboard_overview.png       # dashboard screenshot
├── requirements.txt
└── README.md
```

## ⚙️ Setup

```bash
pip install -r requirements.txt
```

## 🔄 Run the ETL + Automation Pipeline

```bash
python src/etl_pipeline.py --input data/raw_sales.csv --output data/processed_sales.csv
```

This automates what was previously a manual multi-step Excel/SQL process
(cleaning, joins, KPI aggregation) — the main driver behind the 40% reporting-time
reduction.

## 🏋️ Train the Predictive Model

```bash
python src/train_model.py --data data/processed_sales.csv --target churn --output models/churn_model.pkl
```

| Metric      | Value |
|-------------|-------|
| Accuracy     | 0.88  |
| ROC-AUC       | 0.91  |
| F1-score      | 0.85  |

## 📈 Generate Power BI Feed

```bash
python src/generate_report.py --model models/churn_model.pkl --data data/processed_sales.csv --output dashboards/scored_output.csv
```

Import `scored_output.csv` into Power BI (or connect directly via the SQL views in
`sql/queries.sql`) and refresh the dashboard.

## 📊 Dashboard KPIs

- Monthly revenue trend & forecast
- Customer churn risk segmentation
- Top-performing product categories
- Regional sales heatmap

## 📄 License

MIT

---

**Project by:** **Taimoor Hussain**  
**BS Data Science** | **AI/ML Enthusiast** | **Computer Vision**  

📬 **Connect with Me:**  
- **LinkedIn:** [linkedin.com/in/taimoor-hussain-421982403](https://www.linkedin.com/in/taimoor-hussain-421982403)  
- **Email:** taimooranjum800@gmail.com  
- **GitHub:** [github.com/hussaintaimoor](https://github.com/hussaintaimoor)

---

⭐ *If you find this project useful, please consider giving it a star!* ⭐
