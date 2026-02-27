<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/7b1261ea-ef52-415d-a416-9f04bd3f5bd3" />



# ✈️ Flight Price Prediction using Machine Learning

## 📖 Overview
This project predicts airline ticket prices using regression models. It demonstrates **data cleaning, feature engineering, model training, evaluation, and visualization**.  
The goal is to understand pricing dynamics and build a reliable model that can estimate flight fares based on multiple factors.

---

## 📊 Dataset
- **Rows**: 300,153  
- **Columns**: 11  
- **Target**: `price` (ticket fare)  

| Column            | Type    | Description |
|-------------------|---------|-------------|
| airline           | object  | Airline name |
| flight            | object  | Flight identifier/code |
| source_city       | object  | Departure city |
| departure_time    | object  | Departure time category (Morning, Evening, etc.) |
| stops             | object  | Number of stops (Non-stop, 1 stop, etc.) |
| arrival_time      | object  | Arrival time category |
| destination_city  | object  | Arrival city |
| class             | object  | Ticket class (Economy/Business) |
| duration          | float64 | Flight duration (hours) |
| days_left         | int64   | Days left before departure |
| price             | float64 | Ticket price (target variable) |

---

---

## ⚙️ Approach
1. **Data Preprocessing**  
   - Handling missing values  
   - Encoding categorical variables  
   - Train‑test split  

2. **Models Tested**  
   - Linear Regression (baseline)  
   - Decision Tree Regression  
   - Random Forest Regression  

3. **Evaluation Metrics**  
   - R² Score  
   - Mean Absolute Error (MAE)  
   - Mean Absolute Percentage Error (MAPE)  
   - Mean Squared Error (MSE)  
   - Root Mean Squared Error (RMSE)  

4. **Visualizations**  
   - Density plots (Actual vs Predicted)  
   - Scatter plots (Actual vs Predicted)  
   - Residuals distribution  
   - Feature importance (Random Forest)

---

## 📈 Results

| Model              | R²   | MAE   | MAPE  | RMSE  |
|--------------------|------|-------|-------|-------|
| Linear Regression  | ~0.90 | ~₹4,500 | ~15% | ~₹7,200 |
| Decision Tree      | ~0.97 | ~₹1,400 | ~9%  | ~₹4,000 |
| Random Forest      | ~0.98 | ~₹1,250 | ~8%  | ~₹3,000 |

- **Best Model**: Random Forest Regression  
- **Key Drivers**: Ticket **class** and **days_left** are the strongest predictors of price.  
- **Visuals**: Predicted distributions closely match actual distributions, confirming strong model fit.

---

## 🎯 Business Insights
- Random Forest explains **98% of the variance** in flight prices.  
- Average prediction error is only **₹1,250**, with percentage errors under **10%**.  
- The model is highly reliable for typical fares, though rare premium fares remain harder to capture.  
- Insights can support **revenue management** and **customer advisory tools**.

---
👤 Author
H R Harshith
Aspiring Data Analyst & BI Consultant
