# Databel – Customer Churn Analysis (Tableau)

**▶ Interactive dashboard:** [View on Tableau Public](https://public.tableau.com/views/DatabelCustomerChurnAnalysis_/ChurnAnalytics?:language=en-GB&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

Databel is a fictional telecom company from DataCamp's case study *Analyzing Customer Churn in Tableau* (2025). The goal: find out how many customers leave, why they leave, and which customer groups are most at risk. The dataset (6,687 customers) was provided by DataCamp and is not included in this repository.

The analysis is a Tableau story with four dashboards.

---

## 1. Overview

![Overview](images/overview.png)

- **1,796 of 6,687 customers churned, a churn rate of 27%.**
- **Competitors are the main reason:** "Competitor made better offer" and "Competitor had better devices" are the two most common churn reasons (each around 17% of all customers), and *Competitor* is the largest churn category.
- **Support quality comes third:** "Attitude of support person" accounts for roughly 11%.

## 2. Age and Groups

![Age and Groups](images/age_and_groups.png)

- **Churn rises with age:** it stays around 22–27% for ages 20–60, then climbs to 33% at 65, 44% at 70 and 52% in the oldest age band.
- **Group contracts keep customers:** customers outside a group contract churn at about 33%, customers in groups of 2–6 at only 6–8%.
- A metric picker lets the viewer switch the bars between number of customers, churned customers, average monthly charge and average customer service calls.

## 3. Data & International Plan

![Data and International Plan](images/data_and_intl_plan.png)

- **Unlimited data plans don't fit light users:** among customers downloading under 5 GB a month, those *with* an unlimited plan churn at 35%, those without at 12%. At 10 GB and above, churn is about the same (~28%) with or without the plan.
- **The international plan is badly matched to usage:**
  - customers who pay for an international plan but don't call abroad churn at **71%**,
  - customers who call abroad without the plan churn at **40%**,
  - customers who call abroad *with* the plan churn at only **8%**.

## 4. Contract Type & Payment Method

![Contract Type](images/contract_type.png)

- **Month-to-month contracts drive churn:** month-to-month customers churn at roughly 29–57% depending on payment method and stay 8–19 months on average. One- and two-year customers churn below 15% and stay 30–56 months.
- Point size shows the number of customers; filters for contract type and payment method let the viewer isolate each segment.

---

## Recommendations (from the findings above)
1. **Offer international plans to customers who call abroad, and review who pays for one without using it.** This is the largest churn gap in the data.
2. **Promote group contracts and longer contracts**, the two strongest retention signals.
3. **Match data plans to usage**, so light users aren't paying for unlimited data.
4. **Pay attention to customers aged 65+**, whose churn is about twice the average.

---

## What I built in Tableau
- **Churn rate**: a calculated field turning the Yes/No churn label into 1/0, so churned ÷ all customers works at any level of detail.
- **Metric picker**: a parameter that switches one chart between several measures.
- **Data-usage groups**: customers bucketed by average monthly download (< 5 GB, 5–10 GB, ≥ 10 GB).
- **Per-customer averages**: customer service calls, extra data charges and extra international charges per customer.
- A four-part **Tableau story**, filters, a highlight table, a dual-axis chart and a map.

**Tools:** Tableau Desktop · Tableau Public
