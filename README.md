# E-commerce Customer Behaviour & Retention

**Portfolio project** | **SQL and Power BI customer analytics project** | **Status: Planned**

## Executive Summary

A customer analytics project planned to examine purchasing behaviour, repeat activity, cohort retention, and customer value using order-level e-commerce data.

> **Project status:** This repository currently documents the project scope and intended approach. The analysis/application, source data, results, and screenshots will be added as the work is completed. No findings or business impact are claimed at this stage.

## Business Context

Order totals alone do not explain whether customers return, how purchasing frequency changes, or which customer groups contribute to repeat business. A customer-level view is needed to understand these patterns.

## Analytical / Development Objectives

- Prepare customer and order data at clearly defined grains.
- Measure first purchase, repeat purchase, and customer activity.
- Analyse retention over time using a documented cohort definition.
- Present customer behaviour patterns in an accessible report.

## Key Business Questions

- How many customers make a first-time versus repeat purchase?
- How does repeat purchase behaviour vary over time?
- What proportion of a cohort returns in subsequent periods?
- How are order frequency and customer value distributed?
- Which acquisition or customer segments show different retention patterns, if source fields support them?

## Tools & Technology

`MySQL`  |  `SQL`  |  `Power BI`  |  `Power Query`  |  `DAX`

## Methodology

- Inspect customer, order, and order-line relationships.
- Use SQL to validate keys, join tables, and construct customer-level analysis tables.
- Define cohort month from the first valid purchase date.
- Calculate repeat activity and retention using a consistent period convention.
- Model the prepared outputs in Power BI and build customer behaviour views.

## KPI & Metric Framework

The following measures are proposed for the project. Final definitions will be aligned with the selected dataset, business rules, and available fields.

- Active Customers: distinct customers with at least one qualifying order in the period.
- Repeat Customer Rate: customers with more than one qualifying order divided by customers in the defined population.
- Average Order Value: qualifying sales divided by qualifying orders.
- Cohort Retention: customers from an original cohort active in a later period divided by the original cohort size.
- Purchase Frequency: qualifying orders divided by distinct customers over the stated period.

## Planned Deliverables

- SQL data checks and analysis queries.
- Documented customer and order-level output tables.
- Cohort retention and repeat-purchase analysis.
- Power BI report and metric definitions.

## Quality Assurance & Validation

- Check customer and order key uniqueness at the correct grain.
- Prevent duplicated sales caused by one-to-many joins.
- Validate cohort assignment and period boundaries.
- Reconcile customer and order counts between SQL and Power BI.

## How the Work Can Support Decisions

- Identify customer groups that may merit retention initiatives.
- Compare repeat behaviour before proposing changes to customer journeys.
- Use cohort trends to frame further questions about customer experience.

## Proposed Repository Structure

The structure below is a target organisation, not a claim that these files or folders already exist.

```
ecommerce-customer-behaviour-retention/
|-- data/                 # Source/sample data (only where redistribution is permitted)
|-- analysis/             # Queries, notebooks, or analysis files
|-- outputs/              # Final reports, exports, or screenshots
|-- documentation/        # KPI definitions, data dictionary, and notes
|-- README.md
```

## Development Roadmap

- Confirm source tables and relationship keys.
- Build SQL validation and customer analysis queries.
- Create cohort outputs and Power BI report.
- Document verified findings and limitations.

## Project Notes

- Dataset and source attribution will be documented when selected.
- Any assumptions, exclusions, and data-quality limitations will be stated.
- Results will be added only after they have been produced and validated.
- Sensitive or restricted data will not be committed to this public repository.

## Author

**Mayank**

- GitHub: [@Mayank422197](https://github.com/Mayank422197)
- Portfolio: [mayank422197.github.io](https://mayank422197.github.io/)

---

*This README will be updated as the project moves from planning to implementation and final analysis.*