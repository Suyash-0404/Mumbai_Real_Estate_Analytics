# Mumbai Real Estate Analytics

A rental-market analysis project built from Mumbai property listings. The work covers data cleaning in Python, storage in Amazon S3, SQL analysis in Amazon Athena, and a two-page Power BI report.

## Business context

Rental listings are not always ready for analysis. Price and area fields can contain text, different units, extra numbers, missing values or ambiguous entries. Property attributes may also be incomplete, and duplicate listings can distort counts.

The aim of this project was to prepare the listing data carefully and make it easier to compare rental supply and asking-rent patterns across localities and property segments. The report is an exploratory view of the available listings; it is not a valuation model and does not represent every property in Mumbai.

## Project at a glance

| Item | Details |
|---|---|
| Domain | Real estate – rental listings |
| Geography | Mumbai, India |
| Original dataset size | 23,405 rows |
| Exact duplicates removed | 3,111 |
| Rows after exact-deduplication | 20,294 |
| Preparation | Python, Pandas, NumPy |
| Cloud storage and SQL | Amazon S3, Amazon Athena |
| Reporting | Microsoft Power BI, Power Query and DAX |

The row counts above describe the deduplication stage. They should not be read as the number of records eligible for every rental metric: price, area and other fields have separate quality checks.

## Business problem and objective

The source data contained inconsistent price and area representations, repeated records and incomplete property attributes. A direct comparison of listings could therefore mix valid values with entries that needed review.

The objective was to create a usable analytical dataset and a report that lets a user explore listing distribution, rental-price indicators and property characteristics by locality and segment.

## CAR summary

**Challenge** — Raw property listings were not consistently structured for reliable comparison. In particular, price and area values needed parsing and validation, while duplicate and incomplete records needed to be identified.

**Action** — I used Python and Pandas to audit the source, remove exact duplicates, standardise text, parse price and area fields, derive rental measures and retain quality flags for records needing review. The raw and cleaned datasets were stored in S3, queried in Athena, and brought into Power BI for reporting.

**Result** — The work produced a cleaned analytical dataset and a two-page Power BI report for exploring Mumbai rental listings, locality-level patterns and property segments. The report supports investigation and comparison; it does not claim that listing prices are verified transaction prices or that observed relationships are causal.

## Questions explored and how they were analysed

The questions below describe the analysis built into the report. They explain the method used, rather than claiming a result that has not been documented with a verified query or chart value.

### 1. Where are the rental listings concentrated across Mumbai localities?

I used the cleaned locality fields to group listings and compare their counts. The locality distribution and map visuals in Power BI make it possible to see where the dataset has more or fewer listings; these counts describe the source listings, not the total housing supply in each area.

### 2. How do median monthly rent and median rent per square foot vary between localities?

I compared the two median measures across localities: monthly rent to understand the typical asking amount, and rent per square foot to put usable area and rent values on a comparable basis. The per-square-foot measure is restricted by the notebook's rent and area quality checks; records with ambiguous price or area formats are not treated as reliable inputs.

### 3. How do property type and BHK configuration relate to rental pricing?

I grouped the listings by property type and BHK category, then compared listing volume and rental-price measures across those groups. This uses the standardised property categories and parsed BHK and rent fields; it is a descriptive comparison, not proof that configuration alone determines rent.

### 4. How does furnishing status vary across property types?

I standardised the furnishing information and compared its distribution within property types. Missing or unspecified furnishing values are kept distinguishable rather than being silently treated as furnished or unfurnished, so the comparison reflects the information actually present in the listings.

### 5. Which property characteristics can be explored alongside rental pricing?

I used the report's property-segment visuals and decomposition tree to explore rent-per-square-foot patterns across available fields such as locality, BHK, floor category and construction year. The rent-per-square-foot calculation has stricter area and rent quality checks; records with ambiguous area formats are flagged for review instead of being treated as reliable measurements.

## Data preparation

The notebook documents the cleaning and validation work, including:

- Auditing missing values, unique values and duplicate records.
- Removing exact duplicates using the original source columns while retaining a source-row reference for traceability.
- Trimming text and standardising common missing-value tokens.
- Parsing price strings and retaining the parsed value, unit and quality status.
- Extracting area values and flagging entries with multiple numeric tokens or invalid formats.
- Parsing BHK, bathroom and balcony counts and retaining review statuses where needed.
- Normalising floor information and creating floor categories.
- Deriving monthly rent and rent-per-square-foot fields where the source values pass the relevant checks.
- Creating quality flags and validation summaries rather than forcing every record into a clean category.

A key decision was to preserve questionable records with flags where practical, instead of inventing values. In particular, rent per square foot should only be interpreted for records with a usable rental amount and a sufficiently reliable area value.

## Technical workflow

```text
Raw property CSV
      |
      v
Python / Pandas (Google Colab)
  - audit and deduplicate
  - standardise and parse fields
  - derive measures and quality flags
      |
      v
Amazon S3
  - raw source file
  - cleaned output
      |
      v
Amazon Athena
  - table and schema access
  - SQL queries and validation
      |
      v
Microsoft Power BI
  - data import and Power Query
  - DAX measures
  - interactive two-page report
```

This is the workflow implemented for the project. Python handled the main cleaning process; AWS Glue and DataBrew were not used in this project.

## Power BI report

### Page 1 – Mumbai Rental Market Overview

The overview page brings together headline rental indicators, locality-level comparisons, listing distribution and property mix. Slicers allow the report to be explored by relevant property and locality categories.

### Page 2 – Property Segments & Pricing Drivers

The second page focuses on differences across property segments, including furnishing, property type, BHK and other available characteristics. The decomposition tree is intended for exploratory drill-down, not causal explanation.

**Dashboard screenshots:** screenshots will be added to `screenshots/` and linked here once the final captures are available.

## Repository structure

```text
Mumbai_Real_Estate_Analytics/
├── README.md
├── .gitignore
├── requirements.txt
├── data/
│   ├── raw/
│   └── cleaned/
├── notebooks/
│   └── Mumbai_Real_Estate_Analysis.ipynb
├── sql/
├── dashboard/
│   └── Real Estate Analytics Dashboard.pbix
└── screenshots/
```

The `data/raw/` and `data/cleaned/` folders are placeholders for now. Dataset files will only be added if their source licence permits redistribution. Do not commit AWS credentials, secret keys, local configuration files or private account details.

## Running the notebook

1. Open the notebook in Google Colab or Jupyter.
2. Provide the original source CSV in the notebook environment. The notebook currently looks for `/content/Mumbai_property_details.csv` and a small set of fallback filenames.
3. Run the cells in order and review the validation outputs before using the exported cleaned file.
4. The notebook exports cleaned data and supporting quality/review files under its configured output directory.

The notebook includes Google Colab-specific upload/download code. A local Jupyter run may need the file-input and export cells adjusted.

## Limitations

- The dataset is a collection of listings and may not represent the full Mumbai rental market.
- Asking prices are not independently verified final rental agreements.
- Some records have missing or ambiguous price, area or property attributes.
- Rent-per-square-foot comparisons depend on reliable rent and area inputs; quality flags should be respected.
- The analysis is descriptive. It does not establish that a property attribute causes a higher or lower rent.
- The data is a snapshot, so it should not be treated as a live market feed.

## Skills demonstrated

Python and Pandas · Data cleaning · Data quality checks · Feature engineering · Amazon S3 · Amazon Athena · SQL · Power Query · DAX · Power BI reporting · Business analysis

## Author

**Suyash Milind Dustakar**  
GitHub: [Suyash-0404](https://github.com/Suyash-0404)
