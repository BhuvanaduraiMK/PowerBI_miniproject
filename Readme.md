Retail Sales Analysis – Power BI Project

Dashboard Overview
![Dashboard Preview](Screenshot/DashBoard_overview.png)

---

Project Description
This Power BI project analyzes retail sales data using multiple datasets such as products,
customers, regions, stores, and returns. The goal of the dashboard is to provide insights into
sales performance, customer behavior, regional trends, and return analysis.

The project also includes transformed datasets created using Power Query for year-wise analysis.

---

Tools & Technologies
- Power BI
- Power Query
- DAX
- CSV datasets

---

Datasets Used

Raw Datasets
- Product
- Calendar
- Customer
- Region
- Stores
- Returns

Transformed Data
- transform_1997
- transform_1998

These transformed datasets were created to simplify time-based analysis and improve dashboard performance.

---

Key Dashboard Features
- Total Sales, Profit, Quantity KPIs
- Year-wise and region-wise sales trends
- Store and product performance analysis
- Customer segmentation insights
- Return rate analysis
- Interactive slicers and filters

---

Data Model
A star schema data model is used:
- **Fact Tables:** Sales / Transformed yearly data
- **Dimension Tables:** Product, Customer, Calendar, Region, Stores

This model improves query performance and analytical clarity.

---

How to Use
1. Download or clone this repository
2. Open `Retail_Sales_Analysis.pbix` in Power BI Desktop
3. If required, update dataset file paths
4. Explore the dashboard using slicers and visuals

---

Screenshots
Additional dashboard screenshots are available in the `Screenshots/` folder.

---

Author
**Bhuvanadurai M**  
GitHub: https://github.com/BhuvanaduraiMK

---

License
This project is created for learning and portfolio purposes.
