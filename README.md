
# Beyond the Paycheck: Finding the Best Metropolitan Areas to Launch a Career in Business Analytics

ISA 401 Final Project, Fall 2026, Team 16, Section B

**James Li | Miami University | Farmer School of Business**

## Submission

| Item | Link |
|---|---|
| Dashboard | https://public.tableau.com/shared/5YH59WM34?:display_count=n&:origin=viz_share_link |
| Recorded technical presentation | https://drive.google.com/file/d/18A-3z0q_sRLk_sxk-BcoXbv4gm1_ViNc/view?usp=sharing |
| This repository | https://github.com/lijames4533/isa401bfinalproject-lik44 |

## Team

| Member | What I built | Portfolio project entry |
|---|---|---|
| James Li | Research question development, data source identification, data acquisition, data cleaning and transformation, data integration, calculated analytical variables, data validation, exploratory analysis, Tableau visualizations, business storytelling, and project documentation. | https://github.com/lijames4533/portfolio |

I completed this project independently with the intention of developing a more comprehensive understanding of the entire business intelligence process.

While working independently presented additional challenges, it also provided me with the opportunity to take ownership of each stage of the project, from identifying relevant data sources and resolving data quality issues to developing meaningful analytical findings and communicating them through business visualizations.

## The Question

Which metropolitan areas in the United States offer the most attractive combination of employment opportunities, occupational compensation, purchasing power, housing affordability, and living conditions for individuals looking to launch a career in business analytics?

As a Business Analytics student approaching the next stage of my professional development, I have become increasingly interested in understanding where I might want to begin my career following graduation. While occupational compensation is certainly an important consideration, I believe there are many additional factors that deserve consideration when evaluating potential career destinations.

A metropolitan area offering a higher salary may not necessarily provide greater purchasing power, more affordable housing, or a stronger concentration of employment opportunities within a particular profession.

Through this project, I wanted to develop a resource that would not only help me better understand my own career opportunities but also provide meaningful insights to other Business Analytics students who may be navigating similar decisions.

Rather than analyzing a single existing dataset, I integrated five independent real-world data sources to develop a more comprehensive perspective on metropolitan career opportunities.

### Scope of the Analysis

The analysis focuses on the 50 largest Metropolitan Statistical Areas (MSAs) in the United States, based on 2024 American Community Survey population estimates. The geographic scope includes the 50 states and the District of Columbia and excludes Puerto Rico and micropolitan statistical areas.

The project also focuses on five occupational classifications associated with business analytics:

| SOC Code | Occupational Classification |
|---|---|
| 13-1111 | Management Analysts |
| 13-1161 | Market Research Analysts and Marketing Specialists |
| 15-1211 | Computer Systems Analysts |
| 15-2031 | Operations Research Analysts |
| 15-2051 | Data Scientists |

Business Intelligence Analysts were also investigated through the O*NET occupational directory. However, because Business Intelligence Analysts fall under the broader Data Scientists SOC classification, they were retained in a supplementary occupational reference table rather than treated as a separate occupation within the primary analytical dataset.

Given the project's intended audience, I also placed additional emphasis on Cincinnati, Cleveland, and Columbus to provide geographically relevant insights for Miami University students considering career opportunities within Ohio.

### Analytical Dimensions

The analysis evaluates metropolitan career opportunities through four primary dimensions:

- **Employment Opportunities:** Occupational employment, employment concentration, jobs per 1,000 jobs, and metropolitan unemployment rates.
- **Financial Opportunities:** Occupational wages, regional price levels, purchasing-power-adjusted compensation, and housing affordability.
- **Metropolitan Living Conditions:** Housing costs, household income, public transportation usage, and work-from-home patterns.
- **Occupational Preparation and Outlook:** National occupational preparation requirements and Bright Outlook classifications.

Rather than establishing a single universally optimal metropolitan area, the objective is to identify meaningful differences and trade-offs that can support more informed career and relocation decisions.

## Data Sources

I acquired and integrated five independent real-world data sources using multiple acquisition methods, including API requests, web scraping, and official downloadable data files.

