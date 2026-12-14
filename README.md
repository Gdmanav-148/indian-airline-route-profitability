# Indian Airline Route Profitability & Load Factor Optimization

An end-to-end aviation business intelligence project analyzing route-level revenue, operating costs, profit margins, and What-If fare/cost sensitivity across major Indian carriers (**IndiGo, Air India, Akasa Air, and SpiceJet**).

---

## Project Overview
Airline route profitability depends on balancing ticket yields, passenger volume, and operating block-hour costs. This project combines Python data engineering with an interactive three-page Power BI executive dashboard to:
- **Benchmark carrier and route performance** using standardized IATA city-pair mappings and weighted profitability KPIs.
- **Segment routes into strategic quadrants** (*Stars*, *Niche Gems*, *Volume Traps*, and *Bleeders*) based on passenger volume and profit margin medians.
- **Simulate fare and operating cost shocks** dynamically using What-If parameters to quantify net profit and margin impact in real time.

---

## Data Pipeline & Engineering (`notebooks/preprocessing.ipynb`)
- **Inputs:** Flight fare listings and DGCA city-pair aviation traffic datasets.
- **Standardization & Outlier Control:**
  - Mapped city/airport names to 3-letter IATA codes (`DEL`, `BOM`, `BLR`, `MAA`, `CCU`, `HYD`, `COK`, `AMD`, etc.) and normalized airline names (consolidating Vistara under Air India).
  - Applied `1.5 × IQR` capping per route to prevent extreme ticket price outliers from distorting median fare benchmarks.
- **Unit Cost & Profitability Modeling:**
  - Modeled narrow-body domestic operations (`A320neo` baseline: `180` seats, `84%` assumed load factor, `680 km/h` average block speed, and `₹1,45,000` operating cost per block hour).
  - Computed `gross_revenue_inr`, `operating_cost_inr`, `net_profit_inr`, `profit_margin_pct`, and 4-quadrant classifications into `data/clean_route_profitability.csv`.

---

## Interactive Power BI Dashboard (`powerbi/`)

### Page 1: Executive Overview
- High-level KPI cards for **Total Revenue (INR Cr)**, **Net Profit (INR Cr)**, **Profit Margin %**, **RASM-CASM Spread (INR)**, and **Total Passengers**.
- Interactive **Quadrant** and **Airline** slicers, What-If **Fare Change %** slider, dynamic carrier aircraft visual switcher via bookmarks, carrier net profit comparison, and route-level performance table.

![Page 1 - Executive Overview](powerbi/page1_executive_overview.png)

### Page 2: Route Quadrant & Scatter Analysis
- Quadrant performance breakdown (**Quadrant Profit Share %**, **Profit Margin %**, **Loss-Making Records**, and **Route Segment** count) with dropdown filters for **Quadrant**, **Airline**, and **Origin Airport**.
- Donut chart of net profit contribution by quadrant paired with the **Route Profitability Matrix** scatter plot mapping passenger volume against profit margin %.

![Page 2 - Route Quadrant and Scatter Analysis](powerbi/page2_quadrant_scatter_analysis.png)

### Page 3: Fare & Operational Cost Simulation
- Dual What-If parameter sliders (**Operating Cost Change %** and **Fare Change %**) driving real-time **Profit Impact (INR Cr)**, **Margin Impact (pp)**, **Simulated Net Profit (INR Cr)**, and **Simulated Margin %** KPIs.
- Baseline vs. simulated clustered bar charts by carrier, route-level impact table, and per-page **RESET** bookmarks.

![Page 3 - Fare and Operational Cost Simulation](powerbi/page3_fare_cost_simulation.png)

---

## Key DAX Measures
- **Weighted Profit Margin %:** `DIVIDE(SUM(clean_route_profitability[net_profit_inr]), SUM(clean_route_profitability[gross_revenue_inr]), 0)`
- **Margin Impact (pp):** `ROUND([Simulated Margin %] - [Profit Margin %], 2)`
- **Dynamic Simulation:** Parameterized revenue and operating cost scaling linked to `Fare Change %` and `Operating Cost Change %` What-If slicers.

---

## Repository Structure
```text
├── README.md
├── data/
│   └── clean_route_profitability.csv
├── notebooks/
│   └── preprocessing.ipynb
└── powerbi/
    ├── airline_route_profitability.pbix
    ├── page1_executive_overview.png
    ├── page2_quadrant_scatter_analysis.png
    └── page3_fare_cost_simulation.png