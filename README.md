# AdventureWorks Executive Analytics Dashboard
**Lead BI Developer:** Hussnain Amanat Ali  
**Project Type:** MSc Computer Science & Data Science (ESILV, Paris)

## 📊 Project Overview
This repository contains a professional-grade Power BI dashboard developed for the AdventureWorks retail dataset. The project transitions from standard reporting to a "Cyber-SaaS" analytical tool, providing deep insights into sales performance, customer demographics, and product profitability.

---

## 🚀 Key Technical Contributions
As the **Lead BI Developer**, I architected the core engine of this report, focusing on:

* **Data Modeling:** Built a robust **Star Schema** with 1-to-many relationships, ensuring high performance and correct filter propagation across 6 dimension tables.
* **Advanced DAX Engine:** Developed a centralized measure library including:
    * **Core Metrics:** Total Revenue, Profit, Order Volume.
    * **Calculated KPIs:** Return Rate (using `DIVIDE` error-handling), Profit Margin, and Year-over-Year Growth.
* **Premium UI/UX:** Implemented a custom JSON theme featuring:
    * 12px rounded container design for a modern "App" feel.
    * F-pattern layout for optimized data storytelling.
    * Custom vertical navigation sidebar.
* **AI & Interactivity:** Integrated **AI-driven Anomaly Detection** to identify sales outliers and **What-If Parameters** for price sensitivity simulations.

---

## 📸 Dashboard Preview
![Dashboard Executive Summary]([LINK_TO_IMAGE])
*The Executive Summary page featuring high-level KPI "Docks" and trend analysis.*

---

## 🛠️ Repository Structure
* `📁 Report/`: Contains the `.pbix` file (Landing page set to Executive Summary).
* `📁 Documentation/`: Technical PDF detailing the Star Schema and DAX logic.

---

## 🧠 DAX Showroom
Below is a sample of the logic used to drive the "Return Rate" analysis:

```dax
Return Rate = 
VAR TotalOrders = DISTINCTCOUNT(Sales[SalesOrderNumber])
VAR TotalReturns = COUNT(Returns[ReturnID])
RETURN
DIVIDE(TotalReturns, TotalOrders, 0)
