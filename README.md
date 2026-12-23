# OLX Used Cars Dashboard

An interactive Power BI dashboard exploring 62,000+ used car listings from OLX Uzbekistan.

## Dashboard overview

![Full dashboard](screenshots/dashboard.png)

## Key figures

| Metric | Value |
|---|---|
| Total listings | 62,784 |
| Total brands | 78 |
| Total models | 1,012 |
| Median price | $8,500 |
| Average price | $13,975 |
| Average mileage | 124,117 km |

The average price is much higher than the median because expensive cars pull it up.

![KPI cards](screenshots/kpi-cards.png)

## Brands and models

The charts show the top 5 models and brands by number of listings, and the most expensive and cheapest brands by median price.

- Chevrolet accounts for about 55% of all listings.
- Highest median prices: Cadillac, Porsche, Zeekr, Land Rover and Genesis. Some of these have very few listings.
- Lowest median prices: Moskvich, IJ, VAZ (Lada), GAZ and ZAZ.

![Brands and models](screenshots/brands.png)

## Price by year and transmission

The line chart compares the median price of automatic and manual cars by production year (after 1990). The pie chart shows the share of listings by transmission.

![Price by year and transmission](screenshots/price-by-year.png)

## Regions and condition

Tashkent has about 52% of all listings, followed by Samarkand (10%) and Bukhara (9%). The regions pie chart compares only these top 3, so its percentages differ from these. The donut chart shows listings by car condition.

![Top 3 regions](screenshots/regions.png)

![Car condition](screenshots/condition.png)

## Filters

Use the slicers to filter the dashboard by fuel type and transmission. KPI cards show rounded values (for example, 9K for the $8,500 median price).

## Dataset

62,784 listings with 13 columns: brand, model, year, mileage, engine size, fuel type, transmission, body type, color, condition, owners, region and price (USD).

## Tools

1. **Power BI Service** - visualizing the data and building the dashboard.
2. **Power Query** - using the first row as headers and changing numeric columns from text to number types.
3. **DAX** - measures such as:

```DAX
MEDIAN_PRICE = MEDIAN(c1[price_usd])

AVERAGE_KM = AVERAGE(c1[mileage_km])
```

## Limitations

- Prices are asking prices from listings, not final sale prices.
- Some mileage values look unreliable (for example, exactly 1,000,000 km).

## Next steps

- Add price by condition and price by mileage range.
