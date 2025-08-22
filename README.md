# 🚀 Dynamic Pricing Strategy using Python & Power BI  

## 📌 Project Overview  
This project implements a **dynamic pricing strategy** for quick commerce (10–30 min delivery platforms like Blinkit, Zepto, Instamart).  
The goal was to move from a **static pricing model** (only based on delivery time) to a **smart dynamic model** that considers demand, supply, and delivery efficiency — ultimately boosting profitability and optimizing inventory.  

---

## ⚙️ Key Features  
- 🔹 **Data Cleaning & Preprocessing**  
  - Handled missing values & outliers (IQR method)  
  - Feature engineering: Demand-to-Inventory ratio, Profit Margin, Price-to-Cost ratio  

- 🔹 **Exploratory Data Analysis (EDA)**  
  - Demand patterns by time block (Morning, Afternoon, Evening, Late Night)  
  - Profit margin distribution across product categories  
  - Correlation heatmaps for pricing, demand, and inventory  

- 🔹 **Dynamic Pricing Strategy (Rule-Based)**  
  - Prices increase in **high demand / low inventory** scenarios  
  - Prices decrease in **low demand / high inventory** situations  
  - Delivery time adds premium/discount factor  
  - Enforced a **minimum 15% profit margin**  

- 🔹 **Machine Learning Model**  
  - **Random Forest Regressor** to predict dynamic prices in real time  
  - Model Performance: **R² = 0.993**, MAE = $0.65, RMSE = $3.60  
  - Feature importance → Inventory & Demand most influential  

- 🔹 **Power BI Dashboard**  
  - Interactive visuals for decision-makers:  
    - Base vs Dynamic pricing comparison  
    - Profit uplift KPIs  
    - Category profitability heatmaps  
    - Demand trends by time of day  

---

## 📊 Results & Impact  
- 📈 Average price change: **+392%**  
- 💰 Revenue impact: **+$5.6M**  
- ✅ 77% of orders became more profitable  
- ⚡ Predictive model allows **real-time price recommendations**  

---

## 🛠️ Tech Stack  
- **Languages & Libraries**: Python (Pandas, NumPy, Scikit-learn, Plotly)  
- **Visualization**: Plotly, Power BI  
- **Modeling**: RandomForestRegressor (Scikit-learn)  
- **Tools**: Jupyter/Colab, GitHub  

---

## 📂 Repository Structure  
```
📦 dynamic-pricing-strategy
 ┣ 📜 README.md
 ┣ 📜 requirements.txt
 ┣ 📂 notebooks
 ┃ ┗ 📜 dynamic_pricing.ipynb
 ┣ 📂 data
 ┃ ┗ 📜 my_quick_commerce_data.csv
 ┣ 📂 dashboard
 ┃ ┗ 📜 powerbi_dashboard.pbix
 ┗ 📂 images
    ┗ 📜 sample_visuals.png
```

---

## 🚀 How to Run  
1. Clone the repository  
   ```bash
   git clone https://github.com/your-username/dynamic-pricing-strategy.git
   cd dynamic-pricing-strategy
   ```
2. Install dependencies  
   ```bash
   pip install -r requirements.txt
   ```
3. Open the Jupyter Notebook  
   ```bash
   jupyter notebook notebooks/dynamic_pricing.ipynb
   ```
4. Explore the Power BI Dashboard (`dashboard/powerbi_dashboard.pbix`)  

---

## 📸 Sample Visuals (Screenshots)  
_Add Power BI screenshots & sample plots here_  

---

## 🎯 Key Learnings  
- Hands-on experience with **data cleaning, EDA, and feature engineering**  
- Building a **business-driven pricing strategy** using both rules and ML  
- Deploying results in **Power BI dashboards** for non-technical stakeholders  
- Understanding the **trade-off between profitability and customer pricing**  

---

## 👩‍💻 Author  
**Prajna Bulusu**  
- 📧 Email: [your-email]  
- 💼 LinkedIn: [your-linkedin]  
- 📂 Portfolio: [your-portfolio-link]  

---

⭐ If you found this project useful, give it a star!
