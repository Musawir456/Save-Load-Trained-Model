# 💾 Save & Load Trained ML Model using Pickle

<div align="center">

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Pickle](https://img.shields.io/badge/Pickle-Model%20Persistence-green?style=for-the-badge&logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

**Learn how to train, save, and reload a Machine Learning model using Python's Pickle library.**

*A beginner-friendly guide to model persistence — train once, predict forever.*

</div>

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Why Model Persistence?](#-why-model-persistence)
- [Tech Stack](#-tech-stack)
- [Dataset](#-dataset)
- [Project Structure](#-project-structure)
- [How It Works](#-how-it-works)
- [Getting Started](#-getting-started)
- [Author](#-author)

---

## 🧠 Overview

Every time you restart a Python script, your trained ML model is gone — unless you **save it**. This project demonstrates the complete workflow of:

1. Training a regression model on real house price data
2. **Saving** the trained model to disk using `pickle`
3. **Loading** it back later to make predictions — without retraining

This is a fundamental skill for any ML engineer deploying models in production.

---

## 💡 Why Model Persistence?

| Without Pickle | With Pickle |
|---|---|
| Retrain model every time script runs | Train once, save forever |
| Wastes time & compute | Load in milliseconds |
| Not production-ready | Ready for deployment in `app.py` |

---

## 🛠 Tech Stack

| Category | Tools |
|---|---|
| **Language** | Python 3.x |
| **ML Model** | scikit-learn (Linear Regression) |
| **Model Saving** | pickle |
| **Data Handling** | pandas, numpy |
| **Environment** | Jupyter Notebook |

---

## 📂 Dataset

**File:** `homeprices.csv`

A simple dataset of home prices used to train a Linear Regression model.

| Column | Description |
|---|---|
| `area` | Size of the house (sq ft) |
| `price` | Price of the house (USD) |

---

## 🗂 Project Structure

```
Save-Load-Trained-Model/
│
├── 📓 4_save_and_load_model_using_pickle.ipynb   # Main notebook
├── 📊 homeprices.csv                              # House prices dataset
└── 📄 README.md                                   # Project documentation
```

---

## ⚙️ How It Works

```
homeprices.csv
      │
      ▼
┌─────────────────────────┐
│   Load & Explore Data   │
│   pandas DataFrame      │
└─────────────────────────┘
      │
      ▼
┌─────────────────────────┐
│  Train Linear Regression│
│  model on house prices  │
└─────────────────────────┘
      │
      ▼
┌─────────────────────────┐
│   Save Model to Disk    │
│   pickle.dump()         │
│   → model.pkl           │
└─────────────────────────┘
      │
      ▼
┌─────────────────────────┐
│   Load Model from Disk  │
│   pickle.load()         │
│   → Ready to predict!   │
└─────────────────────────┘
      │
      ▼
  Predict house price
  for any new input 🏠
```

---

## 💻 Key Code Snippets

**Save the model:**
```python
import pickle

with open('model.pkl', 'wb') as f:
    pickle.dump(model, f)
```

**Load the model:**
```python
import pickle

with open('model.pkl', 'rb') as f:
    model = pickle.load(f)

# Predict without retraining
model.predict([[3000]])  # Predict price for 3000 sq ft house
```

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Musawir456/Save-Load-Trained-Model.git
cd Save-Load-Trained-Model
```

### 2. Install Dependencies

```bash
pip install pandas numpy scikit-learn jupyter
```

### 3. Run the Notebook

```bash
jupyter notebook 4_save_and_load_model_using_pickle.ipynb
```

---

## 👨‍💻 Author

<div align="center">

**Abdul Musawir**
*AI/Machine Learning Engineer & Data Science*
📍 Lahore, Pakistan
🎓 Superior University, Lahore

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abdul-musawir-a9713a20b/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Musawir456)
[![Kaggle](https://img.shields.io/badge/Kaggle-Profile-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/abmusawir)

</div>

---

<div align="center">

⭐ **Found this helpful? Give it a star!** ⭐

*Made with ❤️ by Abdul Musawir — Lahore, Pakistan*

</div>
