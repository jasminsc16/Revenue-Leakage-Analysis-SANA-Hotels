# Revenue Leakage Analysis - SANA Hotels

# Hotel Booking Cancellations: Revenue Leakage Analysis

**BLUF:** Cancellations on far-ahead Online TA bookings climbed in 2017. About 34% of expected room revenue was canceled across two hotels, and Online TA bookings with no deposit account for roughly 78% of it. Requiring a deposit or a tighter cancellation window on bookings made 90+ days ahead is the most targeted fix, worth roughly €1–3M in illustrative scenarios.

## Background
SANA Hotels, a Portuguese hotel group founded in 1999, operates Myriad by SANA (a city hotel) and EPIC SANA Algarve (a resort hotel). This portfolio case study analyzes 119,389 bookings (July 2015 – August 2017) to find where canceled bookings are costing revenue and what operations, marketing and finance could do about it. The goal is operational improvement; cancellation rates are in line with European benchmarks, but one pattern is getting worse.

## Key areas
* **Cancellation leakage:** Quantifies expected, realized and unrealized revenue by hotel, market segment, deposit type, and channel.
* **2017 deterioration:** Online TA cancel rates for bookings made 31+ days ahead rose in 2017 (91–180 days: 39% to 47%; 181–365 days: 44% to 56%), while short-lead bookings stayed flat.
* **Recovery scenarios:** Sizes three levers: a deposit or tighter cancellation window on long-lead bookings, fewer Online TA cancellations, and reselling late-canceled rooms.

## Limitations
Revenue is ADR x nights (extras excluded). Scenarios are illustrative, and stricter terms may cost bookings. The data cannot explain why cancellations rose. Non-refundable bookings (99% cancel rate, deposits possibly kept) are excluded from the headline. Duplicate rows are flagged, not removed.

## Data and tools
Public hotel booking demand dataset (TidyTuesday). Independent portfolio project, not affiliated with SANA Hotels. Python (pandas, scikit-learn), Excel, and Tableau.

**Dashboard:** *Coming Soon* 


**Static Slides of Individual Charts:** [Revenue Leakage Analysis Slides](https://github.com/jasminsc16/Revenue-Leakage-Analysis-SANA-Hotels/blob/main/Revenue%20Leakage%20Analysis_Slide%20Version.pptx)


**Scripts:** 
[Loading and Exploring](https://github.com/jasminsc16/Revenue-Optimization-Analysis-SANA-Hotels/blob/main/01_load_and_explore.py)
[Timing, Trends, and Data Quality](https://github.com/jasminsc16/Revenue-Optimization-Analysis-SANA-Hotels/blob/main/02_timing_trends_data_quality.py)
[Scenarios and Modeling](https://github.com/jasminsc16/Revenue-Optimization-Analysis-SANA-Hotels/blob/main/03_scenarios_and_model.py)
[Exporting Tables and Tableau CSV](https://github.com/jasminsc16/Revenue-Optimization-Analysis-SANA-Hotels/blob/main/04_export_tables_and_tableau_csv.py)


**Data dictionary:** [Data Dictionary](https://github.com/jasminsc16/Revenue-Optimization-Analysis-SANA-Hotels/blob/main/data_dictionary.csv)

