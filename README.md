
# AdventureWorks: Sales Performance & Customer Analytics

## Project Overview

This project presents an interactive, multi-page Power BI
business intelligence solution designed to analyse the sales,
customer, product and geographical performance of AdventureWorks,
a fictional global cycling retailer.

The solution transforms transactional data into actionable
business insights, supporting performance monitoring,
profitability analysis, customer segmentation and strategic
decision-making.

## Project Background

This project was initially developed as part of a hands-on
Power BI course on Udemy.

Building on the original project framework, I independently
customised the visual design, colour palette and selected
performance metrics to enhance the presentation and
analytical relevance of the report.

## Business Objectives

- Monitor overall sales and financial performance.
- Identify revenue growth trends and performance gaps.
- Evaluate product performance and profitability.
- Identify high-value customers and purchasing patterns.
- Analyse product return rates.
- Monitor actual performance against monthly targets.
- Explore geographical sales performance.
- Simulate the potential impact of product price adjustments.

## Tools and Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- Data Modelling
- Data Visualisation
- Business Intelligence
- AdventureWorks Dataset

  
## Data Modelling and Architecture

![AdventureWorks Data Model](Images/data-model.png)

The Power BI solution uses a hybrid dimensional data model
combining star and snowflake schema characteristics.

The model consists of:

- 2 fact tables
- 6 dimension tables
- 10 one-to-many relationships
- 9 active relationships
- 1 inactive relationship

### Fact Tables

| Table | Description |
|---|---|
| Sales Data | Contains sales transactions, order information, quantities and associated customer and product keys. |
| Returns Data | Contains product return transactions, return dates, quantities and territory keys. |

### Dimension Tables

| Table | Description |
|---|---|
| Calendar Lookup | Supports date-based analysis and time intelligence. |
| Customer Lookup | Contains customer demographic and segmentation attributes. |
| Product Lookup | Contains product attributes, costs and descriptions. |
| Territory Lookup | Supports country, regional and continental analysis. |
| Product Subcategories Lookup | Provides product subcategory classifications. |
| Product Categories Lookup | Provides higher-level product classifications. |

### Relationship Design

The model uses one-to-many relationships and
single-direction cross-filtering.

Shared dimensions, including Calendar, Product and
Territory, connect the Sales and Returns fact tables,
supporting consistent filtering across both business
processes.

The Customer dimension connects to the Sales fact table,
enabling customer-level analysis and segmentation.

The product dimension follows a snowflake structure:

Product Categories -> Product Subcategories -> Products

This structure enables hierarchical product analysis
at category, subcategory and individual product levels.

An inactive relationship between the Calendar and Sales
tables provides flexibility for alternative date-based
calculations.

### Data Modelling Benefits

- Supports consistent filtering across sales and returns.
- Enables hierarchical product performance analysis.
- Reduces duplication of descriptive product information.
- Supports customer and geographical segmentation.
- Provides a foundation for DAX time intelligence.
- Enables reusable business performance measures.
- Supports interactive, multi-dimensional reporting.

  
## Data Preparation and ETL

Power Query was used to extract, consolidate, clean
and transform data from multiple CSV files and a
folder-based sales data source.

The transformation process includes 47 visible applied
steps across eight core business tables, covering
file consolidation, data type standardisation,
record filtering, error handling, text transformation,
custom columns and calendar enrichment.

[View Detailed Data Preparation Documentation](documentation/data-preparation.md)


### Business Applications

The data model provides the analytical foundation for:

- Revenue and profitability analysis
- Product return rate analysis
- Customer segmentation
- Regional sales performance
- Month-over-month performance comparisons
- Product performance against targets
- Customer and product rankings
- What-if pricing analysis


## Key Performance Indicators

| Metric | Value |
|---|---:|
| Total Revenue | $24.9M |
| Total Profit | $10.5M |
| Estimated Profit Margin | 42.2% |
| Total Orders | 25.2K |
| Unique Customers | 17.4K |
| Revenue per Customer | $1,431 |
| Return Rate | 2.2% |
| Countries Covered | 6 |
| Sales Territories | 3 |

## Dashboard Pages

### 1. Executive Overview

![Executive Overview](Images/executive-overview.png)

Provides a consolidated view of business performance,
including revenue, profit, orders, returns and monthly
performance trends.

Key findings:

- Total revenue reached $24.9M, generating $10.5M in profit.
- Monthly revenue increased by 3.31% to approximately $1.83M.
- Monthly orders declined by 0.88% to 2,146.
- Accessories recorded approximately 17K category-level orders,
  followed by Bikes (13.9K) and Clothing (7K).
