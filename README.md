# Amsterdam Airbnb Market & Revenue Analysis

End-to-end exploratory and investment analysis of 5,700+ active Inside Airbnb listings in Amsterdam using **Excel** and **Tableau**.

🔗 **[View Interactive Dashboard on Tableau Public](https://public.tableau.com/views/AmsterdamAirbnbListingsAnalysis/AmsterdamAirbnbMarketRevenueAnalysis?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)**

## Dashboards

### 1. Market & Revenue Analysis
![Market & Revenue Dashboard](https://github.com/syed-khader/amsterdam-airbnb-market-analysis/blob/main/Amsterdam%20Airbnb%20Market%20&%20Revenue%20Analysis.png?raw=true)

### 2. Exploratory Data Analysis (EDA)
![EDA Dashboard](https://github.com/syed-khader/amsterdam-airbnb-market-analysis/blob/main/Amsterdam%20Airbnb%20Listings%20(EDA).png?raw=true)

## Key Market & Revenue Insights

* **The 2-Bedroom Investment Sweet Spot:** 1-bedroom units flood the market with **3,513 listings** (over 61% of total supply) at an average rate of **$270.00/night**. In contrast, 2-bedroom listings face less than half the competition (**1,361 listings**) while jumping **69% in nightly rate to $457.20** and increasing annual booked days from **192 to 206**.
* **The Location Revenue Paradox:** While the hotspot map confirms that the highest nightly rates cluster in central Amsterdam, inner-ring residential districts—such as **Watergraafsmeer ($76,426)**, **Zuid ($76,169)**, and **De Baarsjes - Oud-West ($75,451)**—outperform **Centrum-West ($70,075)** in estimated annual revenue due to stronger year-round occupancy.
* **Entire Homes Dominate Portfolio Returns:** Entire homes/apartments represent **75% of active supply (4,320 listings)** and generate **$78,344** in average annual revenue (**$401.10/night**)—more than double private rooms (**$33,496** at **$203.60/night**) and over three times hotel rooms (**$24,548** at **$226.70/night**).
* **Larger Units Capture Longer Stays:** Booked days scale steadily with property size, climbing from **160.6 days** for studios (0 bedrooms) to **229.8 days** for 3-bedroom homes and **232.8 days** for 5-bedroom properties, showing more resilient demand for family and group accommodations.
* **Mid-Tier Price Concentration:** Nightly rates follow a right-skewed distribution peaking in the **$225–$250/night** bracket (**498 listings**), indicating that competitive market pricing clusters in the upper-midrange tier rather than budget listings.

---

## Business Recommendations

* **Acquisition Strategy:** Investors entering the Amsterdam short-term rental market should prioritize **2- to 3-bedroom entire apartments** in high-occupancy inner-ring neighborhoods (**Zuid**, **De Baarsjes - Oud-West**, or **Watergraafsmeer**) rather than overpaying for saturated 1-bedroom inventory in Centrum-West.
* **Pricing & Positioning:** Hosts operating 1-bedroom units in outer districts (such as **Noord-West** at **231.1 booked days** or **Bijlmer-Oost** at **226.5 booked days**) can leverage high baseline occupancy to test incremental dynamic pricing increases during peak travel months.

---

## Data Cleaning & Feature Engineering (Excel)
* Filtered out inactive inventory (`has_availability = f`) and imputed missing `host_location` records as `"Unknown"`.
* Standardized 18-digit listing IDs and filtered extreme nightly price outliers above $1,000 to prevent visual skew.
* Engineered annual occupancy (`booked_days_365 = 365 - availability_365`) and revenue (`est_annual_revenue = price * booked_days_365`) proxy metrics.
