# **25 Years of English Premier League Analysis**

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=power-bi&logoColor=black)](https://powerbi.microsoft.com/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/)

---

## **Project Summary**

A comprehensive 25-year analysis of the English Premier League, uncovering the most dominant clubs, key performance trends, and trophy success across domestic and European competitions. This project combines **Python, SQL, Excel, and Power BI** to deliver advanced analytics, visual dashboards, and actionable insights into team performance. Designed as an end-to-end data analysis project, it highlights predictive indicators and statistical patterns behind championship-winning seasons.  

---

## **Table of Contents**
- [Project Overview](#project-overview)  
- [Tools & Technologies](#tools--technologies)  
- [Project Structure](#project-structure)  
- [Key Insights](#key-insights)  
- [Data Preparation](#data-preparation)  
- [Dashboard Overview](#dashboard-overview)  
- [Key Metrics Table](#key-metrics-table)  
- [Get Started](#get-started)  
- [Future Enhancements](#future-enhancements)  

---

## **Project Overview**

This project analyzes 25 seasons of the English Premier League, focusing on club performance, title winners, goals, points accumulation, dominance metrics, and success across domestic and European competitions.

**Objectives:**  
- Identify the most consistent and dominant team in Premier League history  
- Highlight clubs with the highest trophy success inside and outside the league  
- Discover long-term performance trends  
- Extract key statistical indicators that define championship-winning seasons  

---

## **Tools & Technologies**

- **Power BI** – dashboarding, DAX calculations, data modeling  
- **Python** – data transformation, statistical analysis  
- **Pandas, NumPy, Matplotlib, Seaborn**  
- **SQL** – data extraction and performance queries  
- **Excel / CSV** – raw dataset handling  
- **GitHub** – version control and project documentation  

---

## **Project Structure**

├── data/
│ ├── raw/
│ ├── cleaned/
├── notebooks/
│ └── epl_analysis.ipynb
├── dashboard/
│ └── premier_league_analysis.pbix
├── scripts/
│ └── data_cleaning.py
├── images/
│ └── dashboard_screenshots.png
├── README.md



---

## **Key Insights**

### **Most Successful Club Over 25 Years**
- Most Premier League titles  
- Best goal difference over time  
- Most points accumulated over 25 seasons  
- Success in **FA Cup, EFL Cup, UCL**, and other competitions  

### **Performance Trends**
- Dominance cycles (e.g., Ferguson era, Guardiola era)  
- Clubs with the steepest improvement curves  
- Relegation and promotion performance patterns  

### **Team Strength Indicators**
- Goals scored vs. conceded  
- Points vs. league position correlations  
- Home vs. away performance  

### **Predictive Indicators**
- Metrics strongly associated with winning the league (e.g., goal difference, xG trends)  

---

## **Key Metrics Table**

| Metric                        | Description                                           |
|--------------------------------|-------------------------------------------------------|
| Total EPL Titles               | Number of league titles per club                      |
| Total Points                   | Accumulated points over 25 seasons                    |
| Goal Difference                | Goals scored minus goals conceded                      |
| Domestic Cups                  | FA Cup, EFL Cup wins                                  |
| European Success               | UEFA Champions League / Europa League wins            |
| Dominance Index                | Weighted score combining wins, goal difference, and titles |
| Predictive Factors             | xG trends, points consistency, goal momentum         |

---

## **Data Preparation**

- Handling missing seasons  
- Aligning club names and league formats  
- Aggregating trophy data outside the Premier League  
- Feature engineering (**win rate, dominance index, goal momentum score**)  
- Enriching datasets with external sources (**UEFA, FA Cup records**)  

---

## **Dashboard Overview**

The Power BI dashboard includes:  
- League Standings Trends (1999–2024)  
- Top Performing Clubs  
- Trophy Count Inside & Outside EPL  
- Year-on-Year Team Progression  
- Comparative Club Analytics  
- Custom KPIs built using DAX  

**Screenshot:**  
![Dashboard Screenshot](images/dashboard_screenshots.png)

---


Navigate to dashboard/premier_league_analysis.pbix

Explore datasets in /data folder and visualizations in /dashboard.
