# ETL, Pipelines, and Data Quality

## ETL and ELT
- **ETL:** extract data, transform it, then load it into the destination.
- **ELT:** extract and load first, then transform within the destination platform.

## Pipeline stages
Source discovery → ingestion → schema validation → cleaning → transformation → storage → quality checks → downstream use.

## Data quality dimensions
- Completeness: are required values present?
- Validity: do values follow expected formats and ranges?
- Uniqueness: are duplicate records controlled?
- Consistency: do related fields agree?
- Timeliness: is the data fresh enough?

## Practice
Create a small CSV ingestion pipeline that checks required columns, parses dates, handles missing values explicitly, reports duplicate rows, and writes a clean output plus a quality summary.
