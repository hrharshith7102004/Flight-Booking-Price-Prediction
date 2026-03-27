<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/7b1261ea-ef52-415d-a416-9f04bd3f5bd3" />



# ✈️ Flight Price Prediction using Machine Learning & Power BI

## 📖 Overview
This project predicts airline ticket prices using regression models and visualizes pricing dynamics with an interactive Power BI dashboard.  
It demonstrates **data cleaning, feature engineering, model training, evaluation, and visualization**, while also showcasing **business storytelling** through dashboards.

---

## 📊 Dataset
- Rows: 300,153  
- Columns: 11  
- Target: `price` (ticket fare)

| Column           | Type     | Description                          |
|------------------|----------|--------------------------------------|
| airline          | object   | Airline name                         |
| flight           | object   | Flight identifier/code               |
| source_city      | object   | Departure city                       |
| departure_time   | object   | Departure time category (Morning, etc.) |
| stops            | object   | Number of stops (Non-stop, 1 stop, etc.) |
| arrival_time     | object   | Arrival time category                |
| destination_city | object   | Arrival city                         |
| class            | object   | Ticket class (Economy/Business)      |
| duration         | float64  | Flight duration (hours)              |
| days_left        | int64    | Days left before departure           |
| price            | float64  | Ticket price (target variable)       |

---

## ⚙️ Approach
### Data Preprocessing
- Handling missing values  
- Encoding categorical variables  
- Train‑test split  

### Models Tested
- Linear Regression (baseline)  
- Decision Tree Regression  
- Random Forest Regression  

### Evaluation Metrics
- R² Score  
- MAE, MAPE  
- MSE, RMSE  

---

## 📈 Results
| Model             | R²   | MAE   | MAPE | RMSE  |
|-------------------|------|-------|------|-------|
| Linear Regression | ~0.90 | ~₹4,500 | ~15% | ~₹7,200 |
| Decision Tree     | ~0.97 | ~₹1,400 | ~9%  | ~₹4,000 |
| Random Forest     | ~0.98 | ~₹1,250 | ~8%  | ~₹3,000 |

**Best Model:** Random Forest Regression  
**Key Drivers:** Ticket class and days_left are the strongest predictors of price.  

---

## 📊 Power BI Dashboard
The dashboard provides **interactive visual storytelling** of flight pricing trends:

- **Page 1: Market Overview**
  - Class distribution (Economy vs Business)  
  - Airline pricing comparison  
  - Stops impact on fares
    
<img width="1368" height="772" alt="image" src="https://github.com/user-attachments/assets/41798eaf-e638-4046-9077-ec9ce0d0904b" />



- **Page 2: Timing & Route Dynamics**
  - Price trends by days_left (lead time)  
  - Source vs destination city comparisons  
  - Interactive filters for airline and class  

<img width="1372" height="772" alt="image" src="https://github.com/user-attachments/assets/3a905a23-617b-4bb5-b3da-7999d8f6a697" />


**Key Insights:**
- Economy dominates bookings (88.88%).  
- Vistara averages ₹30.4K vs Indigo ₹3.5K.  
- Non-stop flights are cheaper on average.  
- Business fares spike sharply closer to departure.  

---

## 🎯 Business Impact
- **Travelers:** Save by booking earlier.  
- **Airlines:** Optimize dynamic pricing strategies.  
- **Analysts:** Extend into forecasting models.  

---

## 👤 Author
**H R Harshith**  
Aspiring Data Analyst | BI Consultant | Portfolio-Ready Storytelling
