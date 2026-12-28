<p align="center">
  <img src="assets/readme-banner.svg"
       alt="Financial Reporting Automation"
       width="100%">
</p>

# Financial Reporting Automation

**Excel VBA | Microsoft Power BI | Financial Analysis | Process Automation**

An integrated financial reporting solution designed to streamline expenditure monitoring, improve data quality, automate financial analysis and transform transactional data into actionable management insights.

---

## Project Overview

This project demonstrates the development of an automated financial reporting solution using Microsoft Excel VBA and Power BI.

The solution combines transaction-level data validation, duplicate detection, budget-versus-actual expenditure analysis and interactive business intelligence reporting.

Its primary objective is to reduce manual reporting effort, strengthen financial controls, improve the reliability of expenditure information and support evidence-based financial decision-making.

## Repository Value Proposition

The solution demonstrates how financial processes can be transformed through automation and business intelligence.

It provides a practical example of combining financial management knowledge with technical capabilities to:

- Reduce repetitive manual reporting activities.
- Improve transaction data quality and reliability.
- Identify potential duplicate transactions.
- Strengthen expenditure monitoring and budgetary oversight.
- Identify overspending and unbudgeted expenditure.
- Translate financial data into meaningful management information.

## Technology Stack

| Technology | Application |
|---|---|
| Microsoft Excel | Data management and financial reporting |
| VBA | Process automation and control execution |
| Power Query | Data preparation and transformation |
| Microsoft Power BI | Interactive dashboards and visual analytics |
| DAX | Financial calculations and analytical measures |

## Excel VBA Automation

The Excel solution incorporates a dedicated Control Panel that enables users to execute reporting and data-quality procedures through individual buttons.

### Automated Modules

**1. Expenditure Report Refresh**

Automates workbook calculations and refreshes reporting components.

**2. Transaction Validation**

Identifies incomplete or invalid transaction records, including missing transaction identifiers, dates, cost centres, categories, descriptions and amounts.

**3. Duplicate Transaction Detection**

Identifies potential duplicate transactions using transaction identifiers and combinations of transaction-level attributes.

**4. Budget vs Actual Expenditure Analysis**

Aggregates expenditure by cost centre and expenditure category, compares actual expenditure against approved budget allocations, calculates budget variances and utilisation, and identifies overspending and unbudgeted expenditure.

## Power BI Management Dashboard

The Power BI dashboard transforms financial expenditure data into interactive management information, supporting budget monitoring, expenditure analysis and evidence-based decision-making.

Access the dashboard:

View Interactive Power BI Dashboard

Download Power BI Dashboard

The dashboard is publicly accessible to anyone with the link, subject to Google Drive availability

**Dashboard deliverable:**

[View the Power BI Financial Performance Dashboard](https://drive.google.com/file/d/1eGRqn5I1jIwD2q2AnaAt60WUedn_OyU8/view)

[Download the Power BI Dashboard](https://drive.google.com/uc?export=download&id=1eGRqn5I1jIwD2q2AnaAt60WUedn_OyU8)

*The dashboard is hosted on Google Drive. Access depends on the sharing permissions configured for the file.*

### Dashboard Preview

<!-- Add your dashboard screenshot here after uploading it to the repository. -->

![Power BI Dashboard Preview](PowerBI/Dashboard-Preview/dashboard-overview.png)

## Solution Architecture

The project follows an integrated reporting workflow:

```text
Raw Financial Data
        |
        v
Excel VBA Automation
        |
        +----------------------+
        |                      |
        v                      v
Transaction Validation   Duplicate Detection
        |                      |
        +----------+-----------+
                   |
                   v
        Budget vs Actual Analysis
                   |
                   v
             Power BI
                   |
                   v
       Management Reporting
```

## Business and Analytical Value

This project demonstrates practical application of:

- Financial data analysis.
- Budget monitoring and variance analysis.
- Internal control and data quality procedures.
- Process improvement and automation.
- Business intelligence and data visualisation.
- Management reporting and decision support.

## Project Structure

```text
Financial-Reporting-Automation/
│
├── README.md
│
├── Excel-Automation/
│   ├── Financial_Reporting_Automation.xlsm
│   └── VBA-Modules/
│
├── PowerBI/
│   ├── Financial_Performance_Dashboard.pbix
│   └── Dashboard-Preview/
│
├── Sample-Data/
│
└── Documentation/
```

## Testing and Data Integrity

The automation incorporates separate procedures for transaction validation and potential duplicate detection.

The financial analysis uses fictional sample expenditure data for demonstration and testing purposes.

Potential duplicates are treated as exceptions requiring further investigation, rather than automatically classified as confirmed irregular expenditure.

## About the Project

This project reflects the practical intersection of financial management, internal auditing, business analysis and data analytics.

It demonstrates how technology can be applied to improve financial reporting processes, strengthen accountability and support more informed organisational decision-making.

---

**Project Focus:** Financial Reporting | Process Automation | Data Quality | Budget Analysis | Business Intelligence

**Disclaimer:** All demonstration data is fictional. This project is intended for educational and professional portfolio purposes.
