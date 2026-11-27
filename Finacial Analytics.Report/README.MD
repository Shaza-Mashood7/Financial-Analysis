# Financial Performance Dashboard

An interactive Power BI dashboard that analyzes revenue, expenses, budget and profit
across 900 transactions from January 2024 to December 2025.

![Dashboard](Images/dashboard.png)

## Key metrics

| Metric | Value |
|---|---|
| Total revenue | 10.91M |
| Total expenses | 7.05M |
| Net profit | 3.86M |
| Profit margin | 35.4% |

## Key insights

- Revenue came in about 2% (233K) below budget, and every department missed its budget.
- West is the top region by revenue and profit. East is the lowest.
- Revenue is spread evenly across the five categories (about 2.1M to 2.2M each).
- About 18% of revenue is still Pending or Overdue.

## Dashboard visuals

- **KPI cards:** total revenue, total expenses, net profit and profit margin %
- **Line chart:** revenue, budget, expenses and profit over time
- **Table:** profit margin by region and category, with red/grey/green icon rules
- **Waterfall chart:** revenue vs budget variance by department
- **100% stacked bar:** revenue by region and payment status
- **Bubble chart:** revenue vs margin by region (bubble size = expenses)

## Tools used

- Power BI Desktop (data model, DAX measures, visuals)
- Excel (source data)

## Key DAX measures

```
Total Revenue   = SUM(Table1[Revenue])
Total Expenses  = SUM(Table1[Expenses])
Net Profit      = [Total Revenue] - [Total Expenses]
Profit Margin % = DIVIDE([Net Profit], [Total Revenue])
```

## Project files

| File or folder | Description |
|---|---|
| `Financial Analytics Overview.pbix` | Power BI report. Open it in Power BI Desktop |
| `Finacial Analytics.pbip` | Power BI project file |
| `Finacial Analytics.Report/` | Report definition files |
| `Images/` | Dashboard screenshots |

## How to use

1. Download or clone this repository.
2. Open `Financial Analytics Overview.pbix` in Power BI Desktop.
3. Use the visuals to explore revenue, expenses and margins by region, category and department.

## Author

Shaza Mashood