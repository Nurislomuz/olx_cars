**OLX Used Cars Dashboard**

An interactive Power BI dashboard exploring 62,000+ used car listings from OLX Uzbekistan.

**Key questions**
- How do year, mileage and condition relate to price?
- How do prices differ by brand, fuel type and transmission?
- How do listings and prices vary across regions?

**Dataset**

62,784 listings with 13 columns: brand, model, year, mileage, engine size, fuel type, transmission, body type, color, condition, owners, region and price (USD).

**Tools**
1. Power BI Service - I used Power BI Service to visualize the cleaned CSV file and build an interactive dashboard.
2. Power Query - I used Power Query to prepare the data. The column names were loaded as the first row of data, so I used "Use first row as headers". I also changed numeric columns from text to number types, because DAX functions such as AVERAGE and MEDIAN cannot calculate text values. For example, I changed year from String to Whole Number and replaced empty prices with 0.
3. DAX - I used DAX to create measures for the key metrics:
AVERAGE_PRICE and AVERAGE_KM show the average price and mileage.
MEDIAN_PRICE shows the typical price. It is less affected by very expensive cars than the average.
MEDIAN_ELECTRIC and MEDIAN_PETROL use CALCULATE with a filter to compare electric and petrol car prices.
