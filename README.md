# COVID-19 Global Cases Dashboard

An interactive dashboard analyzing and visualizing global COVID-19 trends using Python and Tableau. The project combines data cleaning, exploratory analysis, and interactive visualizations to provide insights on confirmed cases, deaths, recoveries, and active cases worldwide.

---

## 📂 Project Structure

rojectCOVID/
│
├── datasets/
│ └── covid_global_cleaned.csv # Cleaned dataset used in Tableau
│
├── notebook/
│ └── covid_analysis.ipynb # Python notebook for data cleaning & analysis
│
├── dashboard/
│ ├── dashboard_image.png # Main dashboard image
│ └── screenshots/ # Dashboard screenshots
│ ├── deaths.png
│ ├── confirmed.png
│ ├── recovered.png
│ ├── active.png
│ ├── trend.png
│ ├── barchart.png
│ └── heatmap.png
│
└── README.md # Project README


---

## 🛠 Tools & Technologies

- **Programming & Analysis:** Python, Pandas, NumPy, Matplotlib, Seaborn  
- **Data Visualization:** Tableau  
- **Data Source:** Johns Hopkins COVID-19 Repository (time series: confirmed, deaths, recovered)

---

## 💡 Features

- Cleaned and merged confirmed, deaths, and recovered datasets into a single dataset.  
- Calculated **Active Cases** = Confirmed – Deaths – Recovered.  
- Performed exploratory analysis:
  - Global trend over time  
  - Top 10 affected countries  
  - Case Fatality Rate (CFR) per country  
- Built an **interactive Tableau dashboard** with:
  - KPI cards for Confirmed, Deaths, Recovered, Active cases  
  - Line chart with parameter toggle (Confirmed/Deaths/Recovered)  
  - Top 10 countries bar chart  
  - Heatmap showing cases over time per country  
- Filters for **Country** and **Date Range** for interactive exploration.

---

## 📊 Screenshots

![Screenshot 1](dashboards/screenshots/deaths.png)  
![Screenshot 2](dashboards/screenshots/confirmed.png)  
![Screenshot 3](dashboards/screenshots/recovered.png)  
![Screenshot 4](dashboards/screenshots/active.png)  
![Screenshot 5](dashboards/screenshots/trend.png)  
![Screenshot 6](dashboards/screenshots/barchart.png)  
![Screenshot 7](dashboards/screenshots/heatmap.png)

---

## 🔗 Links

- **GitHub Repository:** [(https://github.com/Prathvi-co/ProjectCovid.git)]
- **Tableau Dashboard:** [(https://public.tableau.com/views/covidDashboard_17563789299800/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)]

---

## ⚡ Usage

1. Open `notebook/covid_analysis.ipynb` to explore data cleaning and analysis.  
2. Use `datasets/covid_global_cleaned.csv` in Tableau to recreate or extend the dashboard.  
3. Interact with the dashboard via the Tableau Public link.

---

## 🎯 Learning Outcomes

- Data cleaning and merging multiple CSV files  
- Exploratory Data Analysis (EDA) using Python  
- Creating interactive dashboards in Tableau  
- Presenting complex data insights clearly and visually
