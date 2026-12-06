# E-Commerce Sales Performance Dashboard

An end-to-end analysis of an Indian e-commerce dataset (about 1 million orders, Jan 2025 to Oct 2026), built with **PostgreSQL** and **Power BI**.

> Replace the items in [square brackets] before publishing.

![Dashboard preview](images/sales_overview.png)

## Business Questions
1. How are revenue and profit performing overall?
2. Which categories, states and payment methods drive the business?
3. How does revenue change month to month, and what happens in the festive season?
4. How large are returns and cancellations?

## Dataset
| Table | Rows | Description |
|---|---|---|
| `orders` | ~998K | Order date, quantity, unit price, discount, status, payment method, rating, delivery days |
| `customers` | ~200K | City, state, age group, acquisition channel, Prime flag |
| `products` | 1,000 | Category, sub-category, brand, MRP, cost price |

## Tools
- **PostgreSQL**: storage and querying
- **Power BI**: data model, DAX measures, dashboard
- [Add Python / Excel here only if you used them]

## Approach
1. Loaded the three tables from PostgreSQL into Power BI.
2. Built a star schema: `orders` joined to `customers`, `products` and a separate Date table (one-to-many).
3. Wrote DAX measures (Revenue, Profit, Profit Margin %, Return Rate %, Cancel Rate %, Avg Rating).
4. Validated numbers before building visuals. `unit_price` already included the discount, so applying the discount again understated revenue. I caught this by comparing `unit_price` with `mrp` and checking `amount` against `quantity × unit_price`.
5. Built a Sales Overview page and a Key Insights page.

## Key Metrics (Delivered orders)
| Metric | Value |
|---|---|
| Revenue | ~₹260 Cr |
| Profit | ~₹52.6 Cr |
| Profit Margin | 20.25% |
| Return Rate | 7.16% |
| Cancel Rate | 5.22% |
| Avg Rating (rated orders only) | 3.79 |

## Key Insights
- **Concentration risk:** Electronics (~59%) and Home & Kitchen (~22%) bring in about 81% of revenue.
- **Festive spike:** October revenue is roughly double a normal month, so stock, staffing and ad spend need planning ahead of Sep-Oct.
- **Payments:** UPI is the most used method (~38% of orders), COD is ~20%. COD orders deserve a look for return and cancel risk.
- **Data note:** 2026 data ends in October, so the drop after October in the monthly chart is missing data, not a decline.

## DAX Example
```dax
Revenue =
CALCULATE(
    SUM('public orders'[amount]),
    'public orders'[order_status] = "Delivered"
)

Profit Margin % = DIVIDE([Profit], [Revenue])
```

## Next Steps
- Category-wise and brand-wise profit analysis
- Find orders sold below cost price and the discount levels behind them
- Compare acquisition channels by profit, not just revenue

## Files
- `SALES_DASH.pbix`: Power BI report
- `sql/`: queries [add your SQL files]
- `images/`: dashboard screenshots

## Contact
[Your Name] | [LinkedIn URL] | [Email]
