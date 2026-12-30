# NYC Airbnb Analysis: Where Demand Is, and What Drives It

Using Python, SQL, and Tableau, an end-to-end data analytics project looks at 102,058 NYC Airbnb listings to find trends in pricing, host portfolio size, availability, and guest review activity.

## Interactive Dashboards

**[View the interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/jay.vyas7309/viz/NYCAirbnbAnalysis_17984182259580/Demand)**

### Demand & Market Analysis
![Demand Dashboard](Projects/airbnb_analysis/images/Demand.png)

### Hosts & Policies

![Hosts and Policies Dashboard](Projects/airbnb_analysis/images/Hosts&Policies.png)

## Business Questions

1. **Host Portfolio Size:** How does host portfolio size relate to listing distribution, average price, and guest ratings?
2. **Pricing:** Which borough and room type combinations have the highest average prices?
3. **Guest Demand:** Which neighbourhoods receive the highest average number of reviews per month?
4. **Minimum Stay:** Do neighbourhoods with high review activity allow shorter minimum stays?
5. **Host Verification:** Do verified hosts receive better ratings or more reviews per month than unconfirmed hosts?
6. **Availability:** Which boroughs have the lowest average annual availability, and what percentage of listings are available fewer than 60 days per year?
7. **Cancellation Policy:** Do listings with more flexible cancellation policies receive more reviews per month and better ratings?

## Tools

| Tool | Purpose |
|------|---------|
| Python | Data ingestion and pipeline automation |
| Pandas | Data profiling, validation, and export |
| SQL (SQLite) | Data cleaning, transformation, and business analysis |
| Tableau | Interactive dashboards and data visualization |
| Jupyter Notebook | Data profiling and pipeline execution |
| Git & GitHub | Version control and project documentation |

## Pipeline

```mermaid
flowchart LR
    A[Raw CSV] --> B[Data Profiling]
    B --> C[SQLite Database]
    C --> D[SQL Cleaning]
    D --> E[Data Validation]
    E --> F[SQL Analysis]
    E --> G[CSV Export]
    G --> H[Tableau Dashboards]
```

### Data Profiling

- Examined the original dataset containing 102,599 records and 26 columns.
- Identified missing values, duplicate records, inconsistent categories, and invalid numerical values.

### Data Cleaning

- Loaded the raw dataset into a SQLite database.
- Standardized column names and categorical values.
- Cleaned currency fields and validated numerical ranges.
- Handled missing and invalid values.
- Removed 541 exact duplicate records.
- Produced a cleaned dataset containing 102,058 records and 22 columns.

### Data Analysis

Answered seven business questions using SQL techniques, including:

- Aggregate functions
- GROUP BY and HAVING
- CASE expressions
- Common Table Expressions (CTEs)
- Subqueries
- Conditional aggregation
- Custom sorting

### Data Visualization

Developed two interactive Tableau dashboards to communicate geographic demand patterns, pricing, listing availability, host characteristics, and cancellation policies.

## Key Findings

### 1. Host Portfolio Size

Approximately 88% of listings with known portfolio sizes were associated with hosts reporting five or fewer listings. Average prices remained relatively consistent across portfolio sizes, while average ratings increased slightly from 3.24 to 3.40 as portfolio size increased.

### 2. Price by Borough and Room Type

Average prices varied surprisingly little across boroughs and room types, ranging from approximately $602 to $645 among combinations with at least 50 eligible listings. Manhattan hotel rooms were the only exception, averaging approximately $682. This limited price variation raises questions about the reliability of the dataset's pricing information.

### 3. Neighbourhood Review Activity

Eight of the ten neighbourhoods with the highest average monthly review activity were located in Queens, while the remaining two were in the Bronx.

Several high-ranking neighbourhoods were located near LaGuardia Airport (LGA) and John F. Kennedy International Airport (JFK), suggesting that airport proximity may be associated with higher guest demand.

### 4. Minimum Stay Requirements

Neighbourhoods with the highest review activity had shorter average minimum stay requirements than other neighbourhoods.