| Source | Link | Method | One row is | Code |
|---|---|---|---|---|
| U.S. Bureau of Labor Statistics (BLS): Occupational Employment and Wage Statistics (OEWS), May 2024 | [OEWS Data Tables](https://www.bls.gov/oes/tables.htm) | Official ZIP archive download and Excel data import using `readxl` | An occupational estimate for a particular geographic area, industry, and ownership classification | [`01_acquire.Rmd`](markdowns/01_acquire.Rmd) |
| U.S. Census Bureau: American Community Survey (ACS), 2024 1-Year Estimates | [Census ACS API](https://api.census.gov/data/2024/acs/acs1.html) | API requests using `httr2` and JSON processing using `jsonlite` | A metropolitan or micropolitan statistical area with its selected demographic, economic, housing, and transportation estimates | [`01_acquire.Rmd`](markdowns/01_acquire.Rmd) |
| U.S. Bureau of Economic Analysis (BEA): Regional Price Parities (RPP), 2024 | [Regional Price Parities](https://www.bea.gov/data/prices-inflation/regional-price-parities-state-and-metro-area/) | Programmatic ZIP archive download, extraction, and CSV import using R | A geographic area and regional price category, with estimates across multiple years | [`01_acquire.Rmd`](markdowns/01_acquire.Rmd) |
| U.S. Bureau of Labor Statistics (BLS): Local Area Unemployment Statistics (LAUS) | [Metropolitan Annual Unemployment Rates](https://www.bls.gov/lau/metro-annual-unemployment-rates.htm) | HTML table extraction using `rvest` from a locally saved copy of the official webpage | A published geographic area and its annual unemployment rates | [`01_acquire.Rmd`](markdowns/01_acquire.Rmd) |
| O*NET OnLine: Occupational Directory | [O*NET Occupational Directory](https://www.onetonline.org/find/all) | Web requests using `httr2` and HTML table extraction using `rvest` | An O*NET occupational classification and its associated occupational attributes | [`01_acquire.Rmd`](markdowns/01_acquire.Rmd) |

### Data Source Contributions

Each data source contributes a different perspective to the research question.

| Source | Primary Contribution |
|---|---|
| BLS OEWS | Occupational employment, wage estimates, wage percentiles, employment concentration, and statistical uncertainty |
| Census ACS | Population, household income, housing costs, housing affordability, transportation, and work-from-home characteristics |
| BEA RPP | Regional differences in the overall price level, goods, housing, utilities, and other services |
| BLS LAUS | Metropolitan unemployment rates and broader economic context |
| O*NET | National occupational preparation requirements and Bright Outlook classifications |

The metropolitan datasets primarily represent 2024 estimates. The O*NET occupational directory was acquired on December 6, 2026, and provides supplementary national occupational context.

## Pipeline

The entire data acquisition, cleaning, integration, validation, and exploratory analysis process was conducted in R.

The analytical workflow is divided into four sequential R Markdown documents to maintain transparency, organization, and reproducibility.

| Step | File | What it does |
|---|---|---|
| 1. Acquire | [`markdowns/01_acquire.Rmd`](markdowns/01_acquire.Rmd) | Acquires five independent data sources through API requests, web scraping, and official downloadable files. Preserves the acquired data and documents the acquisition procedures. |
| 2. Clean and transform | [`markdowns/02_clean.Rmd`](markdowns/02_clean.Rmd) | Standardizes geographic and occupational identifiers, identifies the 50 largest metropolitan areas, filters relevant occupational classifications, restructures regional price data, handles unavailable estimates, and prepares the five primary datasets for integration. |
| 3. Merge | [`markdowns/03_merge.Rmd`](markdowns/03_merge.Rmd) | Integrates the five cleaned datasets through geographic and occupational identifiers, investigates duplicate and unmatched records, creates four additional analytical variables, and exports the final analytical dataset. |
| 4. Validate and summarize | [`markdowns/04_validate.Rmd`](markdowns/04_validate.Rmd) | Implements twelve validation rules, reconciles documented missing estimates, investigates geographic exceptions, generates descriptive statistics, develops seven exploratory visualizations, and identifies key analytical findings and limitations. |

### Data Integration

The BLS OEWS dataset serves as the primary analytical foundation because it contains information at both the metropolitan and occupational levels.

The Census ACS, BEA RPP, and BLS LAUS datasets were integrated using standardized Core Based Statistical Area (CBSA) identifiers.

The O*NET dataset was subsequently integrated using standardized Standard Occupational Classification (SOC) identifiers.

Four left joins were utilized to preserve the original metropolitan and occupational observations while incorporating additional analytical information.

| Integration Stage | Observations | Variables |
|---|---:|---:|
| Cleaned BLS OEWS | 250 | 15 |
| Join Census ACS | 250 | 31 |
| Join BEA RPP | 250 | 36 |
| Join BLS LAUS | 250 | 39 |
| Join O*NET | 250 | 43 |
| Create additional analytical variables | 250 | 47 |

Throughout the integration process, the number of observations remained consistent at 250.

### Additional Analytical Variables

To provide a more comprehensive perspective on metropolitan financial opportunities, I created four additional analytical variables using the integrated data.

| Variable | Calculation | Purpose |
|---|---|---|
| Purchasing-power-adjusted median annual wage | Median annual wage / (Overall RPP / 100) | Compares occupational purchasing power relative to national price levels |
| Purchasing-power-adjusted 25th-percentile annual wage | 25th-percentile annual wage / (Overall RPP / 100) | Provides additional compensation context for individuals exploring career opportunities |
| Annual gross rent | Monthly median gross rent × 12 | Establishes a consistent annual housing cost measurement |
| Rent-to-median-wage percentage | Annual gross rent / Median annual wage × 100 | Compares metropolitan housing costs with occupational compensation |

These calculations were completed in R before developing the Tableau visualizations.

### Repository Organization

Raw files are preserved in [`data/raw/`](data/raw/), while cleaned, integrated, and validation-related files are available in [`data/processed/`](data/processed/).

| Processed File | Description | Dimensions |
|---|---|---:|
| `acs_clean.csv` | Cleaned Census ACS metropolitan estimates | 50 × 17 |
| `metro_reference.csv` | Reference table for the selected metropolitan areas | 50 × 4 |
| `oews_clean.csv` | Cleaned BLS occupational employment and wage estimates | 250 × 15 |
| `oews_reporting_flags.csv` | Original BLS reporting symbols associated with unavailable or threshold-limited estimates | 15 × 6 |
| `oews_missing_combinations.csv` | Expected metropolitan-occupation combinations missing from the cleaned OEWS dataset | 0 × 2 |
| `bea_clean.csv` | Cleaned BEA regional price indices | 50 × 6 |
| `laus_clean.csv` | Cleaned metropolitan unemployment rates and geographic exception indicator | 50 × 4 |
| `onet_clean.csv` | Primary O*NET occupational reference table | 5 × 5 |
| `onet_occupation_detail.csv` | Supplementary O*NET occupational information, including Business Intelligence Analysts | 6 × 5 |
| `final_dataset.csv` | Final integrated analytical dataset | 250 × 47 |
| `validation_summary.csv` | Summary of the twelve implemented validation rules | 12 × 3 |
| `validation_violations.csv` | Detailed records violating the implemented validation rules | 0 × 51 |
| `missing_estimates.csv` | Documentation of individual missing data cells | 18 × 5 |

## How to Reproduce

### 1. Clone the Repository

Clone this repository using GitHub Desktop or Git:

```bash
git clone https://github.com/lijames4533/isa401bfinalproject-lik44.git
```

Open `project.Rproj` in RStudio to establish the appropriate project working directory.

The project utilizes relative file paths so that the analytical workflow does not depend on the original directory location on my computer.

### 2. Install R and the Required Packages

R version: R version 4.6.1 (2026-06-24 ucrt)

The following packages are required for the data acquisition, cleaning, integration, validation, visualization, and R Markdown procedures:

- `tidyverse`
- `readxl`
- `httr2`
- `jsonlite`
- `rvest`
- `scales`
- `knitr`
- `rmarkdown`

The required packages can be installed using the following command:

```r
install.packages(c(
  "tidyverse",
  "readxl",
  "httr2",
  "jsonlite",
  "rvest",
  "scales",
  "knitr",
  "rmarkdown"
))
```

### 3. Configure the Census API Key

Obtain a Census API key through the official [U.S. Census Bureau API Key Request](https://api.census.gov/data/key_signup.html) webpage.

Create a `.Renviron` file in the root directory of the project containing the following environment variable:

```text
CENSUS_API_KEY=YOUR_API_KEY
```

Replace `YOUR_API_KEY` with your individual Census API key.

The `.Renviron` file is excluded from version control through `.gitignore`. API credentials should never be committed to GitHub.

Restart the R session after creating or updating the environment file.

### 4. Verify the Raw Data Files

The acquired raw data files are preserved within the repository.

During the original acquisition process, direct programmatic requests to certain BLS resources returned HTTP 403 Forbidden responses.

To address this issue, I manually downloaded the official OEWS ZIP archive and saved a local copy of the official LAUS HTML webpage. Subsequent data extraction and processing were conducted in R.

The relevant BLS files include:

- `data/raw/oesm24ma.zip`
- `data/raw/laus_metro_annual.html`

If these files need to be reacquired, they can be obtained from the official source links provided in the Data Sources section.

The acquisition document contains additional information regarding the original acquisition procedures, file structures, and source-specific considerations.

### 5. Execute the Analytical Pipeline

Knit the following R Markdown documents in sequential order:

1. [`01_acquire.Rmd`](markdowns/01_acquire.Rmd)
2. [`02_clean.Rmd`](markdowns/02_clean.Rmd)
3. [`03_merge.Rmd`](markdowns/03_merge.Rmd)
4. [`04_validate.Rmd`](markdowns/04_validate.Rmd)

Each document generates the files or analytical outputs required by the subsequent stages.

The original acquisition procedures may retrieve updated source content if files are downloaded again. Therefore, the preserved raw data files should be retained when reproducing the original analytical results.

If the objective is to reproduce the cleaning, integration, validation, and exploratory analysis using the already acquired raw data, begin with `02_clean.Rmd`.

### 6. Access the Tableau Visualizations

The Tableau workbook utilizes the final integrated dataset:

```text
data/processed/final_dataset.csv
```

The Tableau visualizations do not require the five individual data sources to be imported or joined again.

The published Tableau storyboard can be accessed through the Tableau Public link in the Submission section.

## The Final Dataset

- **File:** [`data/processed/final_dataset.csv`](data/processed/final_dataset.csv)
- **Level of observation:** One metropolitan area and one occupational classification.
- **Observations:** 250
- **Variables:** 47
- **Unique metropolitan areas:** 50
- **Unique occupational classifications:** 5
- **Integrated data sources:** 5
- **Additional calculated analytical variables:** 4
- **Duplicate metropolitan-occupation combinations:** 0
- **Documented missing data cells:** 18
- **Overall data completeness:** Approximately 99.85%

The final dataset combines metropolitan demographic and economic characteristics, occupational employment and compensation estimates, regional price levels, housing affordability measurements, and national occupational preparation information.

The primary key is the combination of `cbsa` and `soc_code`.

### Data Dictionary

| Column | Type | Description | Source |
|---|---|---|---|
| `cbsa` | Character | Five-digit Core Based Statistical Area identifier used to integrate geographic information | BLS OEWS / Census ACS |
| `oews_metro_name` | Character | Original metropolitan area name from the occupational employment and wage dataset | BLS OEWS |
| `soc_code` | Character | Standard Occupational Classification identifier | BLS OEWS |
| `occupation` | Character | Occupational classification title | BLS OEWS |
| `employment` | Numeric | Estimated number of workers employed within the selected occupation and metropolitan area | BLS OEWS |
| `employment_rse_pct` | Numeric | Relative standard error of the occupational employment estimate, expressed as a percentage | BLS OEWS |
| `jobs_per_1000` | Numeric | Occupational employment per 1,000 jobs within the metropolitan area | BLS OEWS |
| `location_quotient` | Numeric | Relative occupational employment concentration compared with the national employment structure | BLS OEWS |
| `annual_mean_wage` | Numeric | Estimated mean annual occupational wage in nominal U.S. dollars | BLS OEWS |
| `mean_wage_rse_pct` | Numeric | Relative standard error of the mean wage estimate, expressed as a percentage | BLS OEWS |
| `annual_wage_p10` | Numeric | Estimated 10th-percentile annual occupational wage | BLS OEWS |
| `annual_wage_p25` | Numeric | Estimated 25th-percentile annual occupational wage | BLS OEWS |
| `annual_median_wage` | Numeric | Estimated median annual occupational wage, corresponding to the 50th percentile | BLS OEWS |
| `annual_wage_p75` | Numeric | Estimated 75th-percentile annual occupational wage | BLS OEWS |
| `annual_wage_p90` | Numeric | Estimated 90th-percentile annual occupational wage | BLS OEWS |
| `metro_name` | Character | Standardized metropolitan area name used throughout the analysis | Census ACS |
| `population` | Numeric | Estimated total metropolitan population | Census ACS |
| `median_household_income` | Numeric | Estimated median annual household income in the metropolitan area | Census ACS |
| `household_income_moe` | Numeric | Published margin of error associated with median household income | Census ACS |
| `median_gross_rent` | Numeric | Estimated metropolitan median monthly gross rent | Census ACS |
| `gross_rent_moe` | Numeric | Published margin of error associated with median monthly gross rent | Census ACS |
| `median_home_value` | Numeric | Estimated median value of owner-occupied housing units | Census ACS |
| `home_value_moe` | Numeric | Published margin of error associated with median home value | Census ACS |
| `median_rent_burden_pct` | Numeric | Median gross rent as a percentage of household income | Census ACS |
| `rent_burden_moe` | Numeric | Published margin of error associated with the median rent-burden estimate, expressed in percentage points | Census ACS |
| `total_workers` | Numeric | Estimated number of workers aged 16 and older in the commuting data universe | Census ACS |
| `public_transit_workers` | Numeric | Estimated number of workers commuting by public transportation, excluding taxicabs | Census ACS |
| `work_from_home_workers` | Numeric | Estimated number of workers working from home | Census ACS |
| `population_rank` | Numeric | Metropolitan population ranking among the eligible geographic areas, with 1 representing the largest | Census ACS / Calculated in R |
| `public_transit_pct` | Numeric | Percentage of workers commuting by public transportation | Census ACS / Calculated in R |
| `work_from_home_pct` | Numeric | Percentage of workers working from home | Census ACS / Calculated in R |
| `rpp_all_items` | Numeric | Overall Regional Price Parity index relative to the national price benchmark of 100 | BEA RPP |
| `rpp_goods` | Numeric | Regional Price Parity index for goods | BEA RPP |
| `rpp_housing` | Numeric | Regional Price Parity index for housing services | BEA RPP |
| `rpp_utilities` | Numeric | Regional Price Parity index for utility services | BEA RPP |
| `rpp_other_services` | Numeric | Regional Price Parity index for other services | BEA RPP |
| `laus_metro_name` | Character | Original metropolitan area name from the LAUS unemployment table | BLS LAUS |
| `unemployment_rate` | Numeric | Metropolitan annual unemployment rate for 2024, expressed as a percentage | BLS LAUS |
| `laus_boundary_exception` | Logical | Indicates whether an identified LAUS geographic boundary exception applies to the metropolitan observation | BLS LAUS / Calculated in R |
| `onet_code` | Character | O*NET-SOC occupational identifier corresponding to the selected primary occupation | O*NET |
| `onet_occupation` | Character | Occupational title from the O*NET directory | O*NET |
| `job_zone` | Numeric | O*NET Job Zone classification describing typical occupational preparation requirements | O*NET |
| `bright_outlook` | Logical | Indicates whether the occupation had a Bright Outlook designation in the acquired directory | O*NET |
| `price_adjusted_median_wage` | Numeric | Median annual occupational wage adjusted using the overall Regional Price Parity index | BLS OEWS / BEA RPP / Calculated in R |
| `price_adjusted_wage_p25` | Numeric | 25th-percentile annual occupational wage adjusted using the overall Regional Price Parity index | BLS OEWS / BEA RPP / Calculated in R |
| `annual_gross_rent` | Numeric | Annualized equivalent of metropolitan median monthly gross rent | Census ACS / Calculated in R |
| `rent_to_median_wage_pct` | Numeric | Annualized metropolitan median gross rent as a percentage of the occupational median annual wage | Census ACS / BLS OEWS / Calculated in R |

Percentage variables are stored as numerical percentages rather than decimal proportions. For example, a value of 13.5 represents 13.5 percent.

### Considerations Regarding the Level of Observation

Metropolitan-level characteristics, including population, regional price indices, housing costs, and unemployment rates, are repeated across the five occupational observations associated with each metropolitan area.

Similarly, national occupational characteristics from O*NET are repeated across the metropolitan observations associated with each occupation.

These repeated values are intentional.

Appropriate aggregation methods must be utilized when developing visualizations to avoid unnecessarily counting metropolitan-level estimates multiple times.

For example, metropolitan population and median gross rent should not be summed across occupational observations.

## Data Issues and How We Handled Them

Throughout the acquisition, cleaning, and integration processes, I encountered several data quality and compatibility issues.

Rather than removing observations or introducing assumptions unnecessarily, I wanted to preserve the original source information whenever possible while documenting the limitations associated with individual estimates.

| Data Issue | How It Was Handled |
|---|---|
| Programmatic access restrictions | Certain BLS resources returned HTTP 403 responses. I manually downloaded the official OEWS archive and saved the LAUS webpage locally before completing the extraction and processing procedures in R. |
| Inconsistent geographic scope | The Census dataset contained both metropolitan and micropolitan statistical areas. I restricted the analysis to eligible metropolitan areas within the United States and selected the 50 largest by population. |
| Inconsistent geographic identifiers | Geographic identifiers were standardized as character variables to preserve their original formatting and support consistent integration. |
| Inconsistent occupational identifiers | BLS SOC and O*NET-SOC identifiers were standardized to establish appropriate occupational matches. |
| Special Census reporting values | Negative placeholder values identified in the original Census data were converted to missing values rather than treated as valid demographic or economic estimates. |
| Unavailable BLS estimates | Original nonnumeric reporting symbols were converted to missing numerical values, while the original symbols were preserved in `oews_reporting_flags.csv`. |
| Threshold-limited wage estimates | BLS wage estimates containing the `#` reporting symbol were retained as missing numerical values rather than interpreted as exact wage estimates. |
| BEA data formatting | Metadata rows were removed, the 2024 reference year was selected, and the five regional price categories were transformed from long format to wide format. |
| LAUS geographic name inconsistencies | Metropolitan names were standardized by removing unnecessary whitespace, standardizing capitalization, and investigating unmatched geographic names. |
| St. Louis geographic boundary exception | The original LAUS observation contained a geographic boundary footnote. I standardized the matching identifier while preserving the original name and creating a dedicated geographic exception indicator. |
| Multiple O*NET classifications under one SOC code | Data Scientists and Business Intelligence Analysts share the broader SOC code 15-2051. I retained the primary occupational classification for integration and preserved the additional specialization in a supplementary occupational reference table. |
| Potential duplicate records | I investigated duplicate geographic identifiers, occupational identifiers, and metropolitan-occupation combinations before and after integration. No duplicate combinations were identified. |
| Potentially unmatched records | Anti joins were utilized to investigate unmatched geographic and occupational identifiers. All 250 expected metropolitan-occupation combinations were successfully retained. |
| Missing calculated values | Calculated analytical variables retained missing values when the original wage estimates necessary for the calculations were unavailable. |

### Missing-Value Investigation

The final analytical dataset contains 18 missing cells, all of which were reconciled with documented source limitations.

| Origin | Missing Cells |
|---|---:|
| Original BLS reporting symbol `*` | 7 |
| Original BLS reporting symbol `**` | 4 |
| Original BLS reporting symbol `#` | 4 |
| Missing values inherited during analytical calculations | 3 |
| **Total** | **18** |

These missing estimates were concentrated within six metropolitan-occupation combinations across three metropolitan areas.

| Metropolitan Area | Occupation | Missing Cells |
|---|---|---:|
| Atlanta | Management Analysts | 10 |
| Salt Lake City | Data Scientists | 4 |
| Salt Lake City | Management Analysts | 1 |
| San Jose | Management Analysts | 1 |
| San Jose | Computer Systems Analysts | 1 |
| San Jose | Data Scientists | 1 |
| **Total** | | **18** |

I deliberately retained these missing values rather than replacing them with zero, averages, or other potentially misleading numerical estimates.

Additional information is available in the following supporting files:

- [`oews_reporting_flags.csv`](data/processed/oews_reporting_flags.csv)
- [`missing_estimates.csv`](data/processed/missing_estimates.csv)

### Geographic Boundary Exception

The BLS LAUS unemployment table identified St. Louis as a metropolitan area whose geographic boundaries did not reflect the official Office of Management and Budget definition.

The associated 2024 unemployment rate of 3.7 percent was retained for contextual purposes, while the `laus_boundary_exception` variable was established to identify the geographic limitation.

Although this indicator appears within five occupational observations, it represents one unique metropolitan geographic exception.

## Validation Table

Following the completion of the data integration process, I implemented twelve validation rules to investigate the structural integrity, geographic and occupational coverage, quantitative consistency, mathematical accuracy, and documentation of missing estimates within the final analytical dataset.

The complete validation procedures are available in [`markdowns/04_validate.Rmd`](markdowns/04_validate.Rmd).

| Rule | Rows that break it | What we did |
|---|---:|---|
| V01: Valid identifiers | 0 | Verified that geographic and occupational identifiers were present and followed their expected formats. |
| V02: Unique metropolitan-occupation pairs | 0 | Investigated duplicate combinations of CBSA and SOC identifiers. |
| V03: Complete and correct coverage | 0 | Compared the final dataset with all 250 expected metropolitan-occupation combinations using anti joins. |
| V04: Nonnegative employment estimates | 0 | Investigated negative available employment, employment relative standard error, jobs per 1,000 jobs, and location quotient estimates. |
| V05: Positive available wages | 0 | Verified that all available occupational wage estimates were positive. |
| V06: Positive regional price indices | 0 | Verified that all regional price indices were present and positive. |
| V07: Valid percentage estimates | 0 | Verified that the selected metropolitan unemployment, commuting, and household rent-burden percentages were between 0 and 100. |
| V08: Correct wage percentile ordering | 0 | Verified that available occupational wage percentiles followed the expected nondecreasing order. |
| V09: Valid O*NET classifications | 0 | Verified that primary O*NET identifiers corresponded to the selected SOC classifications and that Job Zones and outlook attributes satisfied the implemented requirements. |
| V10: Correct adjusted wage calculations | 0 | Recalculated purchasing-power-adjusted median and 25th-percentile wages and compared them with the existing calculated variables. |
| V11: Correct housing calculations | 0 | Recalculated annual gross rent and rent-to-median-wage percentages and compared them with the existing calculated variables. |
| V12: Documented missing estimates | 0 | Reconciled all observed missing estimate cells with the original BLS reporting flags and inherited missing analytical values. |

All twelve implemented validation rules passed without identifying any unexpected violations.

### Validation Summary

| Measurement | Result |
|---|---:|
| Validation rules evaluated | 12 |
| Validation rules passed | 12 |
| Unexpected validation violations | 0 |
| Duplicate metropolitan-occupation combinations | 0 |
| Missing metropolitan-occupation combinations | 0 |
| Unexpected missing data cells | 0 |
| Documented missing data cells | 18 |
| Available data cells | 11,732 |
| Total data cells | 11,750 |
| Overall data completeness | 99.85% |
| Known geographic boundary exceptions | 1 |

The detailed validation violation table contains zero observations and 51 defined columns.

This structure was intentionally preserved to document individual violations if any were identified.

The supporting validation outputs are available below:

- [`validation_summary.csv`](data/processed/validation_summary.csv)
- [`validation_violations.csv`](data/processed/validation_violations.csv)
- [`missing_estimates.csv`](data/processed/missing_estimates.csv)

Although all twelve implemented validation rules passed, these results do not eliminate the original statistical, geographic, and methodological limitations associated with the underlying data sources.

## Key Findings

Following the completion of the validation procedures, I developed descriptive summaries and seven exploratory visualizations to investigate the primary dimensions of the research question.

### 1. Employment Market Size and Compensation Offer Different Advantages

Management Analysts represented the largest reported employment market among the five selected occupations, with approximately 620,660 estimated positions across the selected metropolitan areas.

However, Data Scientists had the highest median of metropolitan purchasing-power-adjusted median annual wages, at approximately $106,577.

Interestingly, Computer Systems Analysts had the highest median of metropolitan adjusted 25th-percentile wages, at approximately $83,307.

These findings demonstrate that the largest occupational employment markets do not necessarily provide the highest occupational compensation.

### 2. The Largest Employment Market Is Not Necessarily the Most Specialized

New York represented the largest reported employment market for Data Scientists, with approximately 19,810 estimated positions and a location quotient of 1.40.

San Jose, in contrast, had approximately 6,570 reported Data Scientist positions but a substantially higher location quotient of 3.82.

This comparison demonstrates the importance of distinguishing between the absolute size of an occupational employment market and its relative specialization.

### 3. Regional Price Differences Can Substantially Change Compensation Rankings

One of the most meaningful findings of this project was the extent to which metropolitan compensation rankings changed after accounting for regional price differences.

For Data Scientists, Memphis improved from 34th to 20th place after adjusting occupational compensation for regional price levels.

Miami, in contrast, declined from 16th to 34th place.

| Metropolitan Area | Nominal Wage Rank | Adjusted Wage Rank | Ranking Improvement |
|---|---:|---:|---:|
| Memphis | 34 | 20 | +14 |
| Birmingham | 40 | 27 | +13 |
| Kansas City | 41 | 32 | +9 |
| Columbus | 36 | 28 | +8 |
| Cincinnati | 38 | 33 | +5 |
| Cleveland | 43 | 38 | +5 |
| Los Angeles | 10 | 21 | -11 |
| Denver | 28 | 42 | -14 |
| Riverside | 27 | 43 | -16 |
| Miami | 16 | 34 | -18 |

These findings reinforce the importance of evaluating the purchasing power associated with occupational compensation rather than exclusively comparing nominal wages.

### 4. Expensive Metropolitan Areas Can Remain Financially Attractive

Although several relatively affordable metropolitan areas improved their compensation rankings, the analysis did not demonstrate that lower-cost metropolitan areas were universally more financially attractive.

San Jose, San Francisco, and Seattle retained the three highest median wage rankings for Data Scientists after accounting for regional price differences.

| Metropolitan Area | Nominal Median Annual Wage | Adjusted Median Annual Wage |
|---|---:|---:|
| San Jose | $173,160 | $156,815 |
| San Francisco | $166,300 | $143,842 |
| Seattle | $157,290 | $141,533 |
| Charlotte | $131,110 | $134,682 |
| Nashville | $127,770 | $132,627 |

These findings demonstrate that relatively high occupational compensation can continue to provide attractive purchasing power, even within metropolitan areas with higher regional price levels.

### 5. Housing Affordability Depends on Both Geography and Occupation

The metropolitan median monthly gross rent estimates ranged from approximately $1,083 to $2,827 across the 50 selected metropolitan areas.

However, housing affordability also varied depending on the compensation associated with the selected occupational classification.

Data Scientists had the lowest median metropolitan rent-to-wage percentage among the five selected occupations, at approximately 16.9 percent.

Market Research Analysts and Marketing Specialists had the highest corresponding median, at approximately 25.0 percent.

Therefore, housing affordability should be evaluated alongside the compensation associated with the specific career pathway being considered.

### 6. Cincinnati, Cleveland, and Columbus Offer Distinct Career and Financial Trade-offs

The comparison of the three Ohio metropolitan areas provided particularly relevant insights for Miami University students.

| Metropolitan Area | Median Monthly Gross Rent | Adjusted Median Wage for Data Scientists | Metropolitan Unemployment Rate |
|---|---:|---:|---:|
| Cincinnati | $1,203 | $104,173 | 4.2% |
| Cleveland | $1,087 | $102,712 | 3.8% |
| Columbus | $1,359 | $105,249 | 4.1% |

Cincinnati had the highest adjusted median annual wages among the three metropolitan areas for Computer Systems Analysts and Management Analysts.

Columbus had the highest corresponding adjusted median annual wages for Data Scientists, Market Research Analysts and Marketing Specialists, and Operations Research Analysts.

Meanwhile, Cleveland offered the lowest median monthly gross rent.

All three metropolitan areas also improved their compensation rankings for Data Scientists after accounting for regional price differences.

These findings demonstrate that even metropolitan areas within the same state can offer substantially different combinations of career and financial advantages.

### Overall Implications

The most meaningful conclusion from this project is that there is no single metropolitan area that consistently provides the most attractive combination of employment opportunities, compensation, purchasing power, and affordability for every individual.

The most appropriate career destination will depend on the occupational pathway being considered, individual financial circumstances, professional priorities, and personal preferences.

Through this project, I hope to encourage fellow Business Analytics students to look beyond nominal compensation when evaluating potential career destinations and to consider a broader range of financial and professional opportunities when making decisions about their futures.

## Limitations

While the integrated dataset provides a comprehensive perspective on several important dimensions of metropolitan career opportunities, the following limitations should be considered when interpreting the findings.

### Geographic and Occupational Scope

The analysis is restricted to the 50 largest metropolitan areas based on 2024 ACS population estimates and five selected occupational classifications associated with business analytics.

Therefore, the findings should not automatically be generalized to smaller metropolitan areas, rural communities, or occupational classifications outside the selected scope.

### Differences in Reference Years

The metropolitan employment, wage, housing, regional price, and unemployment datasets primarily represent 2024 estimates.

However, the O*NET occupational directory was acquired on December 6, 2026.

The O*NET information provides national occupational context rather than strictly contemporaneous 2024 metropolitan observations.

### Unavailable and Threshold-Limited Estimates

The final analytical dataset contains 15 original BLS estimate cells that were unavailable or threshold-limited and three additional missing cells inherited during analytical calculations.

These estimates were deliberately retained as missing values rather than replaced with potentially misleading numerical assumptions.

Consequently, certain employment and wage summaries are based on fewer than 50 available metropolitan estimates.

### Geographic Boundary Compatibility

The BLS LAUS data identified a geographic boundary exception associated with St. Louis.

Although the unemployment estimate was retained for contextual purposes, it may not be fully geographically comparable with the metropolitan estimates from the other data sources.

### Employment Estimates and Job Availability

Occupational employment estimates represent existing employment rather than currently available job openings.

Similarly, location quotients measure relative occupational concentration rather than the probability of securing employment.

The analysis does not directly measure future labor market demand, individual hiring opportunities, or current vacancies.

### Occupational Classifications

The five selected occupational classifications provide relevant perspectives on career opportunities associated with business analytics.

However, the broader SOC classifications do not necessarily capture every specialized job title or career pathway within the business analytics profession.

For example, Business Intelligence Analysts fall under the broader Data Scientists SOC classification within the occupational framework utilized for integration.

### Occupational Wage Estimates

The occupational wage estimates are not specifically restricted to recent college graduates or individuals entering their careers.

Although 25th-percentile wage estimates provide useful compensation context, they should not be interpreted as guaranteed or representative starting salaries.

Additionally, the analysis does not directly account for differences in professional experience, education, industry, employer, or individual qualifications.

### Purchasing Power and Individual Expenses

Purchasing-power-adjusted compensation was calculated using overall Regional Price Parity indices.

These indices represent general regional price differences rather than the specific consumption patterns of individual households.

The adjusted wage estimates should not be interpreted as actual take-home pay, disposable income, or individualized compensation projections.

Similarly, the calculated rent-to-wage percentage compares annualized metropolitan median gross rent with individual occupational compensation.

It does not account for taxes, household composition, shared housing arrangements, student loans, transportation expenses, or other personal expenditures.

### Metropolitan Descriptive Statistics

The descriptive statistics assign equal importance to each metropolitan area rather than weighting observations by population or workforce size.

The reported occupational wage summaries represent medians of metropolitan wage estimates rather than national occupational wage estimates.

Employment totals represent the available occupational employment estimates across the selected metropolitan areas.

### Metropolitan Living Conditions

Public transportation and work-from-home percentages describe reported commuting behavior across the metropolitan workforce.

They do not directly measure transportation accessibility, occupation-specific remote work opportunities, commute quality, or individual transportation expenses.

Similarly, the metropolitan indicators included in the analysis provide selected perspectives on living conditions rather than a comprehensive measure of quality of life.

### Statistical Uncertainty

The original ACS and BLS estimates contain statistical uncertainty associated with survey-based estimation procedures.

Relevant margins of error and relative standard errors were preserved within the final dataset.

However, formal statistical significance testing was not conducted.

Therefore, relatively small differences between metropolitan estimates should not automatically be interpreted as statistically meaningful differences.

### Interpretation of Analytical Relationships

The project primarily utilizes descriptive statistics and exploratory visualizations.

The identified relationships should not be interpreted as evidence of causal relationships.

I also deliberately avoided developing an overall metropolitan ranking based on arbitrarily weighted employment, compensation, housing, and living condition measurements.

The relative importance of these factors may vary considerably depending on individual professional goals, financial circumstances, and personal priorities.

The final analysis is intended to serve as a resource for informed career exploration rather than a definitive recommendation regarding where every Business Analytics student should begin their career.
