# 🍁 Executive Sales Performance Dashboard (Canada)

## 📊 Project Overview
This is an end-to-end Business Intelligence project designed to demonstrate advanced data modeling, intermediate SQL, and executive-level dashboarding. 

Using synthetic Canadian sales data (2024–2025), this project simulates a real-world scenario: analyzing regional performance, investigating a sudden revenue drop, and providing actionable recommendations to C-suite executives.

## 🛠️ Tech Stack
*   **Data Generation:** Python (`pandas`, `numpy`) 
*   **Database / SQL:** DuckDB (CTEs, Window Functions, Aggregations)
*   **Business Intelligence:** Power BI Desktop, DAX, Power Query

## 🗂️ Project Structure
*   `data/`: Contains the generated synthetic CSV files (`fact_sales`, `dim_date`, `dim_province`, `dim_product`, `dim_rep`).
*   `sql/`: Contains the Jupyter Notebook (`sql_exercises.ipynb`) used to load the data into DuckDB and run intermediate SQL queries.
*   `powerbi/`: The complete `.pbix` dashboard file.
*   `docs/`: Dashboard screenshots and project documentation.

## 💡 Key Insights & Business Story
1.  **The Atlantic Dip:** The Atlantic region experienced a severe 22% Year-over-Year revenue drop in Q4 2025.
2.  **The Discount Impact:** The scatter chart analysis proves that aggressive discounting (>15%) in the Atlantic region directly eroded gross margins compared to the national average (48%).
3.  **Recommendation:** Freeze discount approvals above 15% immediately and initiate Q1 coaching for Atlantic sales reps.

## 📈 Dashboard Pages
1.  **Executive Summary:** High-level KPIs (Total Revenue, Attainment %, Gross Margin %, YoY Growth) with a fiscal year slicer and monthly trend line.
2.  **Performance Drivers:** A Decomposition Tree for root-cause analysis (drilling from Region -> Province -> Category -> Rep) and a Scatter Chart highlighting the impact of discounting on margins.
3.  **Regional Story:** A monthly revenue trend highlighting the Atlantic Q4 drop, paired with an actionable executive callout box.

## 🖼️ Dashboard Preview
![Executive Summary](docs/Executive%20Summary.png)
![Performance Drivers](docs/Performance%20Drivers.png)
![Regional Story](docs/Regional%20Story.png)

## 🚀 How to View
1. Download the `.pbix` file from the `powerbi/` folder.
2. Open it using **Power BI Desktop** (free).
3. Use the **FiscalYear** slicer on Page 1 to interact with the data.