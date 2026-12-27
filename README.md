# Real Estate Data Analysis and Query Optimisation Using Apache Spark

## Project Overview

This project demonstrates the application of Apache Spark, PySpark and Spark SQL to analyse historical residential property sales and evaluate different data processing and query optimisation techniques.

The analysis investigates relationships between property characteristics and sale prices, including the number of bedrooms, bathrooms, floors, construction year, property size and view ratings.

In addition to real estate analytics, the project explores performance optimisation through data caching, Parquet file formats and data partitioning.

The project combines business data analysis with distributed data processing and data engineering techniques.

## Business Problem

Real estate organisations process large volumes of property sales records to understand market behaviour, evaluate property values and identify factors associated with sale prices.

As data volumes increase, traditional data processing approaches may become less efficient.

This project investigates how Apache Spark can be used to perform analytical queries on property sales data while evaluating different approaches to improving data processing efficiency and query execution performance.

## Project Objectives

- Import and process property sales data using PySpark.
- Transform raw CSV data into a Spark DataFrame.
- Develop analytical queries using Spark SQL.
- Calculate key real estate performance indicators.
- Investigate relationships between property characteristics and sale prices.
- Implement Spark caching to evaluate query performance.
- Convert data into the Parquet columnar storage format.
- Implement data partitioning based on property construction year.
- Compare query execution times across different processing approaches.
- Manage cached data and computational resources effectively.

## Technologies and Tools

- Apache Spark
- PySpark
- Spark SQL
- Python
- Spark DataFrames
- Apache Parquet
- Distributed Data Processing
- Jupyter Notebook
- CSV
- Git and GitHub

## Dataset Overview

The `home_sales_revised.csv` dataset contains historical residential property sales information.

The dataset provides information about property sale prices, construction dates, physical characteristics and view ratings.

### Key Variables

| Variable | Description |
|---|---|
| `id` | Unique property record identifier |
| `date` | Date the property was sold |
| `date_built` | Year the property was constructed |
| `price` | Property sale price |
| `bedrooms` | Number of bedrooms |
| `bathrooms` | Number of bathrooms |
| `sqft_living` | Total living area in square feet |
| `sqft_lot` | Total lot size in square feet |
| `floors` | Number of floors |
| `waterfront` | Indicates waterfront property status |
| `view` | Property view rating |

## Part 1: Data Extraction and Preparation

Apache Spark was used to load and process the residential property dataset.

The data preparation process involved:

- Initialising the Spark environment.
- Importing relevant PySpark SQL functions.
- Loading the CSV dataset into a Spark DataFrame.
- Examining the dataset structure.
- Registering the DataFrame as a temporary SQL view named `home_sales`.
- Preparing the data for SQL-based exploration and analysis.

The temporary view enabled the execution of SQL queries directly against the Spark DataFrame.

## Part 2: Real Estate Exploratory Data Analysis

Spark SQL was used to investigate property prices and evaluate the relationship between property characteristics and residential sale prices.

### 1. Four-Bedroom Property Sales Analysis

Calculated the average sale price of four-bedroom properties for each year of sale.

The analysis demonstrates the use of conditional filtering, date functions, grouping and aggregation to investigate historical property price movements.

### 2. Three-Bedroom and Three-Bathroom Property Analysis

Calculated the average sale price of properties containing three bedrooms and three bathrooms, grouped by construction year.

This analysis provides a basis for investigating how property age and residential characteristics relate to sale prices.

### 3. Large Residential Property Analysis

Investigated the average sale price of properties meeting the following conditions:

- Three bedrooms.
- Three bathrooms.
- Two floors.
- Living area of at least 2,000 square feet.

The results were grouped by construction year to explore pricing patterns across different property construction periods.

### 4. Property View Rating Analysis

Investigated the relationship between property view ratings and average sale prices.

Spark SQL was used to identify view-rating groups with an average property sale price of $350,000 or higher.

The query execution time was recorded to establish a performance benchmark for subsequent optimisation techniques.

## Business Questions Addressed

| Business Question | Analytical Focus |
|---|---|
| What is the average sale price of four-bedroom homes by year of sale? | Historical price analysis |
| How do prices of three-bedroom and three-bathroom homes vary by construction year? | Property characteristics and construction period |
| What are the average prices of larger residential properties across construction years? | Property size and configuration |
| Which view-rating groups have an average sale price of at least $350,000? | Property features and valuation |
| Does caching reduce query execution time? | In-memory processing |
| How does partitioned Parquet data affect query performance? | Storage and data engineering |
| Which processing approach delivers the shortest observed query runtime? | Performance benchmarking |

## Part 3: Spark Performance Optimisation

An important component of this project involves evaluating different approaches to executing analytical queries.

The same property view-rating query was executed using three different data processing approaches.

### Method 1: Uncached Spark SQL Query

The analytical query was initially executed using the original temporary view without caching.

The execution time was recorded as the baseline for subsequent performance comparisons.

### Method 2: Cached Spark SQL Query

The `home_sales` temporary view was cached using Spark's caching functionality.

The workflow involved:

