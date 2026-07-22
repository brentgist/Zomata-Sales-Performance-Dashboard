# Zomato Sales Performance Dashboard

## Project Overview

This project analyzes Zomato sales performance from 2017 through 2020 using Microsoft Power BI. The analysis focuses on overall sales trends, leading restaurants, top-performing cities, restaurant ratings, and restaurant pricing bands.

The goal is to identify the main drivers of sales performance and provide clear business recommendations based on the available transaction and restaurant data.

## Business Questions

How has total sales revenue changed over time?

Which restaurants generate the highest total sales revenue?

Which cities generate the highest total sales revenue?

Is there a relationship between restaurant ratings and total sales revenue?

Does restaurant pricing relate to total sales revenue?

## Dataset

The project uses two source files:

orders.csv

restaurant.csv

### Orders Table

Key fields include:

order_date

sales_qty

sales_amount

currency

user_id

r_id

### Restaurant Table

Key fields include:

id

name

city

rating

cost

cuisine

## Data Model

The Power BI model uses a one-to-many relationship:

restaurant[id] 1 → * orders[r_id]

The restaurant table acts as the dimension table, while the orders table acts as the fact table.

## Data Preparation

The following preparation steps were completed in Power Query:

Removed unnecessary index columns.

Checked for duplicate and missing records.

Converted restaurant ratings to decimal values.

Converted restaurant costs to whole numbers.

Replaced nonnumeric rating values with nulls.

Removed currency symbols and formatting characters from cost values.

Filtered unmatched or unusable restaurant records.

Created pricing bands for restaurant cost analysis.

Verified relationship keys used compatible data types.

Created year and month fields from the order date.

## Measures

The dashboard uses measures including:

Total Sales =
SUM(orders[sales_amount])

Total Transactions =
COUNTROWS(orders)

Total Cities =
DISTINCTCOUNT(restaurant[city])

Total Restaurants =
DISTINCTCOUNT(restaurant[id])

Because the dataset does not contain a unique order identifier, each row in the orders table is treated as one transaction.

## Dashboard Features

The dashboard includes:

Total Sales KPI

Total Transactions KPI

Total Cities KPI

Total Restaurants KPI

Sales trend over time

Top restaurants by sales

Top 10 cities by sales

Sales by restaurant rating

Revenue by restaurant cost band

Geographic sales map

Year/Month slicer

City slicer

Restaurant Name slicer

## Key Findings

Total sales were approximately ₹963.85 million.

Sales peaked during 2018 before declining toward 2020.

Domino's Pizza generated the highest restaurant-level sales.

Tirupati generated the highest city-level sales.

Restaurants rated approximately 3.8 to 4.3 generated the largest share of sales.

Restaurants in the Under ₹300 pricing band generated the highest total sales volume.

## Business Recommendations

Increase marketing investment in the strongest cities.

Study the practices of the highest-performing restaurant brands.

Continue promoting affordable and mid-priced restaurants.

Investigate the factors behind the post-2018 sales decline.

Evaluate restaurant performance using sales, pricing, and ratings together rather than relying on ratings alone.

## Dashboard Instructions

Use the available slicers to filter the report:

Year/Month: filters the dashboard by time period.

City: filters results to a selected city.

Restaurant Name: filters results to a selected restaurant.

Multiple slicers can be applied at the same time.

Dashboard Link

Add the published Power BI dashboard URL here:

PASTE POWER BI LINK HERE: https://drive.google.com/file/d/10U8HUgRSTfqtLGc6PQX_lFtRurFVb8dX/view?usp=drive_link 

## Project Files

├── README.md
├── Brent_Gist_Zomato_Sales_Analysis_Report.pdf
├── Dashboard_Link.txt
├── Dashboard_Instructions.txt
├── orders.csv
├── restaurant.csv
└── Zomato_Sales_Performance_Dashboard.pbix

## Tools Used

Microsoft Power BI

Power Query

DAX

Microsoft Excel

Limitations

The dataset does not contain a unique order identifier.

Total transactions are therefore calculated using the number of rows in the orders table.

Revenue totals by cost band may be influenced by the number of restaurants in each band.

The findings apply only to the supplied project data.

Author

Brent Gist
