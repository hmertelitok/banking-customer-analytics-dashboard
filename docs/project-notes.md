# Project Notes

## Project Objective

The objective of this project is to analyze banking customer data using Power BI and create a decision-support dashboard focused on customer segmentation, campaign performance and credit default risk.

## Dashboard Scope

The report includes the following analysis areas:

* Customer distribution by age group
* Average balance by state
* Customer distribution by risk segment
* Previous campaign result distribution
* Credit default distribution by marital status
* Scenario-based planning for prevented defaulted customers

## Key Metrics

| Metric                |  Value |
| --------------------- | -----: |
| Total Customers       |  3,994 |
| Total Balance         |  $237M |
| Campaign Success Rate |  2.85% |
| Credit Default Rate   | 11.44% |

## Risk Segmentation Logic

Customers are segmented based on credit default and loan usage:

* High Risk: Customers with credit default
* Medium Risk: Customers with housing loan or other loans
* Low Risk: Customers without credit default or active loan risk indicators

## Scenario Planning Logic

The scenario analysis estimates how many defaulted customers could be prevented under different hypothetical default reduction scenarios.

| Scenario               | Reduction Rate |
| ---------------------- | -------------: |
| Current Situation      |             0% |
| Mild Improvement       |             5% |
| Moderate Improvement   |            10% |
| Aggressive Improvement |            15% |

This scenario analysis is hypothetical and does not represent a predictive machine learning model.

## Tools Used

* Power BI Desktop
* DAX
* CSV dataset
* Data visualization
* Business intelligence reporting

## Portfolio Purpose

This project was prepared as a Power BI portfolio project to demonstrate data modeling, DAX measures, KPI design, risk segmentation and dashboard storytelling.
