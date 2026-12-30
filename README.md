# Solar Power Plant Performance Dashboard

An Excel dashboard analyzing the 2025 performance of five solar plants.

> **Note:** The data is simulated for practice. It does not represent real plants.

## Objective
- Track energy generation, revenue and downtime
- Compare plants fairly using Capacity Utilization Factor (CUF)
- See how irradiance affects energy output

## Dataset
1,825 daily records (5 plants × 365 days).

Columns: Date, Month, Plant, State, Capacity (MW), Irradiance (kWh/m²), Energy (MWh), Downtime (hours), Tariff (Rs/kWh), Revenue (Rs lakh), CUF (%).

## Workbook Structure
| Sheet | Contents |
|---|---|
| Dashboard | 4 KPI cards and 6 charts |
| Analysis | Monthly and plant-wise summaries |
| Data | Daily records |

## Key Results
| KPI | Value |
|---|---|
| Total energy | 454,904 MWh |
| Total revenue | ₹145.6 crore |
| Fleet CUF | 16.0% |
| Total downtime | 772 hours |

## Insights
- Energy peaks in March to May and is lowest in July and August, following irradiance.
- Bravo generates the most energy, mainly because it has the largest capacity (100 MW).
- CUF is similar across plants (about 16%).
- Alpha has the most downtime (184 hours) and should be investigated first.

## Excel Features Used
SUMIFS, AVERAGEIFS, KPI cards, and line, area, pie, doughnut, radar and scatter charts.

## How to Use
1. Download `Solar_Power_Performance_Dashboard.xlsx`.
2. Open it in Microsoft Excel.
3. Start with the **Dashboard** sheet.

## Author
GitHub: [shankaroleti77-png](https://github.com/shankaroleti77-png)
