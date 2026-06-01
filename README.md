# E-Commerce Sales Data Dashboard (Tableau)

An interactive Tableau dashboard designed to analyze sales performance, monthly profit trends, and product quantity distributions for an e-commerce dataset. 

> 📌 **Note:** Due to Tableau Free version limitations regarding live web publishing, the fully interactive dashboard can be accessed by downloading the `.twbx` file from this repository and opening it via Tableau Desktop or Tableau Viewer.

---

## Dashboard Preview 
![Main Dashboard](Dashboard.png)
---

## 📊 Visual Analysis & Dashboard Highlights

The updated dashboard in `Dashboard.png` transitions from the default Tableau layout into a cohesive, modern, emerald-themed design that boosts visual hierarchy and readability.



### 1. Key Performance Indicators (KPIs)
* **Total Profit:** $1,844,655
* **Total Product Sales:** $10,667,881
* **Quantity of Transactions:** 17,261 total items across transactions.

### 2. Chart Layout Adjustments
* **Monthly Profit:** Utilizing a dual-axis approach combining a soft-gradient area fill with a high-opacity trend line to give depth to profitability timelines.
* **Monthly Sales by Region:** Stacked area chart utilizing overlapping layers of transparent green hues to distinctly isolate geographic performances.
* **Most Category Product Sales (Treemap):** Instantly clarifies that **Electronics** dominates the platform layout, accounting for nearly half of the sales space (**49.93%**), closely followed by **Accessories** (**39.82%**).
* **Count of Quantity by Product Name (Radial Donut Chart):** Transformed into a clean, custom green wheel layout. Each product slice is distinctly separated by a sleek white boundary, mapping the evenly distributed items.

---

## 💡 Business Insights (Data-Driven Decision Making / 3D+M Framework)

By applying the Data-Driven Decision Making (3D+M) process to the metrics shown in `Dashboard.png`, we can translate our visual data into immediate, actionable business strategies:

### 1. Data Discovery (What the Dashboard Reveals)
* **Revenue Drivers:** Electronics and Accessories dominate the platform, commanding a combined **89.75%** of total product sales space, while Office products heavily lag at just **10.26%**.
* **High-Margin Anchors:** While lower-cost items like Monitors (1,876 units) and Mice (1,753 units) move the most volume, **Cameras** generate the highest total profit despite having slightly lower sales volume.
* **Geographic Stability:** Sales are distributed almost perfectly across regions, with the **West (26.66%)** leading slightly and the **North (23.33%)** representing the lowest-performing territory.

### 2. Data-Driven Diagnostic (Why It Matters)
* **Seasonal Profit Resiliency:** Even though the *Monthly Sales by Region* chart shows intense seasonal spikes and drops, the *Monthly Profit* trend line remains remarkably stable. This proves that high-margin products (like Cameras and Monitors) act as a strong financial buffer during low-volume sales months.
* **Underutilized Verticals:** The low 10.26% share for Office products indicates an optimization bottleneck—either due to poor catalog visibility, lack of marketing push, or supply chain issues.

### 3. Actionable Decisions (The "Decision Making" Phase)
* **Strategic Product Bundling:** Based on the high volume of accessory sales (Mice/Keyboards), the business should implement automated cross-selling algorithms. For example, bundling a high-profit Camera or Laptop with a high-volume Mouse at a 10% discount to instantly increase the Average Order Value (AOV).
* **Inventory Allocation:** Shift storage and logistics priority toward the West and East regions during high-volume seasonal peaks to minimize shipping delays and maximize fulfillment efficiency.
* **Targeted B2B Marketing for Office Supplies:** Launch a dedicated corporate/B2B marketing campaign targeted at the North and South regions to lift the lagging Office category from 10.26% to a healthier 15% share.

### 4. Continuous Measurement (Tracking Success)
* Establish a monthly review of **Gross Margin Return on Investment (GMROI)** on all newly introduced tech bundles.
* Monitor regional customer acquisition costs (CAC) to ensure the North region's sales gap (currently at 23.33%) closes over the next two quarters without hurting profit margins.
---

## 🚀 How to Run This Project Locally
1. Clone this repository or download the `.twbx` file directly.
2. Open the file using **Tableau Desktop** or **Tableau Viewer** (100% Free). 
3. The clean data structure and assets are packaged safely inside the file!
