# Power BI Assignment 2 – DAX & Data Visualization

An interactive Power BI dashboard built on an E-commerce dataset. It uses DAX calculated columns and measures, a star-style data model, and a set of visuals covering sales, profit, targets and geography.

## Dataset

| File | Description |
|------|-------------|
| `data/List of Orders.csv` | Order ID, Order Date, Customer Name, State, City |
| `data/Order Details.csv` | Order ID, Amount, Profit, Quantity, Category, Sub-Category, plus the calculated columns |
| `data/Sales Target.csv` | Monthly sales target per category, plus a Month Start column |

Cleaning applied: blank rows removed and text values trimmed.

## Data Model

Relationships are many-to-one:

- `Order Details[Order ID]` → `List of Orders[Order ID]`
- `List of Orders[Order Date]` → `Date Table[Date]`
- `Date Table[Month Start]` → `Dim Month[Month Start]`
- `Sales Target[Month Start]` → `Dim Month[Month Start]`
- `Order Details[Category]` → `Dim Category[Category]`
- `Sales Target[Category]` → `Dim Category[Category]`

`Date Table`, `Dim Month` and `Dim Category` are calculated tables.

## DAX

### Calculated columns (Order Details)

```DAX
Category Type = 'Order Details'[Category] & " - " & 'Order Details'[Sub-Category]

Revenue per Order = 'Order Details'[Amount] * 'Order Details'[Quantity]

Sales Category =
IF (
    'Order Details'[Amount] > AVERAGE ( 'Order Details'[Amount] ),
    "Above Average",
    "Below Average"
)
```

### Measures

```DAX
Order Count = DISTINCTCOUNT ( 'Order Details'[Order ID] )

Average Profit in Delhi =
CALCULATE (
    AVERAGE ( 'Order Details'[Profit] ),
    'List of Orders'[City] = "Delhi"
)

YTD Sales = TOTALYTD ( SUM ( 'Order Details'[Amount] ), 'Date Table'[Date] )
```

Supporting measures: Total Sales, Total Profit, Total Quantity, Max Profit Margin, Total Target, Min Target, and Min Target per category.

## Visuals

| Visual | Purpose |
|--------|---------|
| Cards | Total sales, sales target, order count, average profit in Delhi |
| Multi-row card | Minimum target per category |
| Clustered column | Target achievement by category |
| Donut | Maximum profit margin by sub-category |
| Line chart | Monthly sales trend |
| Scatter | Profit vs quantity |
| Matrix | Actual vs target by category and month |
| Map | Sales by city |
| Treemap | Sales by sub-category |
| Funnel | Order count by state |

## Key Results

- Total sales: 431,502 against a target of 435,900
- Total profit: 23,955
- Orders: 500
- Average profit in Delhi: 43.31
- Target achievement: Electronics 128.1%, Furniture 95.7%, Clothing 79.9%
- Best month: Jan-2019 (61,439). Weakest month: Jul-2018 (12,966)
- Top states by orders: Madhya Pradesh (101), Maharashtra (90)
- Top cities by sales: Indore (79,069), Mumbai (61,867)