Approximately 78.7% of listings in the top ten neighbourhoods allowed stays of two nights or less, according to the Tableau dashboard.

<!-- TODO: Verify the 78.7% result against SQL and insert updated average minimum nights and comparison percentage. -->

### 5. Host Verification

Verified and unconfirmed hosts both averaged 1.16 reviews per month. Verified hosts had only a slightly higher average rating of 3.29 compared with 3.27 for unconfirmed hosts, indicating little observed difference in guest response.

### 6. Listing Availability

Brooklyn had the lowest average annual availability at 122.73 days, with 45.2% of eligible listings available fewer than 60 days per year. Staten Island had the highest average availability at 196.17 days.

### 7. Cancellation Policy

Flexible and moderate cancellation policies averaged 1.17 reviews per month, compared with 1.15 for strict policies. All three policies had the same average rating of 3.28, indicating minimal differences in guest response.

## Limitations

- **Potentially Synthetic Data:** Average prices are unusually consistent across boroughs and room types. Additionally, host verification statuses and cancellation policies are distributed almost evenly. These patterns suggest that parts of the Kaggle dataset may be synthetic or artificially generated, although this has not been independently confirmed. Price-based findings should therefore be interpreted with caution.
- **Demand Estimation:** Reviews per month are used as a proxy for guest demand rather than actual booking activity.
- **Airport Proximity:** The geographic concentration of review activity suggests a possible relationship with airport proximity, but does not establish causation.
- **Availability:** Listing availability does not directly represent occupancy, as hosts may block dates for personal or operational reasons.
- **Pricing:** Listed prices do not necessarily represent actual transaction prices or realized revenue.
- **Host Information:** Reported host portfolio sizes may not correspond to the number of listings represented in the dataset.
- **Missing Values:** Missing values may reduce the sample size of individual analyses.
- **Correlation vs. Causation:** Observed relationships represent associations rather than causal effects.
- **Historical Data:** Findings reflect the supplied dataset and may not represent current Airbnb market conditions.

## Repo Structure

```text
airbnb_analysis/
│
├── data/                         # Local data, not tracked
│   ├── raw/
│   │   └── Airbnb_Open_Data.csv
│   └── tableau/
│       └── listings_clean.csv
│
├── database/                     # Generated locally
│   └── airbnb.db
│
├── notebooks/
│   ├── 01_profiling.ipynb
│   └── 02_pipeline.ipynb
│
├── sql/
│   ├── 01_clean.sql
│   └── 02_analysis.sql
│
├── images/
│   ├── dashboard_demand.png
│   └── dashboard_hosts.png
│
└── README.md
```

## How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/jayV388/jayV388-portfolio.git
cd jayV388-portfolio/Projects/airbnb_analysis
```

### 2. Install Dependencies

```bash
pip install pandas jupyter
```

### 3. Download the Dataset

**Source:** [Airbnb Open Data — Kaggle](https://www.kaggle.com/datasets/arianazmoudeh/airbnbopendata)

Download and extract the original CSV file.

Create the necessary local directories:

```text
data/raw/
database/
```

Place the downloaded dataset in:

```text
data/raw/Airbnb_Open_Data.csv
```

### 4. Run Data Profiling

Open and execute:

```text
notebooks/01_profiling.ipynb
```

### 5. Run the Data Pipeline

Open and execute:

```text
notebooks/02_pipeline.ipynb
```

This notebook loads the raw data into SQLite, executes the SQL cleaning script, validates the cleaned dataset, and exports the Tableau-ready CSV file.

### 6. Execute SQL Analysis

Connect to the generated SQLite database:

```text
database/airbnb.db
```

Execute the business queries located in:

```text
sql/02_analysis.sql
```

### 7. Explore the Tableau Dashboards

Connect Tableau to the generated dataset:

```text
data/tableau/listings_clean.csv
```

Alternatively, explore the published interactive dashboards using the Tableau Public links at the top of this README.

---

Raw data and generated database and CSV files are excluded from version control to keep the repository lightweight and reproducible.