- Caching the temporary view.
- Verifying that the view was registered as cached.
- Executing the property view-rating query again.
- Recording the query execution time.
- Comparing the runtime against the uncached baseline.

Spark caching enables frequently accessed data to be reused, potentially reducing repeated data processing and reading operations.

### Method 3: Partitioned Parquet Query

The original property dataset was converted into Apache Parquet format and partitioned by the `date_built` field.

The data engineering process involved:

- Writing the property records in Parquet format.
- Partitioning the dataset by construction year.
- Reading the partitioned Parquet data into Spark.
- Creating a new temporary SQL view.
- Executing the same analytical query.
- Recording the execution time.
- Comparing results with cached and uncached processing approaches.

Parquet is a columnar storage format designed to support efficient analytical data processing through compression and selective column reading.

## Performance Benchmarking

Three processing approaches were evaluated using the same analytical query.

| Processing Method | Description |
|---|---|
| Uncached Spark SQL | Original query execution without caching |
| Cached Spark SQL | Query execution using cached data |
| Partitioned Parquet | Query execution using columnar and partitioned data storage |

The performance evaluation focused on:

- Query execution time.
- Repeated data access.
- Data storage efficiency.
- Potential benefits of caching.
- Potential benefits of columnar storage.
- The trade-offs associated with different optimisation strategies.

The comparison demonstrates how data storage formats and processing configurations can influence analytical query performance.

Actual performance depends on dataset size, available computational resources, cache materialisation and query structure.

## Part 4: Spark Resource Management

Following the performance comparison, the cached `home_sales` temporary view was uncached.

The uncaching process involved:

- Removing the temporary view from Spark's cache.
- Verifying its cache status.
- Confirming that it was no longer registered as cached.

This demonstrates the importance of managing computational resources and releasing cached data when it is no longer required.

## Spark SQL Techniques Applied

| SQL Technique | Application |
|---|---|
| SELECT | Retrieve property records |
| WHERE | Apply property-specific conditions |
| AVG() | Calculate average property sale prices |
| ROUND() | Format numerical results |
| YEAR() | Extract the year of property sales |
| GROUP BY | Aggregate data by property characteristics |
| HAVING | Filter aggregated property prices |
| ORDER BY | Sort analytical results |
| Temporary Views | Execute SQL queries against Spark DataFrames |

## Data Engineering Techniques Applied

- Distributed data processing.
- Spark DataFrame operations.
- Temporary SQL view creation.
- SQL-based data transformation.
- Data aggregation.
- In-memory caching.
- Cache status verification.
- Parquet file conversion.
- Data partitioning.
- Query execution benchmarking.
- Computational resource management.

## Technical Skills Demonstrated

- Apache Spark
- PySpark programming
- Spark SQL
- Big data analytics
- Distributed data processing
- Data extraction and transformation
- SQL querying and aggregation
- Exploratory data analysis
- Financial and real estate analytics
- KPI calculation
- Query performance analysis
- Data partitioning
- Columnar storage processing
- Cache management
- Data engineering
- Analytical reporting

## Practical Applications

The analytical and engineering techniques demonstrated in this project can be applied across a variety of industries and business functions, including:

- Real estate market analytics.
- Property valuation analysis.
- Financial services analytics.
- Large-scale business intelligence.
- Data warehouse optimisation.
- Data lake processing.
- Enterprise data engineering.
- Sales and revenue analytics.
- Big data reporting.
- Cloud-based data analytics.

## Project Limitations

- Historical property sales prices may not represent current market conditions.
- Query execution times can vary depending on hardware and processing environments.
- Caching may not improve performance for every query or dataset.
- Cached queries may require an initial execution to materialise the cache fully.
- Partitioning benefits depend on the query's filtering conditions.
- The view-rating query does not directly filter by construction year, so partition pruning may not provide a significant benefit.
- A single query execution is insufficient to establish consistent performance improvements.

## Future Improvements

- Repeat performance tests to calculate average and median query execution times.
- Compare unpartitioned Parquet with partitioned Parquet.
- Investigate query execution plans using Spark's `explain()` method.
- Evaluate different partitioning strategies.
- Investigate the relationship between living area and property sale prices.
- Analyse year-over-year property price movements.
- Compare waterfront and non-waterfront property prices.
- Develop geographical property market visualisations if location data becomes available.
- Build a predictive property valuation model using Spark MLlib.
- Develop an interactive real estate analytics dashboard using Power BI or Tableau.
- Deploy the analytical workflow within a cloud-based Spark environment such as Azure Databricks.
- Explore Delta Lake for scalable data management.

## Conclusion

This project demonstrates an end-to-end big data analytics workflow using Apache Spark, PySpark and Spark SQL.

By combining real estate market analysis with distributed data processing, data caching, Parquet storage, data partitioning and query performance benchmarking, the project showcases how modern data engineering technologies can support scalable and efficient analytical solutions.

## Author

**Ola Olupeka — Data Analyst**

Python | SQL | Apache Spark | PySpark | Big Data Analytics | Data Engineering | Power BI | Business Intelligence
