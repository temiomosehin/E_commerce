# Banking Financial Performance and Customer Analysis

## Project Overview

This project presents an interactive Power BI dashboard designed to analyse banking performance and customer activity. It brings together key metrics on customers, accounts, loan exposure, transactions, credit scores, customer locations, and branch performance.

The dashboard is intended to support data-driven decisions around customer engagement, credit risk monitoring, service usage, and branch operations.

## Tools Used

- Microsoft Power BI
- Data visualisation
- KPI reporting
- Customer and financial performance analysis

## Dashboard KPIs

| KPI | Dashboard Value |
|---|---:|
| Total Customers | 50K |
| Loan Exposure | 4.50bn |
| Total Transactions | 886K |
| Total Accounts | 75K |
| Total Account Balance / Value | 7.51bn* |
| Average Credit Score | 574.49 |

\*The displayed KPI label is truncated in the screenshot. The value is 7.51bn; confirm the full measure name in Power BI before publishing.

## Dashboard Analysis

### 1. Customer and Account Overview

The bank serves approximately **50,000 customers** and has **75,000 accounts**. The number of accounts is higher than the number of customers, suggesting that some customers may hold more than one account.

The dashboard also reports **886,000 transactions**, indicating substantial activity across the banking platform. Loan exposure is displayed as **4.50bn**, while another financial KPI is displayed as **7.51bn**.

**Insight:** These figures provide a high-level view of the scale of the bank's customer base, account portfolio, and transaction activity.

### 2. Account Type Distribution

The donut chart shows an almost even split across the three account types:

| Account Type | Approximate Share | Approximate Count |
|---|---:|---:|
| Checking | 33.45% | 25K |
| Savings | 33.28% | 25K |
| Business | 33.26% | 25K |

**Insight:** The account portfolio is broadly balanced across checking, savings, and business accounts. No single account type appears to dominate the distribution.

**Business implication:** The bank can continue to develop services for all three customer segments rather than relying heavily on one account category.

### 3. Credit Score Distribution

The dashboard groups credit scores into five categories:

- Excellent
- Good
- Fair
- Very Poor
- Poor

The chart shows the longest bars for **Excellent** and **Good**, followed by **Fair**. The **Very Poor** and **Poor** categories have shorter bars.

**Insight:** The visual suggests that the higher credit-score categories have greater representation than the lower categories.

**Business implication:** The bank can use credit-score segmentation to support lending decisions and identify customer groups that may require closer credit-risk monitoring.

**Data interpretation note:** The chart's horizontal axis is labelled in millions, but the screenshot does not make the exact measure or its unit clear. Confirm whether the visual represents customer counts, loan values, or another measure before making quantitative claims about the size of each credit-score group.

### 4. Customer Distribution by City

The map visualises the geographical distribution of customers across cities in the United States.

**Insight:** The map provides a view of where the bank's customers are located and can help identify geographical concentrations in its customer base.

**Business implication:** Customer location data can support decisions about targeted marketing, service coverage, and potential areas for business expansion.

The screenshot does not provide exact customer counts by city, so specific high- or low-performing locations cannot be identified from the image alone.

### 5. Monthly Transactions

The monthly transactions chart shows activity across the displayed months. Transaction volumes appear relatively steady, generally around **70K–75K**, with some variation and a lower value in one of the displayed months.

**Insight:** The chart suggests that transaction activity is relatively consistent over the period shown.

**Business implication:** Monitoring monthly transaction volumes can help the bank identify changes in customer activity, investigate unusual fluctuations, and plan operational capacity.

**Visualisation note:** Ensure the month names are sorted chronologically from January to December. The screenshot's month labels do not appear in calendar order, which makes the trend harder to interpret.

### 6. Branch Performance

The branch performance chart compares branches using a financial measure displayed on an axis in billions.

**Insight:** The chart is intended to compare performance across branches. However, the bars appear very similar in length in the screenshot, so it is difficult to identify meaningful differences between branches.

**Business implication:** A clearer branch comparison could help management identify strong-performing locations and branches that may need operational support.

**Validation note:** Check that the chart uses a branch-level measure and that the correct branch field is used in the visual. Confirm that the measure is not repeating an overall total for every branch. Useful measures to compare could include transaction volume, loan exposure, account balances, or revenue by branch.

## Overall Findings

1. The bank has a customer base of approximately 50K and a total of 75K accounts.
2. The account portfolio is almost evenly distributed across checking, savings, and business accounts.
3. The credit-score visual shows stronger representation in the Excellent and Good categories than in the lower categories, subject to confirming the chart's measure.
4. Monthly transaction activity appears relatively stable across the period displayed.
5. The customer map provides a geographical view of the bank's reach.
6. The branch performance visual requires further validation because the displayed values appear very similar.

## Recommendations

- **Improve credit-risk reporting:** Display customer counts and percentages for each credit-score category, and confirm the measure used in the current chart.
- **Review branch performance calculations:** Validate the branch-level measure and consider comparing transaction volume, loan exposure, account balances, or revenue by branch.
- **Sort monthly data correctly:** Use a month number or calendar date to ensure visuals follow chronological order.
- **Add clearer labels:** Display full KPI names, units, and currency where applicable. In particular, confirm the truncated 7.51bn KPI label.
- **Enable deeper exploration:** Retain the city, branch name, and account type slicers so users can investigate performance across different segments.

## Conclusion

The Banking Financial Performance and Customer Analysis dashboard brings together key information about customers, accounts, loans, transactions, credit scores, geographical distribution, and branches. The visuals suggest a balanced account-type portfolio and relatively steady monthly transaction activity. The credit-score and branch visuals can provide further management insight once their underlying measures and calculations have been validated.

Overall, the dashboard is a useful starting point for monitoring banking operations and exploring customer behaviour. Further validation of chart measures, clearer labelling, and improved month sorting would make its insights more reliable and actionable.
