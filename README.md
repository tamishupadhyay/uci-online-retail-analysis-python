# UCI Online Retail Analysis (2010-2011) - Python + Power BI

Exploratory analysis of one year of real transactions from a UK-based online gift retailer. The data was cleaned and analysed in Python (pandas, matplotlib, seaborn), then exported to Power BI for an interactive one-page dashboard.

The goal was to clean a messy real-world dataset and answer 7 business questions about sales, markets, products, cancellations and customers.

![Power BI dashboard](images/dashboard.png)

---

## Business problem

The company sells gift items online, mostly to wholesalers. I wanted to understand:

1. What does the monthly revenue trend look like, and when is the peak season?
2. How much revenue comes from the UK versus other countries, and which countries lead outside the UK?
3. Which products top the list by revenue, and how does that differ from the list by quantity?
4. What % of revenue do cancellations cost, and which products get cancelled most?
5. What % of customers bought more than once?
6. What share of revenue comes from the top 20% of customers?
7. Which days of the week bring the most orders?

---

## Dataset

- **Source:** [Online Retail II, UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii) (Chen, D., 2012, CC BY 4.0)
- **Sheet used:** Year 2010-2011 (1 Dec 2010 to 9 Dec 2011)
- **Size:** 541,910 rows, 8 columns
- **Grain:** one row = one product line on an invoice (one order can have many rows)
- **Currency:** British pounds (£)

The data file is not included in this repo because of its size. See "How to run" below.

---

## Data cleaning

Before cleaning, I explored the data and found duplicates, cancellations, zero and negative prices, non-product stock codes (postage, fees, discounts, vouchers) and blank Customer IDs. Each decision is explained in the notebook.

| Step | Rule | Rows removed | Rows left |
|---|---|---|---|
| Start | Raw data | - | 541,910 |
| 1 | Removed exact duplicate rows | 5,268 | 536,642 |
| 2 | Moved cancellations (Invoice starting with "C") to a separate table | 9,251 | 527,391 |
| 3 | Removed rows with Price ≤ 0 (stock adjustments, bad debt) | 2,512 | 524,879 |
| 4 | Removed non-product stock codes (POST, DOT, M, D, BANK CHARGES, AMAZONFEE, gift vouchers, etc.) | 2,339 | 522,540 |
| 5 | Removed 2 very large orders that were cancelled within minutes (ordering errors) | 2 | 522,538 |

- The cancellations table went from 9,251 rows to 8,666 after applying the same non-product and ordering-error rules.
- 131,387 rows (about 25%) have no Customer ID. I kept them for revenue questions and excluded them only for customer questions (Q5 and Q6).
- Not every stock code starting with a letter was a non-product. Some DCGS codes were real products, so I removed a specific list of codes instead of all letter codes.

---

## Key findings

| Question | Finding |
|---|---|
| Q1. Monthly trend | Revenue is steady from January to August, then rises and peaks in November 2011 (about £1.45M). September to November bring in about 36% of the year's revenue. |
| Q2. Markets | The UK brings in about 85% of revenue. Outside the UK, the Netherlands, EIRE, Germany, France and Australia make up about 71% of international revenue. |
| Q3. Products | The top earner (REGENCY CAKESTAND 3 TIER, £174k) and the top seller by units (WORLD WAR 2 GLIDERS, about 55,000 units) are different. 4 products rank high on both lists. |
| Q4. Cancellations | Cancellations cost about 2.3% of revenue (£230k of £10M). Before cleaning, this looked like about 8.7%. One product had about 3 times more units cancelled than any other. |
| Q5. Repeat customers | 2,828 of 4,333 customers (about 65%) placed more than one order. |
| Q6. Top customers | The top 20% of customers bring in about 74% of revenue. Just 20 customers bring in nearly 23%. |
| Q7. Busiest days | Thursday is the busiest day (about 21% of orders). Sunday is the quietest, and there are no orders on Saturday at all. |

---

## Recommendations

1. **Prepare for the pre-Christmas season:** increase stock and staff from August.
2. **Protect top customers:** the top 20% bring in most of the revenue, so they should get priority service or loyalty rewards.
3. **Grow key international markets:** focus on the Netherlands, EIRE, Germany and France to reduce dependence on the UK.
4. **Check the most cancelled product** (ROTATING SILVER ANGELS T-LIGHT HLDR) for quality, description or delivery problems.
5. **Win a second order from one-time buyers** (about 35% of customers) with follow-up offers.

---

## Power BI dashboard

After cleaning, I exported the clean sales table and the cleaned cancellations table from Python as CSV files and built a one-page dashboard in Power BI.

- **KPI cards:** Total Customers, Total Orders, Total Revenue, Avg Order Value and Total Revenue Lost
- **Charts:** monthly revenue, top 10 products by revenue, top 10 countries outside the UK, and orders by day of the week
- **Country slicer:** every visual updates for the selected country, except Total Revenue Lost, which always shows all countries because the cancellations table is not linked to the slicer
- **DAX measures:** SUM, DISTINCTCOUNT, DISTINCTCOUNTNOBLANK (so blank Customer IDs are not counted as a customer), DIVIDE and ABS
- **Day order:** a calculated column (`WEEKDAY`) with "Sort by column" so days show Monday to Sunday instead of alphabetically

All dashboard numbers match the notebook results.

---

## Limitations

- About 25% of sales rows have no Customer ID, so Q5 and Q6 cover only identified customers.
- Only one year of data, and December 2011 has just 9 days.
- Exact duplicates were assumed to be system errors.
- The reason for no Saturday orders cannot be found in the data.
- Most-cancelled products are ranked by units, not by money lost.

---

## Tools used

- Python 3
- pandas (cleaning and analysis)
- matplotlib and seaborn (charts)
- Jupyter Notebook
- Power BI Desktop (dashboard, DAX measures)

---

## How to run

1. Download `online_retail_II.xlsx` from the [UCI page](https://archive.ics.uci.edu/dataset/502/online+retail+ii).
2. Create a folder called `data` next to the notebook and put the file inside it.
3. Install the libraries:
   ```
   pip install pandas openpyxl matplotlib seaborn
   ```
4. Open `uci_online_retail_analysis.ipynb` and run all cells.
5. To view the dashboard, open `uci_online_retail_dashboard.pbix` in Power BI Desktop, or see the screenshot above.

---

## Repository structure

```
uci-online-retail-analysis-python/
├── uci_online_retail_analysis.ipynb
├── uci_online_retail_dashboard.pbix
├── images/
│   └── dashboard.png
└── README.md
```

---

## Author

**Tamish Upadhyay**

## Other projects

- [Olist e-commerce analysis (PostgreSQL + Power BI)](https://github.com/tamishupadhyay/olist-sql-powerbi)
- [Vendor performance analysis (Excel)](https://github.com/tamishupadhyay/vendor-performance-excel)
- [Dragon and Spice weekly report automation (n8n + PostgreSQL + AI)](https://github.com/tamishupadhyay/dragon-spice-ai-automation)
