# Africa Economic Indicators Dashboard

An interactive Microsoft Excel dashboard analysing key economic indicators across 54 African countries from 2000 to 2014, built using World Bank data.

---

## Dashboard Preview

![Africa Economic Indicators Dashboard](dashboard_preview.png)

---

## Project Overview

This project was built to analyse and visualise economic trends across Africa using real-world World Bank data. The goal was to answer key business questions about regional economic performance, inflation, unemployment, and foreign investment — with a dedicated spotlight on Nigeria's economic trajectory over two decades.

The project demonstrates the full data analyst workflow: sourcing raw data, cleaning and transforming it, building analytical pivot tables, and presenting insights through an interactive dashboard.

---

## Tools Used

| Tool | Purpose |
|------|---------|
| Microsoft Excel (2021) | Primary analysis and dashboard tool |
| Power Query | Data loading, filtering and transformation |
| Pivot Tables & Pivot Charts | Data aggregation and visualisation |
| XLOOKUP | Cross-sheet data mapping |
| Excel Slicers | Interactive dashboard filtering |

---

## Data Source

- **Source:** World Bank World Development Indicators
- **Platform:** Kaggle — [World Development Indicators Dataset](https://www.kaggle.com/datasets/kaggle/world-development-indicators)
- **Coverage:** 54 African countries, 2000–2014
- **Indicators Used:**
  - GDP per capita (current US$) — `NY.GDP.PCAP.CD`
  - Inflation, consumer prices (annual %) — `FP.CPI.TOTL.ZG`
  - Unemployment, total (% of total labour force) — `SL.UEM.TOTL.ZS`
  - Foreign direct investment, net inflows (% of GDP) — `BX.KLT.DINV.WD.GD.ZS`
  - Population growth (annual %) — `SP.POP.GROW`

---

## Data Cleaning & Preparation

The raw dataset (547MB) required significant cleaning and transformation before analysis:

- **Power Query filtering** — loaded the 547MB Indicators.csv file into Power Query and filtered it down to African countries only using an Inner Join merge against a Country reference file, reducing the dataset from 4+ million rows to ~3,800 rows
- **Non-African country removal** — identified and removed Middle Eastern countries (Bahrain, Kuwait, UAE etc.) that were incorrectly included in the World Bank's MENA regional grouping
- **Region mapping** — built a manual reference table mapping all 54 African country codes to their sub-regions (West, East, North, Central, Southern Africa) and used XLOOKUP to add a Region column to the dataset
- **Calculated columns added:**
  - `Decade` — groups years into 2000s and 2010s using VALUE() to handle text-stored years
  - `Growth_Category` — buckets countries into High Growth (≥5%), Moderate Growth (2–5%), and Low/Negative Growth (<2%) based on calculated GDP growth rate
  - `Prev_Year_GDP` — uses XLOOKUP to retrieve each country's GDP value from the previous year
  - `GDP_Growth_Rate` — calculates year-on-year GDP percentage change per country

---

## Dashboard Features

The dashboard contains 6 interactive charts connected to 2 slicers (Region and Decade):

| Chart | Type | Description |
|-------|------|-------------|
| Avg GDP Per Capita by Region | Horizontal Bar | Compares average GDP per capita across 5 African regions for 2000s vs 2010s |
| Avg Inflation Rate by Region | Horizontal Bar | Compares average inflation rates across regions by decade |
| Avg Unemployment Rate by Region | Horizontal Bar | Compares average unemployment across regions by decade |
| Top 10 Countries by GDP Per Capita | Horizontal Bar | Ranks the 10 highest GDP per capita African countries |
| GDP Per Capita by Region: 2000s vs 2010s | Clustered Column | Shows regional GDP growth across both decades |
| Nigeria Economic Spotlight | Horizontal Bar | Shows Nigeria's inflation, unemployment, FDI and population growth for 2000s vs 2010s |

**How to use the dashboard:**
- Click any value in the **Region slicer** to filter all 6 charts to a specific African region
- Click any value in the **Decade slicer** to filter all charts to a specific time period
- Hold **Ctrl** and click to select multiple values in a slicer
- Click the **X icon** on any slicer to reset the filter

---

## Key Findings

1. **North and Southern Africa lead in GDP per capita** — North Africa averaged $3,527 and Southern Africa averaged $3,624 across the full period, significantly ahead of West Africa at $771, reflecting more diversified and industrialised economies
2. **Central Africa had the highest inflation in the 2000s** — averaging over 20%, likely driven by post-conflict economies such as the Democratic Republic of Congo, though this improved significantly in the 2010s
3. **Southern Africa has the highest unemployment rate** — consistently above 20% across both decades, largely driven by South Africa's historically high structural unemployment
4. **Nigeria's GDP per capita nearly quadrupled** — growing from an average of $776 in the 2000s to $2,750 in the 2010s (a 254% increase), yet FDI declined from 3% to 1% of GDP over the same period, suggesting growth was driven by internal factors such as oil revenues rather than foreign investment attraction

---

## Workbook Structure

| Sheet | Description |
|-------|-------------|
| RAW DATA | Original filtered dataset from Power Query — protected, not edited |
| CLEAN DATA | Working dataset with all calculated columns and region mapping |
| PIVOTS | All pivot tables powering the dashboard charts |
| REFERENCE | Country code to African sub-region mapping table |
| DASHBOARD | Final interactive dashboard — protected |

---

## Skills Demonstrated

`Power Query` `Data Cleaning` `XLOOKUP` `Pivot Tables` `Pivot Charts` `Dashboard Design` `Excel Slicers` `Calculated Columns` `Data Modelling` `Storytelling with Data`

---

## Author

**David Oladoyin**
Computer Science Graduate | Data & Business Analyst
[GitHub](https://github.com/KingDavid9999)
