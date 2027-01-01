# 🏥 Healthcare Executive Dashboard

## 📌 Project Overview
An interactive executive analytics dashboard built to monitor patient demand, treatment billing trends, insurance payer distribution, demographic patterns, and emergency care operations across a healthcare network. Covering **54,966 patient admission records from May 2019 to May 2024**, this report translates multi-year clinical and financial data into clear management takeaways.

---

## 🎯 Business Objectives
- **Demand & Capacity Planning:** Evaluate admission distribution across medical conditions and calendar months to guide year-round resource allocation.
- **Payer Mix & Financial Tracking:** Monitor total billing, monthly cost fluctuations, and insurer market share to prevent revenue concentration risk.
- **Clinical & Cost Risk Management:** Identify emergency admissions with abnormal test results and isolate top-decile high-cost patient records for targeted review.

---

## 📊 Executive KPIs

| Metric | Value | Notes |
| :--- | :--- | :--- |
| **Total Patient Records** | **54,966** | Admissions from May 2019 – May 2024 |
| **Insurance Providers** | **5** | Balanced ~20% share per insurer |
| **Total Billing (All Years)** | **1.41B** | Cumulative network billing |
| **Average Bill** | **25,595** | Overall mean bill per admission |
| **Average Patient Age** | **51.5** | Broad adult distribution (ages 18–85) |
| **Emergency Admissions** | **18,102** | Steady across all 12 calendar months |
| **Emergency Cases for Review** | **6,038** | ~1 in 3 emergency visits with abnormal test results |
| **High-Cost Patient Group** | **5,497** | Top 10% highest-billing patient records |

---

## 📈 Dashboard Sections & Key Insights

### 1. Executive Summary & Scoped Filters
- **Independent Interactive Slicers:** Filter individual cards and charts by **Year (cost trend)**, **Medical Condition**, **Insurance Provider**, and **Month (emergency)**, plus a one-click **Reset Filters** control.
- **Automated Executive Summary:** Upfront narrative callouts summarizing network stability, payer balance, and urgent clinical flags.

### 2. Patients & Insurance Distribution
- **Medical Condition Breakdown:**
-  Demand is distributed almost evenly across six conditions—
-  **Arthritis (9,218 | 16.8%)**, **Diabetes (9,216 | 16.8%)**, **Hypertension (9,151 | 16.6%)**, **Obesity (9,146 | 16.6%)**, **Cancer (9,140 | 16.6%)**, and **Asthma (9,095 | 16.5%)**
-  —requiring balanced clinical capacity across all specialties.
- **Insurance Provider Mix:** Payer volume is evenly split across **Cigna (20.3%)**, **Medicare (20.1%)**, **UnitedHealthcare (20.0%)**, **Blue Cross (19.9%)**, and **Aetna (19.7%)**, indicating low dependency on any single insurer.

### 3. Treatment Cost Trends
- **Monthly Average Bill Line Chart (2019–2024):** Tracks monthly billing fluctuations between **24,476 (lowest: March 2023)** and **26,862 (highest: October 2021)**, showing cyclical movement with no long-term upward or downward drift.

### 4. Patient Age & Cost Correlation
- **Age Distribution Histogram:** Patient admissions span evenly across adult age groups from **18 to 85 years**.
- **Age vs. Average Bill Comparison:** Patients **aged 60+ (25,564)** have nearly the exact same average bill as **all patients overall (25,595)**, confirming that age alone is not a primary driver of higher treatment costs.

### 5. Emergency Care & High-Cost Patient Risk
- **Emergency Admissions by Calendar Month:** Monthly emergency demand remains consistent year-round, peaking in **July (1,573)** and dipping slightly in **February (1,452)**.
- **Clinical & Financial Flag Cards:** Isolates **6,038 emergency admissions** with abnormal test results requiring structured follow-up, alongside **5,497 high-cost records** representing the top 10% of bills for management cost control.

### 6. Management Takeaways
- **Plan for Broad Demand:** Maintain balanced staffing and resources across all six medical conditions.
- **Review Flagged Emergency Cases:** Establish a dedicated clinical follow-up workflow for the **6,038** emergency cases with abnormal results.
- **Keep Emergency Readiness Steady:** Avoid seasonal staffing cuts given consistent month-to-month emergency volumes.
- **Monitor the Top-Cost Cohort:** Track the **5,497** top-decile billing records to manage overall network expenditure.
- **Look Beyond Age for Cost Drivers:** Base cost-control models on clinical complexity rather than patient age alone.

---

## 🛠️ Tech Stack
- **Data Processing & Analysis:** Python (Pandas, Matplotlib) / SQL
- **Dashboard & Visualization:** Interactive HTML/JS Dashboard *(or update with your exact BI tool)*

---

## 📸 Dashboard Preview
https://github.com/swatibarnwal-02/Healthcare-Executive-Dashboard/blob/main/Healthcare_Executive.png
https://github.com/swatibarnwal-02/Healthcare-Executive-Dashboard/blob/main/Healthcare_Executive_2.png
https://github.com/swatibarnwal-02/Healthcare-Executive-Dashboard/blob/main/Healthcare_Executive_3.png
https://github.com/swatibarnwal-02/Healthcare-Executive-Dashboard/blob/main/Healthcare_Executive_4.png
https://github.com/swatibarnwal-02/Healthcare-Executive-Dashboard/blob/main/Healthcare_executive_5.png
