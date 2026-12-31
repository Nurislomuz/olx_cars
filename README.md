# OLX Uzbekistan - Used Car Market Dashboard

An interactive two-page Power BI dashboard exploring 62,000+ used car listings from OLX Uzbekistan.

## Page 1: Market Overview

![Market overview](screenshots/overview.png)

### Key figures

![KPI cards](screenshots/kpi-cards.png)

| Metric | Value |
|---|---|
| Total listings | 62,784 |
| Total brands | 78 |
| Total models | 1,012 |
| Average price | $13,975 |
| Median price | $8,500 |
| Average mileage | 124,117 km |

### Brands and models

![Cars by brand](screenshots/brands.png)

![Top 10 models](screenshots/models.png)

- **Chevrolet** leads with about 35K listings (around 55% of the market).
- **Nexia** (8.2K) and **Lacetti / Gentra** (7.0K) are the most listed models.

### Regions and condition

![Top regions](screenshots/regions.png)

![Cars by condition](screenshots/condition.png)

- **Tashkent** has about 52% of all listings. The regions chart compares only the top 3 regions.
- Most cars are listed in **Excellent** (57%) or **Good** (35%) condition.

## Page 2: Price and Brand Analysis

![Price and brand analysis](screenshots/price-analysis.png)

### Mileage, year and transmission

![Median price by mileage](screenshots/mileage.png)

The median price generally **falls as mileage rises**, most sharply at low mileage.

![Median price by year and transmission](screenshots/year-price.png)

![Listings by transmission](screenshots/transmission.png)

**Automatic** cars have a higher median price than manual cars across the production years shown.

### Fuel type

![Listings and median price by fuel type](screenshots/fuel-type.png)

**Hybrid** (about $32K) and **electric** (about $28K) cars have the highest median prices.

### Brand prices

![Top 5 expensive brands](screenshots/expensive-brands.png)

![Top 5 cheapest brands](screenshots/cheapest-brands.png)

- **Cadillac** and **Porsche** top the expensive brands, although they have very few listings.
- **Moskvich** and **IJ** are among the cheapest brands.

## Features

- Page navigation between Overview and Price Analysis
- Slicers for fuel type and transmission

## Dataset

62,784 listings with 13 columns: brand, model, year, mileage, engine size, fuel type, transmission, body type, color, condition, owners, region and price (USD).

## Tools

- **Power BI Service:** dashboard design and visualization
- **Power Query:** column headers and data types
- **DAX:** measures such as:

```DAX
MEDIAN_PRICE = MEDIAN(c1[price_usd])

AVERAGE_KM = AVERAGE(c1[mileage_km])
```

## Limitations

- Prices are asking prices from listings, not final sale prices.
- Some mileage values look unreliable (for example, exactly 1,000,000 km).
- The charts show associations, not the isolated effect of each factor on price.
