# Supply Chain Performance Dashboard

An interactive supply chain analytics dashboard built to demonstrate demand forecasting, inventory optimization, vendor performance, and cost-savings analysis across a 12-week planning horizon.

**Live Demo:** [Add your GitHub Pages URL here once published]

---

## Overview

This dashboard simulates the kind of end-to-end planning view a Demand Planner, Buyer, or Supply Chain Analyst would use to monitor performance across SKUs, regions, and product categories. It surfaces the key trade-offs between service levels, working capital, and supplier reliability.

### Key Metrics Tracked

- **Forecast Accuracy** — MAPE-based weekly tracking (89% → 97.4% lift)
- **On-Time-In-Full (OTIF)** — Carrier and vendor combined performance
- **Inventory Availability** — Stock-on-hand vs target (+22% improvement)
- **Cumulative Cost Savings** — Excess & obsolescence reduction ($47.2K Q1)

### Visualizations Included

1. **Forecast vs Actual Demand** — Weekly trend with variance shading
2. **Vendor Compliance Gauge** — Doughnut chart with KPI average
3. **Inventory Health by SKU** — Combined bar + line (availability % and dead stock units)
4. **Cumulative Cost Savings** — Cumulative area chart
5. **Demand Mix by Category** — Donut breakdown by product category
6. **OTIF Trend by Region** — Multi-line trend with regional comparison

### Interactivity

- Filter by **Region** (North / South / East / West)
- Filter by **Product Category** (Raw Materials, Packaging, Finished Goods, Components)
- All charts and KPIs update dynamically

---

## Tech Stack

- **HTML / CSS / Vanilla JavaScript** — no build step required
- **Chart.js v4** — for all visualizations
- **Google Fonts** — Fraunces (display), JetBrains Mono (code), Inter (body)
- **CSS Variables** — full theme support, dark-mode optimized

---

## Dataset

The dashboard uses a synthetic dataset (`supply_chain_dashboard_data.csv`) representing:

- **12 weeks** of planning data (Q1 2025)
- **5 SKUs** across 4 product categories
- **4 regions** (North, South, East, West)
- **17 metrics per row** — forecast, actual, inventory, vendor compliance, cost savings, etc.

The data is realistic and matches real-world supply chain telemetry, but is entirely fabricated for portfolio purposes.

---

## How to Run Locally

1. Clone or download this repository
2. Open `index.html` in any modern browser
3. That's it — no build step, no dependencies to install

```bash
git clone https://github.com/your-username/supply-chain-dashboard.git
cd supply-chain-dashboard
open index.html
```

---

## How to Publish on GitHub Pages (Free Hosting)

1. **Create a new GitHub repository** named `supply-chain-dashboard`
2. **Upload these files:**
   - `index.html`
   - `supply_chain_dashboard_data.csv`
   - `README.md`
3. **Go to Settings → Pages**
4. Under "Source", select **Deploy from a branch** → `main` → `/ (root)` → Save
5. Wait 1-2 minutes
6. Your dashboard goes live at: `https://your-username.github.io/supply-chain-dashboard/`

---

## About the Author

**Govind Parihar** — Supply Chain Professional based in Etobicoke, Ontario

- 4+ years of experience across procurement, logistics, and demand planning
- Hands-on with SAP S/4HANA, advanced Excel (VLOOKUP, Pivot Tables, forecasting models), and ERP-driven supply chain workflows
- Post Graduate Diploma in Supply Chain Management (Lambton College, 2024)
- Bachelor of Management in Supply Chain (Mumbai University, 2020)

**Contact:** govindparihar3@gmail.com | (647) 897-5146

---

## License

This project is open source and free to use for portfolio reference. Data is synthetic.
