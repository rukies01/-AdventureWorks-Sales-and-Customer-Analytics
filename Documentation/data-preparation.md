
# Data Preparation and Transformation

## Overview

The AdventureWorks project uses Power Query as its data
extraction and transformation layer, preparing raw business
data for dimensional modelling, DAX calculations and
interactive Power BI reporting.

The data preparation process integrates sales transactions,
product returns, customer information, product classifications,
calendar attributes and geographical information.

## Data Preparation Summary

- 13 queries in the Power Query environment
- 8 core business data tables
- 2 fact tables
- 6 dimension tables
- 47 visible applied steps across the core queries
- 4 product categories
- 10 sales territories
- 6 countries
- 3 geographical groups
- 8 derived calendar attributes

## ETL Workflow

Source Files
    -> Power Query
    -> Data Cleaning and Transformation
    -> Dimensional Data Model
    -> DAX Calculations
    -> Interactive Power BI Reporting

## 1. Sales Data

The sales data was imported using a folder-based connection,
allowing multiple source files to be consolidated into a
single transactional fact table.

### Applied Transformations

- Connected to the sales data folder.
- Filtered hidden files.
- Invoked a reusable transformation function.
- Renamed columns.
- Removed unnecessary intermediate columns.
- Expanded transformed file contents.
- Assigned appropriate data types.
- Removed the Source.Name metadata column.

### Business Value

The consolidated sales dataset provides the foundation
for revenue, order volume, profitability and historical
sales performance analysis.

The folder-based ingestion process also supports repeatable
data refreshes when compatible source files are added.

## 2. Returns Data

Returns data was imported from a CSV file and prepared
for product return analysis.

### Applied Transformations

- Imported the source CSV file.
- Promoted the first row to column headers.
- Converted ReturnDate to a date data type.
- Assigned whole-number data types to TerritoryKey,
  ProductKey and ReturnQuantity.

### Business Value

Supports return quantity analysis, product return rates,
historical return trends and geographical return analysis.

## 3. Customer Lookup

Customer data was prepared through data cleaning,
record filtering and attribute enrichment.

### Applied Transformations

- Imported customer data from a CSV file.
- Promoted column headers.
- Standardised data types.
- Applied multiple row-filtering operations.
- Removed records containing selected errors.
- Created a consolidated Customer Name column.

### Business Value

Supports customer identification, demographic segmentation,
customer revenue analysis, purchasing behaviour analysis
and high-value customer identification.

## 4. Calendar Lookup

The original calendar dataset was enriched with additional
date attributes to support time-based reporting.

### Derived Attributes

- Day Name
- Start of Week
- Start of Month
- Start of Quarter
- Month Name
- Month
- Year
- Start of Year

Appropriate data types were assigned to the original
and derived columns.

### Business Value

Provides a reusable date dimension for daily, weekly,
monthly, quarterly and annual performance analysis.

Supports time intelligence calculations and consistent
reporting period comparisons.

## 5. Product Lookup

Product information was prepared through data type
standardisation, text transformation and value replacement.

### Applied Transformations

- Imported product data from a CSV file.
- Promoted column headers.
- Applied data type conversions.
- Extracted text before a delimiter.
- Renamed columns.
- Replaced selected text values of "0" with "NA".

### Business Value

Provides descriptive product attributes for product
performance, profitability and classification analysis.

## 6. Product Categories Lookup

The product category table contains four categories:

- Bikes
- Components
- Clothing
- Accessories

### Applied Transformations

- Imported the source CSV file.
- Promoted column headers.
- Assigned appropriate data types.

### Business Value

Supports high-level product classification and
category-level business performance analysis.

## 7. Product Subcategories Lookup

The product subcategory table provides a more granular
classification of products.

### Applied Transformations

- Imported the source CSV file.
- Promoted column headers.
- Assigned appropriate data types.

### Business Value

Supports hierarchical product analysis across categories,
subcategories and individual products.

## 8. Territory Lookup

The territory dimension contains ten sales territories
across six countries and three geographical groups.

### Applied Transformations

- Imported the source CSV file.
- Promoted column headers.
- Assigned appropriate data types.

### Geographical Coverage

| Geographical Group | Territories | Countries |
|---|---:|---:|
| North America | 6 | 2 |
| Europe | 3 | 3 |
| Pacific | 1 | 1 |
| Total | 10 | 6 |

### Business Value

Supports regional, country-level and geographical
performance analysis.

## Power Query Skills Demonstrated

- CSV and folder-based data extraction
- Multi-file consolidation
- Reusable transformation functions
- Column expansion
- Header promotion
- Data type conversion
- Row filtering
- Error removal
- Column selection and removal
- Text extraction
- Value replacement
- Custom column creation
- Date attribute derivation

## Data Quality Considerations

The transformation process incorporates data type
standardisation, filtering and error removal.

Additional validation considerations include:

- Checking primary key uniqueness.
- Checking missing or unmatched foreign keys.
- Reviewing excluded customer records.
- Verifying date coverage and completeness.
- Reconciling sales and return calculations.
- Confirming that value replacements affect only
  the intended product attributes.

These checks are recommended validation activities
and are not presented as completed tests.

## Conclusion

The Power Query transformation process prepares
multiple source datasets for a unified business
intelligence reporting environment.

The resulting data model supports financial analysis,
customer segmentation, product profitability,
returns analysis and geographical performance reporting.

## Project Attribution

The initial transformation framework was implemented
as part of a guided Power BI course on Udemy.

This documentation describes the implemented workflow
and forms part of my practical learning and
portfolio development.
