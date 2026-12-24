# Funnel-and-Cohort-Retention-Analysis
Project Summary: Where Does an Online Retailer Lose Customers?
Tools: SQL (SQLite), Python (pandas, seaborn) | Dataset: UCI Online Retail (UK retailer, Dec 2010 – Dec 2011)
1. Project Objective
The goal of this project was to identify the exact stage where an online retailer loses its customers and determine which type of first-time buyer is least likely to return. Answering this helps pinpoint where to test a targeted retention offer.
2. Data Cleaning (SQL)
Starting with 541,909 raw transaction lines, four sequential cleaning rules were applied and logged in SQL:
Removed 135,080 rows with missing Customer IDs (cannot track users over time without an ID).
Removed 8,905 cancelled orders (invoices starting with 'C').
Removed 40 rows with zero or negative quantity or price (stock adjustments/free items).
Removed 5,192 exact duplicate rows.
This left 392,692 clean rows (72.5%), covering 4,338 customers and 18,532 invoices.
3. Methodology
Used SQL window functions (ROW_NUMBER, LAG, FIRST_VALUE, RANK) to rank orders per customer and build the purchase funnel.
Defined a "repeat" order as a subsequent purchase made within 90 days of the first order.
Restricted the funnel to the 3,362 customers whose first order was on or before 9 September 2011, ensuring everyone had a full 90-day observation window.
Grouped customers into monthly cohorts based on their first purchase month, supplemented by a 12-week weekly view.
4. Key Findings

Major Drop-off After the First Order: Out of 3,362 first-time customers, 1,599 (47.6%) placed a second order within 90 days, meaning more than half did not return. However, once a customer returns, loyalty improves: 49.3% (788 customers) of second-order buyers went on to place a third order.

Low, Flat Cohort Retention with Seasonal Spikes: In most monthly cohorts, only 15% to 30% of customers remain active in any subsequent month. Every cohort spikes in November 2011 due to pre-holiday gift buying rather than genuine loyalty. (December 2010 is inflated because it includes pre-existing customers, and partial December 2011 data was excluded). The weekly view confirms a roughly monthly reorder rhythm, rising from 3.6% in week 1 to ~6% by weeks 4–6 before flattening out.

Small First Orders Are the Weakest Segment: Repeat rates scale directly with first-order value:

Under 150: 39.3% repeat rate (278 of 708 customers)

150 to 400: 45.9% repeat rate (770 of 1,676 customers)

400 and above: 56.3% repeat rate (551 of 978 customers)

There is a 17 percentage-point gap between the lowest and highest spenders, whereas location plays a minimal role (UK: 47.1% vs. Non-UK: 51.3%).

5. Business Recommendation
Test a follow-up retention offer sent within 30 days to first-time customers who spend under 150, using a holdout control group to measure the lift in 90-day repeat rates before scaling.
Estimated Impact: If the under-150 group matched the middle band's repeat rate (45.9%), it would generate roughly 47 additional repeat customers. At an average order value (AOV) of 480, that represents an upper-end revenue opportunity of about 22,500.
6. Limitations

Data covers a single retailer over ~13 months with many B2B buyers, which may not generalise to standard B2C shops.

The link between first-order value and repeat rate is correlational, not necessarily causal.

The 400+ band contains extreme outliers (e.g., a single first order of 77,183.60), so medians would be more robust than averages.

Exact duplicate rows were assumed to be data-entry errors, and holiday seasonality impacts every cohort.
