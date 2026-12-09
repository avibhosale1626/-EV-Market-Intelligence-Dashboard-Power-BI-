⚡ EV Market Intelligence Dashboard (Power BI)

![image alt](https://github.com/avibhosale1626/-EV-Market-Intelligence-Dashboard-Power-BI-/blob/8336f079f2450d035feb5a752b64b25dd1eaf4ee/Screenshot%202026-12-09%20112954.png)

📌 Executive Summary

This project presents an interactive EV Market Intelligence Dashboard built in Microsoft Power BI Desktop to evaluate electric vehicle (EV) adoption, revenue generation, profitability, pricing dynamics, regional demand, and charging infrastructure across India from January 2024 through 2025.

Designed for business stakeholders, market analysts, and hiring managers, the report brings together segment-level comparisons (2-Wheeler vs. 4-Wheeler), manufacturer performance, geographic distribution, and time-series sales behavior into a single unified view.

📊 Key Performance Indicators (KPIs)

KPI / Metric

Reported Value

Analytical Takeaway

Total Revenue

47B

Aggregate top-line revenue across tracked EV sales

Total Profit

9B

Total profit revenue (~19.15% overall profit-to-revenue ratio)

Total EVs Sold

150K

Combined unit sales across 2-wheeler and 4-wheeler segments

2-Wheeler Sold

129K

Represents 86.0% of total EV unit volume

4-Wheeler Sold

21K

Represents 14.0% of total EV unit volume

Avg 4-Wheeler Price

1.42M

High-ticket passenger EV average price point

Avg 2-Wheeler Price

139.42K

Mass-market commuter EV average price point (~10.2x lower than 4W)

🔍 Detailed Analytical Insights

1. Segment Volume vs. Price Structure

High-Volume Commuter Segment: 2-Wheelers (129K units) account for the vast majority of unit sales volume, driven by lower entry pricing (139.42K average price) and daily urban mobility demand.

High-Value Passenger Segment: 4-Wheelers (21K units) make up a smaller share of total unit count, but their average price (1.42M) is roughly 10x that of 2-wheelers, contributing substantially to overall revenue scale.

2. Regional & State-Level Demand

Regional Leaders: Adoption is heavily led by the South (58K) and North (48K) regions, which together account for 106K units (~70.7% of total volume), followed by West (23K), Central (11K), and East (10K).

Top States: State-level sales are topped by Andhra Pradesh (14.3K), Tamil Nadu (13.5K), and Delhi (11.9K), with Madhya Pradesh (10.7K), Goa (10.7K), Punjab (10.4K), Kerala (10.2K), and Karnataka (10.2K) forming a tightly clustered second tier.

3. Manufacturer Profit Distribution

Profit revenue (9B total) is distributed across major OEMs including MG Motor (20.17%), Mahindra Electric (17.5%), Tata Motors (13.97%), Ather Energy (11.82%), and additional manufacturers such as Ola Electric, Hyundai, TVS Motor, and Bajaj Auto.

Comparing profit share against unit volume highlights differences in product mix, margin structure, and 2W vs. 4W exposure across brands.

4. Charging Infrastructure Footprint

Charging station counts by manufacturer are led by TVS Motor (16.4K), Ather Energy (16.4K), and Mahindra Electric (16.3K), closely followed by Ola Electric (15.1K), MG Motor (14.8K), Tata Motors (13.0K), Bajaj Auto (12.9K), and Hyundai (9.8K).

Strong infrastructure alignment alongside vehicle rollouts supports consumer confidence and range readiness.

5. Time-Series Sales Trend (2024–2025)

The time-series trend chart tracks sales activity across the Year, Quarter, Month, and Day hierarchy from Jan 2024 through late 2025, capturing recurring fluctuations and notable peak days (such as 1,713, 1,524, and 1,875).

🧮 DAX Measures & Calculations

Core & Margin Measures

Profit Margin % =
DIVIDE(
    SUM('EV_Sales_500'[Total Profit Revenue]),
    SUM('EV_Sales_500'[Total_Revenue]),
    0
)

Average Selling Price =
DIVIDE(
    SUM('EV_Sales_500'[Total_Revenue]),
    SUM('EV_Sales_500'[Units_Sold]),
    0
)

Profit per Unit =
DIVIDE(
    SUM('EV_Sales_500'[Total Profit Revenue]),
    SUM('EV_Sales_500'[Units_Sold]),
    0
)

Segment Share Measures (2-Wheeler vs. 4-Wheeler)

2W Volume Share % =
DIVIDE(
    CALCULATE(
        SUM('EV_Sales_500'[Units_Sold]),
        'EV_Sales_500'[Vehicle_Type] = "2-Wheeler"
    ),
    CALCULATE(
        SUM('EV_Sales_500'[Units_Sold]),
        REMOVEFILTERS('EV_Sales_500'[Vehicle_Type])
    ),
    0
)

4W Volume Share % =
DIVIDE(
    CALCULATE(
        SUM('EV_Sales_500'[Units_Sold]),
        'EV_Sales_500'[Vehicle_Type] = "4-Wheeler"
    ),
    CALCULATE(
        SUM('EV_Sales_500'[Units_Sold]),
        REMOVEFILTERS('EV_Sales_500'[Vehicle_Type])
    ),
    0
)

Manufacturer & Infrastructure Measures

Manufacturer Profit Share % =
DIVIDE(
    SUM('EV_Sales_500'[Total Profit Revenue]),
    CALCULATE(
        SUM('EV_Sales_500'[Total Profit Revenue]),
        ALLSELECTED('EV_Sales_500'[Manufacturer])
    ),
    0
)

Charging Stations per 1K EVs =
DIVIDE(
    SUM('EV_Sales_500'[Charging_Stations]),
    DIVIDE(SUM('EV_Sales_500'[Units_Sold]), 1000, 0),
    0
)

🧱 Data Model & Dashboard Architecture

Core Dataset & Dimensions

Primary Table: EV_Sales_500

Interactive Slicers:

Manufacturer: Ather Energy, Bajaj Auto, Hyundai, Mahindra Electric, MG Motor, Ola Electric, Tata Motors, TVS Motor

Vehicle Type: 2-Wheeler, 4-Wheeler

Model: 450X, BE 6, Chetak EV, Comet EV, Ioniq 5, iQube, Kona Electric, Nexon EV, Punch EV, and more

Visual Components Breakdown

Top KPI Strip (7 Cards): Displays Total Revenue, Total EVs Sold, 2-Wheeler Sold, 4-Wheeler Sold, Avg 4W Price, Avg 2W Price, and Total Profit.

Total Profit Revenue by Manufacturer (Donut Chart): Breaks down profit contribution and percentage share across OEMs.

Total EVs Sold by State (Horizontal Bar Chart): Ranks states by EV sales volume.

Total EVs Sold by Date Hierarchy (Line Chart): Tracks sales over time from January 2024 into 2025.

Total EVs Sold and Sum of Units Sold by Region (Bar Chart): Compares regional adoption across South, North, West, Central, and East.

Sum of Charging Stations by Manufacturer (Bar Chart): Benchmarks charging infrastructure availability across manufacturers.

Sum of Units Sold and Total EVs Sold by State (Map Visual): Provides geographic context across Indian states.

🛠️ Tools & Skills Demonstrated

Microsoft Power BI Desktop: Report design, custom dark-mode styling, cross-filtering slicers, hierarchies, and visual formatting.

Data Modeling & DAX: Aggregations, segment filtering, KPI calculations, and percentage/average metrics.

Data Storytelling & BI: Translating multi-dimensional sales, pricing, profit, and infrastructure data into clear business takeaways.

📂 Repository Contents

├── README.md              # Project documentation, KPIs, DAX measures, and insights
├── project.pbix           # Interactive Power BI report file
├── dashboard_preview.png  # High-resolution dashboard screenshot
└── data/                  # Source / sample dataset (if applicable)

🚀 How to Use This Dashboard

Clone or Download this repository to your local machine.

Open project.pbix in Power BI Desktop.

Filter Dynamically using the Manufacturer, Vehicle Type, and Model slicers on the left side of the canvas—all KPIs and charts cross-filter automatically.

Drill Down / Up on time-series and categorical visuals to inspect granular performance.

📝 Notes & Disclaimer

Ensure any underlying dataset included in the repository is cleared of sensitive personal or proprietary information before publishing publicly.

Metric labels and formatting can be customized directly in Power BI Desktop as the dataset evolves.
