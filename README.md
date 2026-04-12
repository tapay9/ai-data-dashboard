# 🧠 Wellness Dashboard

A full stack data analytics dashboard that visualizes screen time, sleep, and stress patterns across 50,000 people with different occupations.

![Wellness Dashboard](wellness.gif)

---

## 🚀 Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React.js |
| Backend | Python, Flask |
| Data Processing | Pandas |
| Dataset | 50,000 records CSV |
| Hosting | GitHub Codespaces |

---

## ✨ Features

- 📊 **Bar chart** showing average stress level by occupation
- 👥 **Occupation breakdown** with percentage of total
- 😴 **Summary cards** showing averages for sleep, screen time and stress
- 🔍 **Filter dropdowns** to filter by occupation, stress level and gender
- 📄 **Pagination** showing 20 records at a time across 50,000 entries
- 🎨 **Color coded stress indicators** — green, yellow and red based on level
- 📱 **REST API** built with Flask serving live data from CSV


---

## 🛠️ How to Run Locally

### Prerequisites
- Python 3.x
- Node.js
- npm

### Backend Setup
```bash
cd backend
pip install flask flask-cors pandas
python app.py
```
Flask will start on `http://localhost:5000`

### Frontend Setup
```bash
cd frontend
npm install
npm start
```
React will start on `http://localhost:3000`

---

## 🔌 API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/wellness` | GET | Returns sleep, screen time, stress, occupation, age and gender for all records |
| `/api/occupations` | GET | Returns count of each occupation type |
| `/api/stress-by-occupation` | GET | Returns average stress level per occupation |

---

## 📊 Dataset

The dataset contains **50,000 records** with the following fields:

| Column | Description |
|--------|-------------|
| `User_ID` | Unique identifier |
| `Age` | Age of the person |
| `Gender` | Male / Female / Other |
| `Occupation` | Student / Professional / Freelancer / Business Owner |
| `Device_Type` | iOS or Android |
| `Daily_Phone_Hours` | Hours per day on phone |
| `Social_Media_Hours` | Hours per day on social media |
| `Sleep_Hours` | Hours of sleep per night |
| `Stress_Level` | Stress level from 1-10 |
| `Caffeine_Intake_Cups` | Daily caffeine intake |
| `Weekend_Screen_Time_Hours` | Weekend screen time |

---

## 💡 Key Findings

- Average sleep across all groups: **~5.5 hrs**
- Average screen time across all groups: **~6.0 hrs**
- **~30%** of people in the dataset experience high stress (8-10)
- Dataset is evenly distributed across all 4 occupation types (~25% each)

---

## 👤 Author

**Taniyah Payton**  
[GitHub](https://github.com/tapay9) • [LinkedIn](www.linkedin.com/in/taniyah-payton-3aa217381)

---

## 📸 Screenshot

> Add a screenshot of your dashboard here by dragging an image into this file on GitHub
