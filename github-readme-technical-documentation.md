# ⚡ EV Market Intelligence Dashboard (Power BI)

![EV Market Intelligence Dashboard Preview](images/dashboard_preview.png)

## 📌 Project Overview

An interactive Power BI business intelligence solution designed to analyze Electric Vehicle (EV) market performance across India. The dashboard tracks overall revenue, profit margins, 2-wheeler vs. 4-wheeler adoption trends, regional demand distribution, and charging station infrastructure across leading manufacturers from **January 2024 through 2025**.

---

## 📊 Key Metrics & KPIs

| Metric | Value | Business Context |
| :--- | :--- | :--- |
| **Total Revenue** | **₹47B** | Gross revenue across all EV segments |
| **Total Profit** | **₹9B** | Overall net profit (\~19.15% profit margin) |
| **Total EVs Sold** | **150K** | Combined unit volume across India |
| **2-Wheeler Units Sold** | **129K** | Accounts for **86.0%** of total unit volume |
| **4-Wheeler Units Sold** | **21K** | Accounts for **14.0%** of total unit volume |
| **Avg 4-Wheeler Price** | **₹1.42M** | High-ticket passenger EV segment |
| **Avg 2-Wheeler Price** | **₹139.42K** | Mass-market commuter EV segment |

---

## 💡 Key Analytical Insights

1. **Volume vs. Value Dynamics:** Two-wheelers dominate adoption volume (**129K units** vs. **21K** 4-wheelers), whereas 4-wheelers command roughly **10x higher average selling prices** (₹1.42M vs. ₹139.42K), significantly lifting overall revenue.
2. **Regional Market Concentration:** Demand is heavily concentrated in the **South (58K units)** and **North (48K units)** regions, which together represent over **70%** of national EV sales.
3. **Top-Performing States:** **Andhra Pradesh (14.3K)**, **Tamil Nadu (13.5K)**, and **Delhi (11.9K)** lead state-level EV adoption, followed closely by **Madhya Pradesh (10.7K)** and **Goa (10.7K)**.
4. **Manufacturer Profit Share:** **MG Motor (20.17%)** and **Mahindra Electric (17.50%)** lead total profit generation, followed by **Tata Motors (13.97%)** and **Ather Energy (11.82%)**.
5. **Charging Infrastructure Footprint:** **TVS Motor (16.4K)**, **Ather Energy (16.4K)**, and **Mahindra Electric (16.3K)** maintain the largest charging station networks supporting ecosystem growth.

---

## 🗂️ Data Model & Schema Overview

The Power BI report (`project.pbix`) uses a structured analytical model built with Power Query and custom DAX measures:

* **Fact Table (`EV_Sales_Data` / Fact Sales):**
  * `Date` (Linked to Calendar hierarchy: Year, Quarter, Month, Day)
  * `Manufacturer` (Ather Energy, Bajaj Auto, Hyundai, Mahindra Electric, MG Motor, Ola Electric, Tata Motors, TVS Motor)
  * `Vehicle_Type` (`2-Wheeler`, `4-Wheeler`)
  * `Model` (450X, BE 6, Chetak EV, Comet EV, Ioniq 5, iQube, Kona Electric, Nexon EV, Punch EV, etc.)
  * `State` & `Region` (South, North, West, Central, East)
  * `Units_Sold`, `Revenue`, `Profit`, `Charging_Stations`

---

## 🧮 Core DAX Measures

Documented below are the primary DAX calculations powering the KPI cards and visuals:

```dax
// 1. Total Revenue
Total_Revenue = SUM('EV_Market'[Revenue])

// 2. Total Profit Revenue
Total Profit Revenue = SUM('EV_Market'[Profit])

// 3. Total EVs Sold
Total_Ev_Sold = SUM('EV_Market'[Units_Sold])

// 4. Total 2-Wheeler Units Sold
Total_2_Wheeler_Sold = 
CALCULATE(
    [Total_Ev_Sold],
    'EV_Market'[Vehicle_Type] = "2-Wheeler"
)

// 5. Total 4-Wheeler Units Sold
Total_4_Wheeler_Sold = 
CALCULATE(
    [Total_Ev_Sold],
    'EV_Market'[Vehicle_Type] = "4-Wheeler"
)

// 6. Average 2-Wheeler Price
Averageprice_2_Wheeler = 
CALCULATE(
    AVERAGE('EV_Market'[Price]),
    'EV_Market'[Vehicle_Type] = "2-Wheeler"
)

// 7. Average 4-Wheeler Price
Averageprice_4_Wheeler = 
CALCULATE(
    AVERAGE('EV_Market'[Price]),
    'EV_Market'[Vehicle_Type] = "4-Wheeler"
)

// 8. Total Charging Stations
Total Charging Stations = SUM('EV_Market'[Charging_Stations])
```

---

## 🎨 Visual Inventory & Polish Checklist (Before Final Commit)

Based on the report definition (`Report/definition/pages/6629956066d2deb7b719`), your canvas contains **16 visual containers** (3 slicers, 7 KPI cards, 1 donut chart, 3 bar charts, 1 line/area trend chart, and 1 map). Before taking your final GitHub screenshot, apply these quick fixes:

* \[ \] **Deselect the `Model` Slicer:** Click on the blank canvas background so resize handles and floating header icons (`Filter`, `Eraser`, `Focus mode`) do not appear in your screenshot.
* \[ \] **Standardize KPI Card Titles:** Rename truncated labels in the Visualizations pane so none end in `...`:
  * `Total_2_Wheeler_...` $\rightarrow$ **2-Wheeler Sold**
  * `Averageprice_4_...` $\rightarrow$ **Avg 4-Wheeler Price**
  * `Averageprice_2_...` $\rightarrow$ **Avg 2-Wheeler Price**
  * `Total Profit Reven...` $\rightarrow$ **Total Profit**
* \[ \] **Clean Field Underscores:** Rename `Total_Ev_Sold` $\rightarrow$ **Total EVs Sold** and `Sum of Charging_Stations` $\rightarrow$ **Charging Stations** in visual titles/legends.
* \[ \] **Smooth the Time-Series Chart:** Switch the X-axis drill level from **Day** to **Month** and turn off overlapping bottom data labels (`47`, `8`, `182`) for a cleaner trend curve.
* \[ \] **Match Map Theme to Dark Mode:** Under **Format visual $\rightarrow$ Map settings $\rightarrow$ Style**, switch from *Road/Light* to **Dark** so it blends seamlessly with your custom background image.

---

## 🚀 How to Run Locally

1. Clone this repository or download `project.pbix`.
2. Open the file in **Microsoft Power BI Desktop** (March 2024 or later recommended).
3. Interact with the **Manufacturer**, **Vehicle Type**, and **Model** slicers on the left panel to dynamically slice all KPIs and regional visuals.

---

## 🛠️ Tech Stack

* **Visualization:** Microsoft Power BI Desktop (Fluent2 Theme + Custom Dark Canvas)
* **Data Transformation:** Power Query (M)
* **Calculations:** DAX (Data Analysis Expressions)