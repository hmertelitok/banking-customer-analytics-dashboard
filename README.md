# Banking Customer Analytics & Risk Dashboard

![Dashboard Preview](assets/dashboard-preview.png)

## Overview

This project is a Power BI dashboard report developed for banking customer analytics, customer segmentation, campaign performance analysis and credit default risk monitoring.

The report is presented with a Turkish dashboard interface under the title **"Müşteri ve Risk Analizi Raporu"**. It was designed as a portfolio project to demonstrate data preparation, data localization, DAX measure development, KPI design, risk segmentation and business intelligence reporting.

The main objective of this project is not only to visualize data, but also to transform customer data into a decision-support report that can be useful for banking, risk analysis and customer analytics scenarios.

## Dashboard Title

**Müşteri ve Risk Analizi Raporu**

Subtitle: **Bankacılık verileriyle müşteri ve risk analizi**

## Dataset and Localization

The original dataset was based on a publicly available **American Bank customer dataset**.

For this project, the raw dataset was transformed and localized for a Turkish banking reporting scenario. Column names and selected categorical values were translated into Turkish, and the dataset was prepared for use in Power BI.

The raw dataset is stored under:

```text
data/raw/american_bank_raw.csv
```

The processed and localized dataset used in the Power BI report is stored under:

```text
data/processed/banking_customer_dataset.csv
```

### Data Preparation Steps

The following preparation steps were applied:

* The original American Bank dataset was imported as the raw data source.
* Column names were localized into Turkish.
* Selected categorical values were translated and standardized.
* Numeric balance fields were prepared for reporting.
* Customer age groups were created.
* Risk segments were derived using credit default and loan status.
* A scenario table was created for credit default reduction analysis.
* Power BI measures were developed using DAX.

This project does not use real customer data. It was prepared for portfolio and educational purposes using a publicly available dataset.

## Business Questions

This dashboard was designed to answer the following business questions:

* How many customers are included in the dataset?
* What is the total and average customer balance?
* What is the overall credit default rate?
* How are customers distributed by age group?
* Which customer groups carry higher credit risk?
* How are previous campaign results distributed?
* How does credit default vary by marital status?
* How many defaulted customers could potentially be prevented under different risk reduction scenarios?

## Key Metrics

| Metric                |  Value |
| --------------------- | -----: |
| Total Customers       |  3,994 |
| Total Balance         |  $237M |
| Campaign Success Rate |  2.85% |
| Credit Default Rate   | 11.44% |

## Dashboard Features

The report includes the following analysis areas:

* Customer distribution by age group
* Average balance analysis by state
* Customer distribution by risk segment
* Previous campaign result distribution
* Credit default analysis by marital status
* Scenario-based planning for prevented defaulted customers

## Risk Segmentation

Customers were segmented into three risk groups based on credit default and loan status.

| Segment     | Logic                                                    |
| ----------- | -------------------------------------------------------- |
| High Risk   | Customers with credit default                            |
| Medium Risk | Customers with housing loan or other loans               |
| Low Risk    | Customers without default or active loan risk indicators |

This segmentation approach helps provide a simplified risk view for monitoring customer groups within the dashboard.

## Credit Default Distribution by Marital Status

The dashboard also analyzes defaulted customers by marital status.

| Marital Status | Defaulted Customers |
| -------------- | ------------------: |
| Married        |                 245 |
| Single         |                 147 |
| Divorced       |                  65 |

Total defaulted customers: **457**

The credit default rate is calculated as:

```text
457 / 3,994 = 11.44%
```

## Scenario Planning

The scenario analysis estimates how many defaulted customers could be prevented under different hypothetical default reduction scenarios.

| Scenario               | Reduction Rate | Prevented Defaulted Customers |
| ---------------------- | -------------: | ----------------------------: |
| Current Situation      |             0% |                             0 |
| Mild Improvement       |             5% |                            23 |
| Moderate Improvement   |            10% |                            46 |
| Aggressive Improvement |            15% |                            69 |

This scenario analysis is hypothetical and does not represent a predictive machine learning model. It was created to demonstrate scenario-based business planning in Power BI.

## Tools Used

* Power BI Desktop
* DAX
* CSV dataset
* Data cleaning and localization
* Data visualization
* Business intelligence reporting
* Dashboard design

## Project Structure

```text
banking-customer-analytics-dashboard/
│
├── README.md
│
├── assets/
│   └── dashboard-preview.png
│
├── data/
│   ├── raw/
│   │   └── american_bank_raw.csv
│   └── processed/
│       └── banking_customer_dataset.csv
│
├── powerbi/
│   └── banking_customer_analytics_dashboard.pbix
│
└── docs/
    ├── dax-measures.md
    ├── data-dictionary.md
    └── project-notes.md
```

## Documentation

Additional technical documentation is included in the `docs` folder:

* [`dax-measures.md`](docs/dax-measures.md): Key DAX measures and calculated columns
* [`data-dictionary.md`](docs/data-dictionary.md): Dataset field descriptions
* [`project-notes.md`](docs/project-notes.md): Project objective, dashboard scope and scenario logic

## Main Insights

* The total customer base includes **3,994 customers**.
* The total balance is approximately **$237M**.
* The campaign success rate is **2.85%**.
* The credit default rate is **11.44%**.
* Married customers represent the largest group among defaulted customers.
* Medium-risk customers represent the largest risk segment in the dashboard.
* Scenario planning shows that a 15% default reduction scenario could prevent approximately **69 defaulted customers**.
* The dashboard provides a compact decision-support view for customer segmentation and credit risk monitoring.

## Purpose

This project was created to demonstrate practical Power BI skills in customer analytics, risk reporting, DAX calculations, dashboard design, data preparation, data localization and BI storytelling.

It reflects an end-to-end business intelligence workflow from raw data preparation to dashboard development and insight generation.

## Dataset Source

The dataset used in this project is based on the **American Bank Dataset**. The dataset was transformed, localized into Turkish and prepared for Power BI reporting as part of this portfolio project.

