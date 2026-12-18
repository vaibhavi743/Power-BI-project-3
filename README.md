
# HDFC Bank – Power BI Banking Analytics Dashboard

An interactive three-page Power BI dashboard for analyzing deposits, loan portfolio performance, and branch-level performance.

## Project Overview

| Item | Details |
|---|---|
| Project | HDFC Bank Banking Analytics Dashboard |
| Tool | Microsoft Power BI |
| Report file | `Project 3.pbix` |
| Pages | Deposits vs Target, Loan Portfolio, Branch Performance |
| Focus | Deposits, targets, loans, EMI collections, transactions, and branch performance |

## Explanation Video:

https://drive.google.com/file/d/10DxFxvKEHVs_w8nrQdbmnRG3cc0eEMXi/view?usp=drive_link

## Dashboard Pages

### 1. Deposits vs Target

**KPIs**
- Total Deposits
- Deposit Target
- Achievement %
- YoY Deposit Growth

**Visuals**
- Actual Deposits vs Target
- Deposit Trend
- Deposit by Product Name
- Geographic Deposits Distribution
- Deposit Performance Branch Hierarchy

**Filters:** Financial Year, Quarter, Month, Region, Zone, Branch Name, Product Type.

![Deposits Dashboard](./Outputs/page_1.png)


### 2. Loan Portfolio Breakdown

**KPIs**
- Total Loan Book
- Active Loans
- EMI Collection
- NPA %

**Visuals**
- Loan Portfolio by Product
- Outstanding Loan Amount by Product
- EMI Collection Trend
- Loan Exposure by Geography
- Loan Status Distribution
- Loan Portfolio Matrix

**Filters:** Financial Year, Quarter, Region, Zone, Branch Name, Loan Product.

![Loan Portfolio Dashboard](./Outputs/page_2.png)

### 3. Branch Performance

**KPIs**
- Total Branches
- Total Transactions
- Average Transaction Amount
- Best Performing Branch

**Visuals**
- Branch Network Performance
- Revenue by Branch Hierarchy
- Transaction Trend
- Transaction Type Distribution
- Branch Type Performance
- Branch Performance Summary
- Key Insights

**Filters:** Financial Year, Quarter, Region, Zone, City, Branch Type.

![Branch Performance Dashboard](./Outputs/page_3.png)

## Data Model

The report uses these source tables:

- `Total branchdelositetargets`
- `dimaccount`
- `dimbranch`
- `dimdate`
- `dimproduct`
- `factloanrepayments`
- `facttransactions`

The model connects target, transaction, repayment, and dimension data for analysis by date, branch, account, and product. Review the Model view in Power BI Desktop for the exact relationships and cardinalities.

## Example DAX Measures

The following are example measures using the fields available in the project.
 Adjust names if your model uses different column names.

```dax
Total Transactions =
DISTINCTCOUNT(facttransactions[Transaction ID])
```

```dax
Total Transaction Amount =
SUM(facttransactions[Amount])
```

```dax
Total EMI Collection =
SUM(factloanrepayments[EMI Amount])
```

```dax
Total Outstanding Balance =
SUM(factloanrepayments[Outstanding Balance])
```

## Key Insights

- The Deposits page compares actual deposits with targets and tracks year-over-year growth.
- The Loan Portfolio page compares outstanding loan exposure by product and displays the EMI collection trend.
- The Branch Performance page highlights the best-performing branch and compares transaction performance across branches.
- Page slicers support interactive analysis by financial year, quarter, region, zone, branch, city, and product or branch type.

## How to Use

1. Download or clone this repository.
2. Open `Project 3.pbix` in Microsoft Power BI Desktop.
3. If prompted, update the data-source paths to the location of your dataset.
4. Refresh the report.
5. Use the slicers and page navigation to explore the dashboard.

## Repository Structure

For the screenshots to appear on GitHub, keep the files in this structure:

```text
Project-3/
├── Project 3.pbix
├── README.md
└── outputs/
    ├── page_1.png
    ├── page_2.webp
    └── page_3.webp
```

## Data Validation Note

Before using the report for business decisions, validate KPI formulas against the source data. Confirm that actual deposits and deposit targets use the same unit and reporting period. Also verify the NPA % formula and its business definition; an unusually high percentage can indicate a calculation, filter-context, or unit issue.

## Author

**Vaibhavi Khokhani**

---

*Power BI portfolio project demonstrating data modeling, DAX measures, KPI design, interactive dashboards, and business data visualization.*
=======
# Power-BI-project-3
>>>>>>> 49dfa84d53ce04078278a52748a1ba9ab93d66a9
