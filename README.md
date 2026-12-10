
# Power BI Dashboard for Nexus Global Retail

## Overview

I built a Power BI dashboard for Nexus Global, a fictional retailer with operations in the USA, UK, UAE and Australia. The dashboard helps the leadership team track overall sales, see which products perform best in each market, and identify where the business could improve. Users can start with the headline KPIs and explore the sales, customer and product data behind them.

## Data and approach

I used the Nexus Global Retail dataset from the Complete Data Analytics Bootcamp. It includes 100 orders placed between January 2023 and March 2024, along with customer, product, country and category data.

I prepared the data in Power Query, built a star-schema model with a DAX calendar table, and created more than 40 DAX measures to track sales, compare performance over time, score customers by recency, frequency and spending (RFM), and flag customers at risk of churning.

The report has four analysis pages covering executive KPIs, sales, customers and products, plus a glossary. Users can filter by country, category and date to explore specific markets and periods.

## Key findings

**Three categories generated more than half of all sales.** Nexus Global recorded $36.6K in sales from 51 customers across 14 categories. Furniture ($7,766), Home Décor ($6,563) and Plumbing ($5,350) accounted for about 54% of that total. Lighting and Hardware each generated less than $1,500.

**Larger orders accounted for a substantial share of revenue.** Orders of $500 or more generated 45% of sales, and orders above $200 accounted for 88%. Orders below $200 contributed 12%. The average order was $366, compared with a median of $300. Plumbing was especially reliant on larger orders, which accounted for almost all of its sales.

**Curtains, wardrobes and cushion covers led individual product sales.** Linen Curtain Panels ranked first by revenue ($2,145), followed by Cedar Wardrobe Closet ($2,100) and Velvet Cushion Cover ($1,860). Three plumbing products also made the top seven. The Electric Water Heater, Kitchen Faucet and Platinum Shower Head generated $4,900 combined. Customer ratings ranged from 4.37 to 4.78 across categories, so I’d look at factors beyond ratings to understand the differences in sales.

**The USA led in sales and customer value.** The USA had the highest sales, the highest customer lifetime value at around $810, and the highest purchase frequency at about 2.5 orders per customer. The UK had the lowest customer lifetime value at around $600.

**Customer retention is the clearest opportunity.** By the end of the reporting period, 78% of customers hadn’t bought anything in more than 90 days. Just 43% had placed a repeat order, and customers averaged 1.96 purchases. The overall RFM score was 6.2 out of 15, which put the customer base in the dashboard’s *At Risk* segment. Recency was particularly weak at 1.75 out of 5. The dashboard flagged 100% of Standard customers in the UK, UAE and USA as at risk, compared with around 50% of Premium and VIP customers in the USA.

**Product bundles are worth testing.** Every order contained a single product, and customers bought an average of 1.96 distinct products over the period. Lighting stood out in the cross-selling analysis. Its customers bought about 1.3 products on average, the highest of any category, while Lighting generated $1,368 in sales overall. I’d test pairing lower-priced Lighting products with Furniture or Home Décor items to see whether those bundles increase average order value.
