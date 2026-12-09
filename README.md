# ⚡ Egypt Cable Factory — End-to-End Supply Chain Intelligence (Power BI)

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power_Query-M-217346?style=for-the-badge)
![DAX](https://img.shields.io/badge/DAX-Data_Modeling-0078D4?style=for-the-badge)
![DEPI](https://img.shields.io/badge/DEPI-Graduation_Project-121110?style=for-the-badge)

An end-to-end Business Intelligence solution built in Microsoft Power BI. It analyzes **five full years of operations (Jan 2021 – Dec 2025)** of an Egyptian electrical cable manufacturing and export factory across **13 relational CSV tables (17,200+ raw rows)**. The data is simulated, with metal prices based on World Bank annual averages.

![Executive Overview](assets/01_overview.png)

## 📊 Executive KPI Snapshot (2021–2025)

| Supply Chain Pillar | Key Metrics | Core Finding |
| :--- | :--- | :--- |
| **Commercial Sales** | **$339.67M** Confirmed Revenue · **3,754** Orders · **15.0K km** | Revenue grew **+63%** ($50.7M → $82.6M); **63.0%** Domestic ($214.05M) vs **37.0%** Export ($125.61M). |
| **Production & Quality** | **89% OEE** · **97%** Plan Attainment · **3.47%** Avg Scrap | Strong plant health (Lines E & F at **90%** OEE), but **Line D night shift** spikes to **8.52% scrap** vs 4.46% day. |
| **Logistics & Export** | **78.9% OTD** · **5,133** Shipments · **$3.08M** Freight ($57.01/ton) | Sea freight delays run **5× longer** than trucks (**2.4d** vs **0.5d**); **22%** of export document sets are incomplete. |
| **Procurement & Stock** | **$250.47M** PO Spend · **54.4% Late POs** · **3.78d** Avg Delay | High material quality (**0.2%** rejection), but late vendors (**Hebei Steel 6.68d**) drive **LSHF overstock (253d cover)**. |

## 🛠️ Technical Highlights

- **Repeatable ETL (Power Query / M):** cleaned all 13 CSV tables with explicit multi-format date parsing (116 sales dates, 42 PO dates), deduplication (26 orders, 7 POs), sign and 10× price-spike fixes, `Market_Type` derived from `Country`, and anomaly flagging (0 orphan keys verified).
- **Dual-core star schema:** single-direction 1:\* relationships connect the Sales/Operations and Procurement wings through one `Calendar` table (2021–2025). The Calendar → Shipments relationship stays inactive and the redundant Products → Production_Orders path is omitted to avoid ambiguous filter paths.
- **Centralized DAX and interactive UX:** a dedicated `_measure` table with safe `DIVIDE` ratios, OEE (Availability × Performance × Quality), Latest Month MoM %, dynamic text insight cards, a Year slicer synced across pages, and a one-click **Reset Filters** bookmark.

## 🖼️ Dashboard Walkthrough

| 1. Executive Overview | 2. Sales & Customers |
|---|---|
| ![Overview](assets/01_overview.png) | ![Sales](assets/02_sales_customers.png) |
| **3. Production & Quality (OEE)** | **4. Logistics & Export** |
| ![Production](assets/03_production_quality.png) | ![Logistics](assets/04_logistics_export.png) |
| **5. Procurement & Inventory** | **Star-schema data model** |
| ![Procurement](assets/05_procurement_inventory.png) | ![Model](assets/06_data_model.png) |

## 🎯 Management Recommendations

1. **Fix export paperwork (P1):** enforce a pre-shipment LC and Certificate of Origin checklist (22% of document sets incomplete; 109 LC discrepancies, 93 missing CoOs).
2. **Manage supplier lead times (P1):** vendor scorecards and dual sourcing for chronic laggards (Hebei Steel Wire at 6.7 days on average, about 15 days in 2024; Arabian Smelting Co. at 6.1 days).
3. **Audit the Line D night shift (P1):** investigate the 8.5% night-shift scrap and the 26 runs above 20% scrap.
4. **Optimize transport and stock cover (P2):** reserve truck capacity (132 availability delays), add 3-day sea buffers, and lower reorder points on LSHF Compound (253 days of cover).
5. **Harden ERP data capture (P2):** validate dates, signs and unit prices at the source.

## 📁 Repository Structure

```
├── assets/       Dashboard screenshots and the data-model view
├── data/         The 13 CSV files and the metadata workbook
├── dashboard/    Power BI report (.pbix)
├── docs/         Project documentation and presentation
└── README.md
```

## 🚀 How to Run Locally

1. Clone the repository and open `dashboard/Egypt_Cable_Factory_Supply_Chain.pbix` in **Power BI Desktop** (Windows).
2. The report currently loads its tables from shared Google Drive links through Power Query. If a refresh fails (a link is private or has changed), download the CSV files from `data/` and change each query's `Source` step to point to the matching local file (**Transform data → Advanced Editor**). The saved data in the report opens and works without refreshing.
3. To see the Logistics map, go to **File → Options and settings → Options → Global → Security** and enable *Map and Filled map visuals*.

Full documentation and presentation slides are in [`/docs`](docs).


## 🚀 How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/MohamedZakariaa/Supply-Chain-Dataset-Analysis.git](https://github.com/MohamedZakariaa/Supply-Chain-Dataset-Analysis.git)
   cd Supply-Chain-Dataset-Analysis

Open the dashboard:
Launch dashboard/Egypt_Cable_Factory_Supply_Chain.pbix using Microsoft Power BI Desktop.

Point to the local data/ folder (if prompted on refresh):
Go to Home → Transform data → Data source settings, update the file path to your local data/ directory, then click Close & Apply and Refresh.
