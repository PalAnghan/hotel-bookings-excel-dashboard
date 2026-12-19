# Hotel Bookings Interactive Excel Dashboard

An end-to-end data analysis and interactive reporting project built in Microsoft Excel using the **Hotel Bookings** dataset (`hotel_bookings.csv`). Designed to track booking trends, cancellation behavior, Average Daily Rate (ADR), and estimated revenue across City and Resort hotels.

---

## Project Overview

- **Raw Dataset:** 119,390 booking records
- **Cleaned Dataset:** 87,396 unique records (31,994 duplicates removed)
- **Tools Used:** Microsoft Excel (PivotTables, PivotCharts, Slicers, Conditional Formatting, Data Validation, Advanced Formulas)
- **Color Theme:** Corporate Navy (`#0B1F3A`) & Teal (`#0F9D8A`)

---

## Key Metrics (Full Dataset)

| Metric | Value |
| :--- | :--- |
| **Total Bookings** | 87,396 |
| **Cancellation Rate** | 27.5% |
| **Average ADR ($)** | $106.34 |
| **Total Estimated Revenue** | $2,29,76,896 |

---

## Dashboard Features

- **4 Dynamic KPI Cards:** Connected to interactive dropdown filters (`Hotel`, `Market Segment`, `Booking Status`) via `COUNTIFS`, `AVERAGEIFS`, and `SUMIFS`.
- **4 Live PivotCharts:**
  - Monthly Bookings Trend (City vs. Resort Hotel) — Line Chart
  - Cancellation Rate (%) by Hotel — Clustered Column Chart
  - Average ADR ($) by Market Segment — Bar Chart
  - Top 10 Countries by Bookings — Bar Chart
- **Interactive Slicers:** Three slicers (`Booking_Status`, `market_segment`, `hotel`) connected via Report Connections to all 5 native PivotTables.
- **Conditional Formatting:** Automatic **red** highlight on `Canceled` rows (`reservation_status` & `Booking_Status`) and **green** highlight on `Checked-Out` rows.

---

## Workbook Structure

| Sheet Name | Purpose |
| :--- | :--- |
| `Dashboard` | Executive view with KPI cards, dropdown filters, 4 live PivotCharts, and 3 connected slicers |
| `Pivots_Table` | 5 native Excel PivotTables (Monthly Bookings, Cancellation Rate %, Avg ADR, Customer Type, Top 10 Countries) |
| `Lookups` | Meal Code reference table and dynamic `INDEX-MATCH`, `VLOOKUP`, and `IF` formula showcase |
| `Documentation` | Task checklist, data cleaning log, and workbook usage notes |
| `Clean_Data` | 87,396 cleaned records with live `VLOOKUP` (`Meal_Description`) and nested `IF` (`Stay_Tier_IF`) columns |

---

## Data Cleaning & Preparation

1. Removed **31,994 duplicate rows** (119,390 → 87,396 unique bookings).
2. Handled missing values:
   - `children` → `0`
   - `country` → `Unknown`
   - `agent` → `0`
   - `company` → `0`
3. Added calculated columns for `Total_Nights`, `Total_Guests`, `Est_Revenue`, `Booking_Status`, `Meal_Description`, and `Stay_Tier_IF`.

---

## Key Insights

- **Peak Season:** August records the highest booking volume (**11,257** total bookings).
- **Cancellation Comparison:** City Hotel has a higher cancellation rate (**30.04%**) compared to Resort Hotel (**23.48%**).
- **Highest ADR Segment:** Online TA generates the highest average daily rate (**$118.17**).
- **Top Market:** Portugal (`PRT`) leads all countries with **27,453** bookings.

---

## Author

**Pal Anghan** — Data Analyst  
- **GitHub:** [github.com/PalAnghan](https://github.com/PalAnghan)  
- **LinkedIn:** [linkedin.com/in/pal-anghan-7733402b4](https://www.linkedin.com/in/pal-anghan-7733402b4/)