- Tires and Tubes emerged as the most ordered subcategory.
- Shorts emerged as the most returned subcategory.

Business insight:

Revenue increased despite declining monthly order volume,
suggesting a potential change in average order value,
pricing or product mix that warrants further investigation.

### 2. Geographical Analysis

![Geographical Analysis](Images/geographical-analysis.png)

Provides an interactive geographical representation of
business activity across six countries and three territories.

- North America: United States and Canada
- Europe: United Kingdom, France and Germany
- Pacific: Australia

Business value:

Supports regional performance analysis, market comparison
and geographical decision-making.

### 3. Product Performance

![Product Performance](Images/product-performance.png)

Evaluates individual product performance against monthly
revenue, profit and order targets.

The selected product, AWC Logo Cap, achieved:

| Metric | Actual | Target | Above Target |
|---|---:|---:|---:|
| Orders | 232 | 221 | 5.0% |
| Revenue | $4,040 | $3,765 | 7.3% |
| Profit | $1,373 | $1,280 | 7.3% |

The dashboard also incorporates an interactive price
adjustment parameter to simulate the potential effect
of pricing changes on product profitability.

Business value:

Supports product performance monitoring, pricing
decisions and profitability management.

### 4. Customer Insights

![Customer Insights](Images/customers-insights.png)

Analyses customer behaviour, purchasing patterns,
customer segmentation and revenue contribution.

Key findings:

- Approximately 17,400 unique customers.
- Average revenue per customer of $1,431.
- The highest-revenue customer generated approximately
  $12,408 across six orders.
- Average-income customers accounted for approximately
  46.9% of displayed income-segment orders.
- Low-income customers accounted for approximately 41.6%.
- High-income customers accounted for approximately 11.4%.
- Professional customers represented the largest displayed
  occupational segment.

The dashboard also features a dynamic ranking of the
top 100 customers by revenue.

Business value:

Supports customer segmentation, targeted marketing,
customer retention and high-value customer identification.

## Metrics Tracked

### Financial Metrics

- Total Revenue
- Total Profit
- Monthly Revenue
- Monthly Profit
- Revenue Growth
- Revenue per Customer
- Adjusted Profit

### Sales and Product Metrics

- Total Orders
- Monthly Orders
- Orders by Category
- Product Revenue
- Product Profit
- Total Returns
- Monthly Returns
- Return Rate
- Actual vs Target Performance

### Customer Metrics

- Unique Customers
- Customer Revenue
- Customer Order Volume
- Customer Ranking
- Orders by Occupation
- Orders by Income Level

## Technical Features

- Interactive report navigation
- Dynamic KPI calculations
- Time-based performance analysis
- Month-over-month comparisons
- Dynamic metric selection
- What-if pricing parameters
- Conditional formatting
- Customer and product rankings
- Actual-versus-target analysis
- Interactive geographical visualisation
- Date-range and regional filtering

## Personal Contributions

- Customised the dashboard colour palette and visual identity.
- Modified selected performance metrics.
- Documented key analytical findings and business insights.
- Evaluated business performance using quantitative indicators
  and percentage comparisons.

## Business Impact and Decision Support

The solution demonstrates the potential of business
intelligence to support:

- Executive performance monitoring
- Revenue growth analysis
- Product profitability management
- Product return investigation
- Customer segmentation and retention
- Regional market analysis
- Data-driven pricing decisions
- Self-service business reporting

These are potential decision-support benefits demonstrated
using a fictional business dataset, rather than measured
outcomes from a live commercial implementation.

## Key Learnings

Through this project, I strengthened my practical
understanding of:

- Translating business requirements into analytical metrics.
- Developing interactive Power BI dashboards.
- Applying DAX to business performance calculations.
- Analysing customer and product performance.
- Communicating analytical findings through visual storytelling.
- Connecting business insights with potential business actions.

## Data Accuracy Note

Calculated percentages are approximate and based on
rounded dashboard values. Category-level order counts
may overlap when an order contains products from
multiple categories.

## Acknowledgements

The original project framework was based on a guided
Power BI course on Udemy using the AdventureWorks dataset.

Independent visual and metric customisations were
introduced as part of my practical learning and
portfolio development.

## Author

Rukayyat Adelekan

Data & Business Intelligence Analyst

Portfolio: https://rukies01.github.io/

GitHub: https://github.com/rukies01/

