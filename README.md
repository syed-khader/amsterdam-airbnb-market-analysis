# Amsterdam Airbnb Market & Revenue Analysis

End-to-end exploratory and investment analysis of 5,700+ active Inside Airbnb listings in Amsterdam using **Excel** and **Tableau**.

🔗 **[View Interactive Dashboard on Tableau Public](https://public.tableau.com/views/AmsterdamAirbnbListingsAnalysis/AmsterdamAirbnbMarketRevenueAnalysis?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)**

## Dashboards

### 1. Market & Revenue Analysis
![Market & Revenue Dashboard](https://github.com/syed-khader/amsterdam-airbnb-market-analysis/blob/main/Amsterdam%20Airbnb%20Market%20&%20Revenue%20Analysis.png?raw=true)

### 2. Exploratory Data Analysis (EDA)
![EDA Dashboard](https://github.com/syed-khader/amsterdam-airbnb-market-analysis/blob/main/Amsterdam%20Airbnb%20Listings%20(EDA).png?raw=true)

## Key Insights
* **The 2-Bedroom Sweet Spot:** 1-bedroom listings dominate supply (3,513 listings at ~$270/night), while 2-bedroom listings have less than half the competition (1,361 listings) and jump 69% in average nightly rate to $457.20.
* **Location Revenue Paradox:** While nightly rates peak in central Amsterdam, inner-ring neighborhoods like **Watergraafsmeer ($76,426)** and **Zuid ($76,169)** generate higher estimated annual revenue than **Centrum-West ($70,075)** due to stronger year-round occupancy.
* **Entire Homes Drive Returns:** Entire homes/apartments generate **$78,344** in average annual revenue—more than double private rooms ($33,496).

## Data Cleaning & Feature Engineering (Excel)
* Filtered out inactive inventory (`has_availability = f`) and imputed missing `host_location` records as `"Unknown"`.
* Standardized 18-digit listing IDs and filtered extreme nightly price outliers above $1,000 to prevent visual skew.
* Engineered annual occupancy (`booked_days_365 = 365 - availability_365`) and revenue (`est_annual_revenue = price * booked_days_365`) proxy metrics.
