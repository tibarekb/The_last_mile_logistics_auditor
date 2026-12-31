# The Last Mile Logistics Auditor

[Explore the interactive audit on Tableau Public](https://public.tableau.com/app/profile/tibarek.mesfin.berassu/viz/logistics_dashboard_17987274652310/LastMileLogisticsAudit). Click a card across the top to switch analyses.

## Executive summary

Of 96,470 delivered Olist orders with valid promised and actual delivery dates, **6,534 (6.77%) arrived late**. Of those late orders, 3,764 arrived more than five days after the promised date.

| Question | Finding |
| --- | --- |
| Where were customers most likely to receive a late order? | Alagoas had the highest late-delivery rate at 21.41% (85 of 397 orders). São Paulo had the most late orders by count (1,820). |
| How did distance relate to lateness? | Orders with an estimated seller-to-customer distance of at least 1,000 km arrived late 10.53% of the time, compared with 4.65% for distances under 250 km. |
| How did customers rate their orders? | On-time orders averaged 4.29 out of 5 stars. Orders 1–5 days late averaged 2.99, and orders more than 5 days late averaged 1.74. Across all late orders, the average was 2.27. |

Delays were associated with lower ratings. Even so, **67.48% of low-rated orders arrived on time**. Product quality and service are worth investigating alongside delivery performance. These comparisons alone cannot establish what caused a low rating.

## Project links

- [Delivery audit notebook](notebook/logistics-auditor.ipynb)
- [Interactive Tableau audit](https://public.tableau.com/app/profile/tibarek.mesfin.berassu/viz/logistics_dashboard_17987274652310/LastMileLogisticsAudit)

A separate presentation and an HTML or PDF notebook export are pending.

## Methods

The notebook averages multiple reviews for the same order before joining reviews to orders on `order_id`. It adds customer location on `customer_id`, validates the join relationships, and checks that the result retains one row per order. Delivery metrics include delivered orders with valid actual and estimated delivery dates.

| Delivery status | Calendar-day rule |
| --- | --- |
| On Time | Delivered on or before the promised date |
| Late | Delivered 1–5 days after the promised date |
| Super Late | Delivered more than 5 days after the promised date |

**Late deliveries (%)** includes both late groups. For each state, distance band, or product category, the numerator is the number of orders that missed the promised date and the denominator is the total number of eligible orders in that group. A low-rated order has an average review score of 2 stars or less.

### Candidate's choice: distance and customer reviews

The distance analysis uses seller and customer ZIP-code coordinates to estimate their separation. It groups orders by that estimate to compare delivery performance. Orders missing coordinates are excluded from the distance comparison and remain eligible for the other analyses. The review analysis examines both how often late orders received low ratings and how many low-rated orders arrived on time.

## Running the notebook

1. Place the Olist source CSVs in the project's `data/` directory, keeping their original filenames.
2. From the project root, install the [Python dependencies](requirements.txt) with `python -m pip install -r requirements.txt`.
3. Open [logistics-auditor.ipynb](notebook/logistics-auditor.ipynb) in Jupyter or VS Code and select the Python environment from step 2. Run the cells in order with `notebook/` as the working directory so the relative paths to `../data/` resolve.
