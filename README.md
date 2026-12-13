# Airbnb Global Market Intelligence (Python + Power BI)

An end-to-end data cleaning, validation, and business intelligence project analyzing **279,712 Airbnb listings** and **5,373,143 historical guest reviews (2008–2021)** across **10 global cities**.

## Tools Used
* **Python (Pandas, NumPy):** Data cleaning, relational key auditing, outlier detection, and monthly review aggregation.
* **Power BI (DAX, Power Query):** Star-schema modeling, currency-safe pricing guardrails (`HASONEVALUE`), and interactive dashboard design.

## Dashboard Preview

### 1. Global Market Overview
![Market Overview](Screenshot%20(119).png)

### 2. Local-Currency Pricing & Property Analysis (Paris EUR)
![Pricing Analysis](Screenshot%20(120).png)

### 3. Host Performance & Operations
![Host Performance](Screenshot%20(121).png)

### 4. Historical Reviews & Guest Satisfaction Scores
![Reviews and Scores](Screenshot%20(122).png)

## Key Highlights
* **Market Supply:** **48.38%** of listings are concentrated in **Paris (23.13%)**, **New York (13.23%)**, and **Sydney (12.02%)**, with **Entire Place** rentals making up **65.07%** of supply.
* **Currency-Safe Pricing:** Implemented `HASONEVALUE(currency)` DAX guardrails across 9 local currencies (`EUR`, `USD`, `AUD`, `BRL`, `MXN`, `THB`, `ZAR`, `TRY`, `HKD`) and prioritized **Median** over Mean to neutralize 99th-percentile luxury outliers.
* **Host Performance:** Superhosts represent **15.05%** of unique hosts (`182,187`) but manage **17.85%** of all listings, maintaining an **86.56%** global response rate.
* **Demand Trajectory:** Reviews grew to a peak of **1.63M in 2019** before dropping **53.76% in 2020** (`755K`) due to COVID-19 travel restrictions.
