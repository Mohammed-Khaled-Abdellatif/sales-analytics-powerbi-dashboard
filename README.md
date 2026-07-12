# Sales & Customer Analytics Dashboard (Power BI)

A four-page Power BI report analysing sales, profitability and customer behaviour for a retail dataset covering 2011 to 2015. Built as the capstone project for the Advanced Data Analytics Professional diploma at Epsilon AI Institute.

The report answers four questions in order: **How are we doing? Why? Who are our customers? What happens next?**

---

## Contents

| File | Description |
|---|---|
| `Sales_Analytics_Dashboard.pbix` | The Power BI file. Open in Power BI Desktop. |
| `screenshots/` | Page previews (see below) |

---

## The data

A retail sales dataset of roughly 8,000 transactions and 4,100 unique orders across 792 customers, spanning 2011 to 2015. Fields cover order date, country, city, product category and sub-category, product name, quantity, sales value, cost, and ship mode.

Headline figures across the full period:

| Metric | Value |
|---|---|
| Total sales | $2.35M |
| Total cost | $2.06M |
| Net profit | $283K |
| Gross margin | 12.06% |
| ROI | 13.71% |
| Customers | 792 |
| Transactions | 8,042 |

---

## Page 1: Descriptive Analysis

The headline view. KPI cards across the top (total sales, cost, net profit, gross margin, ROI, customer count, transaction count, unique orders) with a second row of averages (transaction average, average product cost, average revenue, min and max transaction).

Below that:
* Sales and net profit by year, with the profit line overlaid on the sales bars
* Sales running total by year
* Sales by category (Technology, Office Supplies, Furniture)
* Top 5 sub-categories by sales
* Top 5 countries and top 5 cities by sales and profit

The point of this page is to show that revenue grew every year while profit stayed flat and then collapsed in 2015. That gap is what the next page investigates.

## Page 2: Root Cause Analysis

A decomposition tree that drills from total sales down through country, city and product name. This lets you take any number on page 1 and walk backwards through the hierarchy to find what is actually driving it, without building a separate view for every combination.

Also includes top 5 products by sales and quantity, plotted together, which exposes products that sell in volume but contribute little revenue.

## Page 3: Customer Analysis

Two things here.

**RFM segmentation.** Every customer is scored on Recency (how long since they last bought), Frequency (how often they buy) and Monetary value (how much they spend). The combined score maps each customer into one of 11 segments:

| Segment | Customers |
|---|---|
| Champions | 38 |
| Loyal Customers | 74 |
| Potential Loyalist | 71 |
| New Customers | 145 |
| Promising | 68 |
| Need Attention | 41 |
| Cannot Lose Them | 64 |
| About to Sleep | 27 |
| At Risk | 144 |
| Hibernating | 102 |
| Lost | 18 |

The finding that matters: **At Risk (144) and Hibernating (102) together outnumber Champions and Loyal Customers combined.** A quarter of the base is drifting away. That is a retention problem, not an acquisition problem.

**Cohort analysis.** Unique customers per year split into new, repeat and lapsed ("last timers"). In 2011 every customer was new. By 2014, repeat and lapsed customers had both overtaken new customers, and by 2015 new acquisition had almost stopped. This is the same story the RFM segments tell, from a different angle.

## Page 4: Predictive Analysis

A 12-month sales forecast projected from the historical trend, with adjustable sliders for net profit increase rate and total cost increase rate so you can run scenarios against the forecast rather than a single fixed projection.

---

## How it was built

**Power Query** for the cleaning and shaping: type correction, removing duplicate order lines, building a proper date table, and creating the calculated columns needed for RFM scoring.

**DAX** for the measures. The main ones:

* Total sales, total cost, net profit, gross margin %, ROI
* Sales running total by year, using a cumulative pattern over the date table
* Transaction average, average revenue, average product cost
* Recency, Frequency and Monetary scores per customer, then a combined RFM score
* Segment assignment, mapping the RFM score to the 11 named segments
* New, repeat and lapsed customer counts per year, comparing each customer's first purchase date against the year in context
* The forecast measure, with the two rate parameters wired into it via what-if parameters

**Report design.** Four pages, a persistent KPI header across all of them, and a left-hand navigation panel so the four analyses read as one report rather than four disconnected views. Slicers for year, country, city, category and ship mode apply across the whole report.


---

## Author

**Mohammed Khaled Abdellatif**
[LinkedIn](https://www.linkedin.com/in/mohammedkhaledabdellatif) · Mohammedkhaled.abdellatif@gmail.com
