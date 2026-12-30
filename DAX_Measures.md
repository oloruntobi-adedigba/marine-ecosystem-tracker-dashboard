# DAX Measures Documentation — Marine Ecosystem Tracker

Complete calculation layer (**13 custom DAX measures**) built in **Excel Power Pivot** across `Final_Clean_Database` (sensor telemetry), `Biological_Fish_Data_Messy` (species surveys), and `tbl_metrics` (disconnected parameter table).

---

## 1. Environmental & Sensor Telemetry KPIs (Time Intelligence)

Calculates current-period metrics and shifts filter context back one year via `DATEADD` for Year-over-Year (`Vs LY`) KPI comparisons.

### Water Temperature
*Table: `Final_Clean_Database`*
```dax
Avg_Water_Temp_Current :=
AVERAGE(Final_Clean_Database[Avg_Water_Temp])

Avg_Water_Temp_Previous :=
CALCULATE(
    [Avg_Water_Temp_Current],
    DATEADD(Final_Clean_Database[Record_Date], -1, YEAR)
)
```

### Ocean pH Level
*Table: `Final_Clean_Database`*
```dax
Avg_pH_Current :=
AVERAGE(Final_Clean_Database[Avg_pH_Level])

Avg_pH_Previous :=
CALCULATE(
    [Avg_pH_Current],
    DATEADD('Final_Clean_Database'[Record_Date], -1, YEAR)
)
```

### Critical Sensor Battery Alerts (Below 11.0V)
*Table: `Final_Clean_Database`*
```dax
Battery_Alerts_Current :=
CALCULATE(
    COUNTROWS(Final_Clean_Database),
    Final_Clean_Database[Avg_Battery] < 11.0
)

Battery_Alerts_Previous :=
CALCULATE(
    [Battery_Alerts_Current],
    DATEADD('Final_Clean_Database'[Record_Date], -1, YEAR)
)
```

---

## 2. Indicator Species Population & YoY Variance

Aggregates biological observation counts across the 1-to-many `Composite_Key` relationship and calculates safe Year-over-Year percentage variance using `DIVIDE`.

*Tables: `Biological_Fish_Data_Messy`, `Final_Clean_Database`*
```dax
Total_Pop_Current :=
SUM(Biological_Fish_Data_Messy[Observation_Count])

Total_Pop_Previous :=
CALCULATE(
    [Total_Pop_Current],
    DATEADD(Final_Clean_Database[Record_Date], -1, YEAR)
)

Population_Yoy_Variance :=
DIVIDE(
    [Total_Pop_Current] - [Total_Pop_Previous],
    [Total_Pop_Previous],
    0
)
```

---

## 3. Dynamic Metric Switcher (Disconnected Parameter Pattern)

Reads the active slicer selection from `tbl_metrics` and dynamically swaps the metric plotted on the primary combo chart without duplicating visuals.

*Tables: `tbl_metrics`, `Final_Clean_Database`*
```dax
Selected_Metric_ID :=
MIN('tbl_Metrics'[Sort_ID])

Dynamic_Metric_Value :=
SWITCH(
    [Selected_Metric_ID],
    1, [Avg_Water_Temp_Current],
    2, [Avg_pH_Current],
    3, [Battery_Alerts_Current],
    BLANK()
)
```

---

## 4. Automated Insights & Spatial Alert Engine

Evaluates the active timeline year and aggregate population variance thresholds ($\pm 5\%$) using `VAR` and `SWITCH(TRUE(), ...)` to drive both the plain-English **Insights** card and numeric conditional state codes for the spatial map.

### Dynamic Narrative Generator
*Table: `Final_Clean_Database`*
```dax
Dynamic_Insights_Narrator :=
VAR Current_Year = YEAR(MAX('Final_Clean_Database'[Record_Date]))
VAR Pop_YoY = [Population_YoY_Variance]
RETURN
SWITCH(
    TRUE(),
    Current_Year = 2014, "CRITICAL ALERT (2014): Pacific Heatwave detected. 80% decline in Bluefin Tuna populations. Navigate to the Ecological Impact page for specific species breakdown.",
    Current_Year = 2019, "CRITICAL ALERT (2019): Atlantic Turbidity spike detected. 90% decline in Bottlenose Dolphins. Navigate to the Ecological Impact page for life-stage analysis.",
    Current_Year = 2023, "CRITICAL ALERT (2023): Indian Ocean Acidification. Green Sea Turtle larvae mortality at 100%. Navigate to the Ecological Impact page immediately.",
    Pop_YoY <= -0.05, "WARNING: Unexplained aggregate population dip of " & FORMAT(Pop_YoY, "0.0%") & " detected. Environmental parameters remain within normal bounds. Navigate to Ecological Impact to isolate the affected species.",
    Pop_YoY >= 0.05, "NOTE: Anomalous aggregate population surge of " & FORMAT(Pop_YoY, "0.0%") & " detected. Ecosystem capacity limits should be monitored.",
    "SYSTEM NORMAL: Ecosystem operating within expected baseline parameters. No critical variance detected."
)
```

### Spatial Map Alert State Switch
*Table: `Final_Clean_Database`*
```dax
Map_Alert_Switch :=
VAR Current_Year = YEAR(MAX('Final_Clean_Database'[Record_Date]))
VAR Pop_YoY = [Population_YoY_Variance]
RETURN
SWITCH(
    TRUE(),
    Current_Year = 2014, 2014, // Code 2014 = Pacific Crisis
    Current_Year = 2019, 2019, // Code 2019 = Atlantic Crisis
    Current_Year = 2023, 2023, // Code 2023 = Indian Crisis
    Pop_YoY <= -0.05, 2,       // Code 2 = Global Warning (Aggregate Dip)
    Pop_YoY >= 0.05, 3,        // Code 3 = Global Note (Anomalous Surge)
    0                          // Code 0 = System Normal
)
```
