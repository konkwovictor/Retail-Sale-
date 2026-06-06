# 🛍️ Retail Sales Analytics Dashboard (Power BI Project)

## 🔷 Short Description
Interactive retail analytics dashboard analyzing sales performance, profit trends, returns, and category contributions to support data-driven decision-making.

---

## 🧠 Project Overview
This project showcases an end-to-end data analytics solution built using **Power BI**. It transforms raw retail data into actionable insights, helping businesses understand sales performance, profitability, and return behavior.

---

## 🎯 Objectives

- Analyze total sales and profit performance  
- Track monthly sales trends  
- Evaluate product category contribution  
- Understand return behavior  
- Identify top-performing cities  

---

## ❓ Key Business Questions

- What is the total sales and profit performance?  
- Which cities generate the highest revenue?  
- Which product categories are most profitable?  
- How do sales trend across months?  
- What percentage of orders are returned?  

---

## 📁 Dataset Overview

| Column Name        | Description |
|-------------------|------------|
| Order ID          | Unique transaction ID |
| City              | Sales location |
| Category          | Product category |
| Sales             | Revenue generated |
| Profit            | Profit earned |
| Order Date        | Date of transaction |
| Return Status     | Indicates if order was returned |

---

## ⚙️ Data Cleaning & Transformation (Power Query)

### 🔹 Key Steps

- Promoted headers  
- Changed data types (numeric, date, text)  
- Removed duplicates  
- Handled missing values  
- Created new columns:
  - Month  
  - Year  
- Standardized category names  
- Removed unnecessary columns  

### 🔹 Sample M Code
```m
= Table.RemoveColumns(#"Previous Step", {"UnnecessaryColumn"})
```

---

## 📊 Dashboard Breakdown

### 🔷 KPI Cards
- Total Sales: **2.30M**  
- Total Profit: **286.40K**  
- Avg Order Processing Time: **3.96**  
- Profit Margin: **4.50K**  
- Avg Return Rate: **0.08**  

---

### 📍 Sales by City
- New York  
- Los Angeles  
- Seattle  
- San Francisco  
- Philadelphia  

---

### 📦 Profit Margin by Category
- Office Supplies  
- Technology  
- Furniture  

---

### 📈 Monthly Trend
- Tracks sales performance across months  
- Identifies peak periods  

---

### 🔁 Orders by Return
- Shows returned vs non-returned orders  
- Helps evaluate customer satisfaction  

---

### 🛍 Sales by Category
- Technology  
- Furniture  
- Office Supplies  

---

## 📈 Key Insights

- Technology generates the highest sales  
- Office Supplies show strong profit performance  
- Sales peak toward the end of the year  
- Return rate is relatively low (~8%)  
- Major cities contribute significantly to revenue  

---

## 🛠 Tools & Technologies

- Power BI  
- Power Query (M Language)  
- DAX  
- Excel / CSV  

---

## 🚀 How to Use

1. Download the `.pbix` file  
2. Open in Power BI Desktop  
3. Use category filters  
4. Interact with visuals  

---

## 📷 Dashboard Preview

<img width="1203" height="683" alt="Screenshot 2026-06-05 002452" src="https://github.com/user-attachments/assets/9476ca76-6798-48db-b367-d69ef5745c5f" />


---

## 💡 Highlights

- End-to-end analytics workflow  
- Business-focused insights  
- Clean dashboard design  
- Real-world retail use case  

---

## 🔮 Future Improvements

- Add forecasting  
- Enable drill-through  
- Connect to live data  
- Improve UI/UX  

---

## 👤 Author

Konkwo Victor  
Data Analyst  

---

## ⭐ Support

If you found this project useful, give it a ⭐ and feel free to connect!
