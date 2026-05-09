# High-Intensity-Strength-Training

# 🏋️ Workout Analysis & Prediction System

A Python-based fitness analytics project that analyzes gym workout logs, visualizes performance trends, tracks strength progression, and builds simple machine learning prediction models.

---

# 📌 Features

✅ Workout data preprocessing  
✅ Training volume calculation  
✅ Estimated 1RM calculation  
✅ Fatigue score analysis  
✅ Workout duration tracking  
✅ Strength progression visualization  
✅ Exercise-wise analytics  
✅ Machine learning prediction model  
✅ CSV summary export  
✅ Easy to extend for advanced fitness analytics

---

# 📂 Dataset Format

The project expects a CSV file with the following columns:

| Column | Description |
|---|---|
| title | Workout session name |
| start_time | Workout start timestamp |
| end_time | Workout end timestamp |
| exercise_title | Exercise name |
| superset_id | Superset grouping ID |
| set_index | Set number |
| set_type | Type of set |
| weight_kg | Weight used |
| reps | Repetitions performed |
| rpe | Rate of Perceived Exertion |

---

# 📄 Example Dataset

```csv
title,start_time,end_time,exercise_title,weight_kg,reps,rpe
Arms,"16 Apr 2026, 18:45","16 Apr 2026, 19:07","Bicep Curl (Barbell)",35,8,10
Legs,"8 Apr 2026, 18:35","8 Apr 2026, 18:52","Squat (Barbell)",85,7,10
```

---

# 🗂️ Project Structure

```bash
workout-analysis/
│
├── workout_analysis.py
├── workout_data.csv
├── workout_summary.csv
├── requirements.txt
└── README.md
```

---

# ⚙️ Installation

## 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/workout-analysis.git
cd workout-analysis
```

---

## 2️⃣ Create Virtual Environment (Optional)

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### Linux / macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

---

## 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

# 📦 Requirements

Create a `requirements.txt` file:

```txt
pandas
numpy
matplotlib
seaborn
scikit-learn
plotly
```

---

# ▶️ Running the Project

Place your dataset file:

```bash
workout_data.csv
```

Run the analysis script:

```bash
python workout_analysis.py
```

---

# 📊 Analysis Performed

## ✅ Data Cleaning

- Timestamp conversion
- Numeric type conversion
- Missing value handling

---

## ✅ Feature Engineering

### Training Volume

```python
volume = weight_kg * reps
```

### Estimated 1RM (Epley Formula)

```python
estimated_1rm = weight * (1 + reps / 30)
```

### Fatigue Score

```python
fatigue_score = volume * rpe
```

---

# 📈 Visualizations

The script generates:

- 📊 Volume by exercise
- 📈 Estimated 1RM charts
- 🔥 Fatigue analysis
- 🏋️ Weight vs reps scatter plots
- 📅 Strength progression over time
- ⏱️ Workout duration analysis

---

# 🤖 Machine Learning Prediction

The project includes a simple **Linear Regression model** to predict:

✅ Expected repetitions based on weight lifted

Metrics:

- MAE (Mean Absolute Error)
- R² Score

---

# 📤 Exported Output

The script exports:

```bash
workout_summary.csv
```

Containing summarized workout analytics.

---

# 🚀 Future Improvements

Potential upgrades:

- 🏆 Personal Record (PR) detection
- 📅 Weekly/monthly progress reports
- 💪 Muscle-group analysis
- 🧠 AI workout recommendation engine
- 📉 Recovery & fatigue tracking
- 📲 Streamlit dashboard
- 🔮 Time-series forecasting
- 🧬 Deep learning progression prediction

---

# 🌐 Advanced Extensions

## Streamlit Dashboard

Install:

```bash
pip install streamlit
```

Run:

```bash
streamlit run app.py
```

---

# 📷 Example Insights

The system can help answer:

- Which exercise generates the most volume?
- Which lift has the highest estimated strength?
- How is strength progressing over time?
- Which workouts cause the most fatigue?
- Can future performance be predicted?

---

# 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Plotly

---

# 📜 License

MIT License

---

# 👨‍💻 Author

Your Name

GitHub: https://github.com/your-username

---

# 🤝 Contributing

Contributions, ideas, and pull requests are welcome.

---

# ⭐ Support

If you found this project useful:

⭐ Star the repository  
🍴 Fork the project  
📢 Share with others

---

# 📌 Notes

This project is useful for:

- Fitness tracking
- Gym analytics
- Beginner machine learning projects
- Sports science experiments
- Data visualization practice
- Personal workout dashboards
