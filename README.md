# PhonePe Pulse: Data Visualization and Exploration (Power BI)

An interactive Power BI dashboard built on the PhonePe Pulse data. It shows digital payment trends across Indian states and districts: transactions, transaction value, registered users and phone brands, from 2018 to 2022.

I built this to practise the full analyst workflow: cleaning data, building a data model, writing DAX, designing a dashboard and turning charts into business insights.

![Dashboard overview](page1_overview.png)

## Project at a glance

| Item | Details |
|---|---|
| **Domain** | Fintech |
| **Tool** | Power BI Desktop (Power Query, DAX) |
| **Data** | PhonePe Pulse (aggregated, map and top data) |
| **Period** | 2018 to 2022 |
| **Pages** | 3 (Overview, District Analysis, Insights) |

## Problem statement

The PhonePe Pulse repository has a lot of data on payments and users. The goal was to turn it into a clear, interactive dashboard that anyone can use to explore trends by year, quarter, state, district, transaction type and phone brand.

## Dataset

6 CSV files, taken from the PhonePe Pulse data:

| File | What it has |
|---|---|
| `aggregated_transaction` | Transaction count and amount by state, year, quarter and transaction type |
| `aggregated_user` | User counts and share by phone brand |
| `map_transaction` | Transactions by district |
| `map_user` | Registered users by district |
| `top_transaction` | Top districts by transactions |
| `top_user` | Top districts by registered users |

Source: [PhonePe Pulse on GitHub](https://github.com/PhonePe/pulse)

## What I did

### 1. Data cleaning (Power Query)
- Removed the extra index column from the files
- Fixed state names (for example `andaman-&-nicobar-islands` became `Andaman & Nicobar Islands`) so the map could read them
- Cleaned district names (removed the word "district" and used proper case)
- Checked the data types for year, quarter, counts and amounts

### 2. Data model
- Created 3 helper (dimension) tables with DAX: `States`, `Years`, `Quarters`
- Connected all 6 data tables to them with many-to-one, single-direction relationships, so one dropdown filters every table
- Added a `Metric` parameter table so the user can switch between amount, transactions and users

### 3. DAX measures

```DAX
Total Transaction = SUM(agg_transaction[trans_counts])

Total Amount = SUM(agg_transaction[amount])

Avg Transaction Value =
DIVIDE(SUM(agg_transaction[amount]), SUM(agg_transaction[trans_counts]))

Total Users = SUM(aggregated_user[user_counts])

Prev Year Amount =
VAR CurYear = MAX(Years[year])
RETURN
    CALCULATE([Total Amount], ALL(Years), Years[year] = CurYear - 1)

YoY Growth % =
DIVIDE([Total Amount] - [Prev Year Amount], [Prev Year Amount])
```

### 4. Dashboard design
- Purple theme to match the PhonePe brand
- 10 dropdown filters across the pages (year, quarter, state, transaction type, brand, metric and 4 district filters)
- Filled map of India, KPI cards, top 10 charts, a trend line, a YoY growth chart and a donut chart

## Dashboard pages

**Page 1: Overview.** Map, KPIs, top 10 states, brand chart, amount trend, YoY growth and transaction type share.

![Page 1](page1_overview.png)

**Page 2: District Analysis.** Top 10 districts by transactions, registered users and transaction amount.

![Page 2](page2_districts.png)

**Page 3: Business Insights.** Key findings and recommendations.

![Page 3](page3_insights.png)

## Key insights

- **Total volume:** about 72bn transactions and ₹121.41T in transaction amount across 2018 to 2022, with an average of about ₹1.69K per transaction.
- **States:** Maharashtra, Karnataka and Telangana lead in transactions. Maharashtra, Uttar Pradesh and Karnataka lead in registered users.
- **Districts:** Bengaluru Urban is at the top, with Hyderabad and Pune also among the biggest hubs.
- **Growth:** transaction amount rises every year, but YoY growth slows down, from about 290% in 2019 to about 87% in 2022. The market is growing, but at a slower speed.
- **Transaction mix:** [add the top two transaction types and their 87% of all transactions ].
- **Brands:** Xiaomi leads in registered users, followed by Samsung and Vivo.

Transaction amount rose from ₹1.62T in 2018 to ₹64.27T in 2022 (CAGR about 151%).

## Data notes and limitations

- The data stops at 2022, so this is a historical analysis and not a live dashboard.
- User counts are given per quarter. When I sum them across quarters, the same users can be counted more than once, so I use user numbers to compare states and brands and not as a count of unique users.
- The `top_` tables only list the top entries, so the district charts show the top districts and not every district.
- Insights come from what the dashboard shows and are not predictions.

## How to open it

1. Download `phonepe_dashboard.pbix` from this `dashboard` folder
2. Open it in Power BI Desktop (free)
3. If Power BI asks about the data source, point it to the CSV files from the dataset link above

Note: the map visual needs "Use Map and Filled Map visuals" turned on under File > Options > Security.

## Repository structure

```
phonepe-pulse-powerbi-dashboard/
├── phonepe_dashboard.pbix
├── page1_overview.png
├── page2_districts.png
├── page3_insights.png
└── README.md
```

## What I learned

- How to build a clean data model with dimension tables instead of joining everything into one big table
- Writing DAX for YoY growth using `CALCULATE` and `ALL`
- Why checking data accuracy matters (the user counts)
- Designing a dashboard that is easy to read: layout, colours and clear chart titles

## Contact

Built by **Sumedha**, B.Sc. Computer Application graduate, aspiring Data Analyst / Business Analyst.

- LinkedIn: [(https://www.linkedin.com/in/sumedha-jawanjal)]
- Email: [sumedhajawanjal2020@gmail.com]
