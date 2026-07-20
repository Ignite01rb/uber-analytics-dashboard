# Uber Trip Insights Dashboard

[![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=microsoftpowerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Data Modeling](https://img.shields.io/badge/Data_Modeling-Star_Schema-blue?style=for-the-badge)](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema)
[![ETL Power Query](https://img.shields.io/badge/ETL-Power_Query-orange?style=for-the-badge)](https://learn.microsoft.com/en-us/power-query/)

An interactive **Power BI Dashboard** that analyzes Uber trip data to uncover key performance indicators (KPIs), demand patterns, and ride distribution trends. This project showcases end-to-end data transformation, star-schema data modeling, and custom DAX calculations to turn raw operational data into actionable business insights.

---

## 📊 Dashboard Showcases & Previews

The dashboard is structured into multiple views to highlight different operational metrics:

### 1. Overview & Key Metrics
*A high-level view showing total trip volumes, active metrics, and user distribution.*
![Dashboard Overview](Images/dashboard_overview.png)

### 2. Time-Based Analysis
*Detailed breakdown of rides by hour, day of the week, and monthly trends to detect peak demand periods.*
![Time Analysis](Images/Time%20Analysis.png)

### 3. Trip & Location Details
*Deep-dive analysis of pickup and drop-off hubs, trip category splits, and trip-level metrics.*
![Details](Images/Details.png)
![Overview Details](Images/Overview%20Details.png)

### 4. Data Model (Star Schema)
*The underlying relational model optimized for performance and DAX reporting.*
![Model](Images/Model.png)

---

## 🛠️ Tech Stack & Skills Demonstrated

* **Business Intelligence:** Microsoft Power BI Desktop
* **Data Transformation (ETL):** Power Query (used for column cleaning, type casting, merging location tables, and handling null/missing values)
* **Data Modeling:** Star Schema design (connecting fact tables with dimension lookup tables)
* **Analytical Calculations:** DAX (Data Analysis Expressions) for custom metrics and dynamic filtering

---

## 📂 Project Structure

```text
.
├── Dataset/
│   ├── Location Table.xlsx       # Dimension table containing location/neighborhood details
│   └── Uber Trip Details.xlsx    # Fact table containing trip details (dates, distances, categories)
├── dashboard/
│   └── Uber Taxt Power BI Anlysis.pbix  # The Power BI desktop dashboard file
├── Images/
│   ├── Details.png
│   ├── Model.png
│   ├── Overview Details.png
│   ├── Time Analysis.png
│   └── dashboard_overview.png
└── README.md
```

---

## 💡 Key Business Insights

Based on the interactive dashboards, several operational trends can be analyzed:
* **Peak Demand Hours:** Ride requests show predictable spikes during standard morning and evening commute hours.
* **Top Transit Hubs:** A select group of pickup and drop-off zones generate the majority of ride volume, suggesting targeting strategies for driver allocation.
* **Service Breakdown:** Visual breakdowns help compare business vs. personal trips, identifying the primary drivers of mileage and trip duration.

---

## 📥 How to Run the Project Locally

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/Ignite01rb/uber-analytics-dashboard.git
   cd uber-analytics-dashboard
   ```
2. **Open in Power BI:**
   * Open `dashboard/Uber Taxt Power BI Anlysis.pbix` in **Microsoft Power BI Desktop**.
3. **Reconnect Datasets (If Needed):**
   * If the dashboard shows a data load error, navigate to **Transform Data** -> **Data source settings** -> **Change Source**.
   * Point the source paths to the Excel files under the `Dataset/` folder on your local machine.
   * Click **Close & Apply** to refresh the data.

---

## 🤝 Contributing & Feedback

Contributions, issues, and feature requests are welcome! Feel free to open an issue or submit a pull request if you have ideas on how to enhance this dashboard.

---

## 👤 Contact

**Raaghav Bisht**  
*Data & Analytics Enthusiast*  

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/raaghav-bisht/)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Ignite01rb)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:your.email@example.com)
