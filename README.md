# Marine Ecosystem Tracker Dashboard (Excel BI: Power Query, Power Pivot & DAX)

An interactive, dark-mode Business Intelligence dashboard built in Microsoft Excel to monitor global marine sensor telemetry alongside biological indicator species populations across **600,000+ records** and **800 active sensor nodes**.

> **Release Status (v1.0):** The **Global Overview** module, full Power Pivot data model, interactive navigation sidebar, and dynamic DAX engine are live and functional. Additional drill-down views (*Critical Zones*, *Ecological Impact*, and *Sensor Health*) are actively in development (see Roadmap below).

---

## 1. The Analytical Problem
Environmental monitoring programs generate massive volumes of raw physical sensor logs (temperature, pH, dissolved oxygen, salinity, battery voltage) separately from biological field surveys (indicator species counts). Analyzing these streams in isolation makes it difficult to detect ecological anomalies, track year-over-year (YoY) shifts, or flag failing hardware before data gaps occur.

---

## 2. Data Model & Architecture
* **Tools Used:** Microsoft Excel, Power Query (ETL), Power Pivot (Data Modeling), DAX (Time Intelligence & Dynamic Switching), PivotCharts.
* **Data Scale:** ~600,000+ combined rows spanning 15 years (`2010–2024`) across **800 active sensor nodes**.
* **Relational Schema:**
  * `Final_Clean_Database` (`1`) → `Biological_Fish_Data_Messy` (`*`) linked via a **`Composite_Key`** to join environmental sensor readings with biological fish observations.
  * `tbl_metrics` (Disconnected Parameter Table) powering dynamic chart switching between **Water Temp**, **pH Level**, and **Battery Alerts**.
* **Key DAX Engineering (13 Custom Measures):**
  * **Time Intelligence (`DATEADD`):** Dynamic Current vs. Prior Year (`Vs LY`) KPI cards and YoY variance (`Population_Yoy_Variance`, `Avg_pH_Previous`, `Avg_Water_Temp_Previous`, `Battery_Alerts_Previous`).
  * **Dynamic Metric Switching (`SWITCH`):** `Dynamic_Metric_Value` reads `Selected_Metric_ID` from `tbl_metrics` to update the main combo chart on the fly.
  * **Automated Insights & Alert Engine (`Dynamic_Insights_Narrator` & `Map_Alert_Switch`):** Evaluates active filter context and $\pm 5\%$ YoY thresholds to render plain-English status alerts inside the **Insights** card and drive numeric state codes for the spatial map.

---

## 3. Visual Proof

### Global Overview Dashboard (Dark-Mode UI)
![Global Overview Dashboard](01_global_overview_dashboard.png)

### Power Pivot Relational Data Model
![Power Pivot Data Model](02_power_pivot_data_model.png)

### Custom DAX Measures Engine
![DAX Measures](03_dax_measures.png)

---

## 4. Key Features (v1.0)
* **Interactive Year Timeline (`2010–2024`):** Recalculates all 4 KPI cards, YoY variance indicators, monthly trendlines, and the automated Insights narrator in real time.
* **Dynamic Metric Switcher:** Toggle the primary combo chart between *Water Temp*, *pH Level*, and *Battery Alerts* against Indicator Species counts without cluttering the canvas.
* **Spatial Distribution Map:** Visualizes global sensor node coverage across ocean basins.
* **Multi-Page Navigation Sidebar:** Operational navigation shell connecting all four planned analytical views.

---

## 5. Development Roadmap
* [x] **v1.0 — Data Pipeline & Global Overview:** Power Query ETL, Power Pivot composite-key schema, 13 DAX measures, and complete Global Overview UI.
* [ ] **v1.1 — Critical Zones:** Regional anomaly heatmaps and basin-level drill-downs *(in progress)*.
* [ ] **v1.2 — Ecological Impact:** Species life-stage and depth-zone correlation views.
* [ ] **v1.3 — Sensor Health:** Battery degradation tracking and maintenance priority queues.

---

## Repository Contents
* [`DAX_Measures.md`](DAX_Measures.md) — Full documented DAX layer (all 13 measures covering Time Intelligence, `SWITCH` parameter table, automated Insights narrator, and spatial alert state codes).
* `01_global_overview_dashboard.png` — Dark-mode Global Overview UI.
* `02_power_pivot_data_model.png` — Relational Power Pivot schema (`Composite_Key` + `tbl_metrics`).
* `03_dax_measures.png` — Power Pivot Manage Measures view.
