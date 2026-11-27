# Customer Churn Analysis – Exploratory Data Analysis (EDA)
> *An end-to-end exploratory data analysis using **Python** to uncover behavioral patterns, risk thresholds, and customer characteristics driving subscription churn.*

---
## 1. Overview

### Objective
* **Context:** High customer churn directly erodes recurring revenue, yet raw subscription logs alone do not clearly reveal which behavioral triggers or demographic segments carry the highest attrition risk.
* **Business Questions:**
  * ❓ **Q1:** What is the overall churn distribution across the customer base?
  * ❓ **Q2:** How do behavioral friction points (support calls, payment delays) correlate with customer churn?
  * ❓ **Q3:** Which demographic and subscription attributes (contract length, total spending, age) distinguish churned users from retained customers?
* **Project Outcome:** A reproducible Python EDA workflow that isolates clear quantitative churn thresholds and provides actionable retention signals.

### Dataset
* **Data Source:** Public Customer Churn Dataset
* **Dimensions:** **505,207 records** × **12 features**
* **Target Variable:** `churn` (Binary classification: Churned vs. Retained)
* **Key Features Analyzed:** `support_calls`, `payment_delay`, `contract_length`, `total_spend`, `age`.

### Tech Stack & Libraries
* **Environment & Language:** Python (Google Colab)
* **Data Manipulation:** `Pandas`, `NumPy`
* **Data Visualization:** `Matplotlib`, `Seaborn`

## 2. Data Preparation & Analytical Approach

Before running statistical and visual analysis, the raw dataset went through systematic preprocessing:
1. **Structural Inspection:** Audited dataset dimensions, feature data types, and numerical vs. categorical distributions.
2. **Data Cleaning:** Checked for and removed duplicate entries, and identified/handled missing values to ensure data integrity.
3. **Univariate & Bivariate EDA:** Examined overall churn balance and evaluated churn rate variations across five core drivers: *Support Calls, Payment Delay, Contract Length, Total Spending, and Age*.

---

## 3. Key Insights

### 1️⃣ Support Calls and Churn

![Churn Rate by Support Calls](Notebook/figure/churn_by_support_calls.png)

* **Critical Threshold (> 5 Calls):** Customers making **more than 5 support calls** exhibit a dramatically higher churn rate compared to those with fewer interactions.
* **Takeaway:** Repeated support tickets signal unresolved friction or dissatisfaction, making call frequency a leading early-warning indicator of churn risk.

---

### 2️⃣ Payment Delay and Churn

![Churn Rate by Payment Delay](Notebook/figure/churn_by_payment_delay.png)

* **Critical Threshold (≥ 21 Days):** Customers with payment delays of **21 days or more** experience an extremely sharp spike in churn, whereas customers paying within 20 days maintain substantially lower churn rates.
* **Takeaway:** Billing friction or overdue invoices beyond the 3-week mark strongly precede customer departure.

---

### 3️⃣ Contract Length and Churn

![Churn Rate by Contract Length](Notebook/figure/churn_rate_by_contract_length.png)

* **Monthly Vulnerability (~99.8% Churn):** Customers subscribed to **Monthly contracts** exhibit an exceptionally high churn rate (~**99.8%**), contrasting sharply with the much stronger retention observed in **Quarterly** and **Annual** plans.
* **Takeaway:** Lack of long-term commitment makes monthly subscribers highly susceptible to short-term attrition.

---

### 4️⃣ Total Spending and Churn

![Churn by Total Spending](Notebook/figure/distribution_of_total_spend_by_churn_status.png)

* **Low-Spend Risk (< 500):** Customers with total spending **below 500** show noticeably higher churn propensity.
* **Takeaway:** Because spending distributions still overlap between churned and retained groups, total spend alone is a secondary indicator that should be combined with behavioral metrics.

---

### 5️⃣ Customer Age and Churn

![Churn Rate by Age](Notebook/figure/churn_rate_by_age.png)

Customers aged **51 and above** exhibit a noticeably higher churn rate than younger age groups, suggesting that age may be associated with differences in customer retention patterns.

## 4. Conclusion

### 💡 Summary of Key Findings
* **Primary Behavioral Triggers:** Frequent customer support interactions (**> 5 calls**) and prolonged overdue payments (**≥ 21 days**) show the strongest behavioral correlation with churn.
* **Structural & Demographic Risk:** **Monthly contract** holders (~**99.8%** churn), low-spending users (**< 500**), and customers aged **51+** represent the highest-risk segments.

### 🚀 Actionable Retention Recommendations

| Risk Segment / Trigger | Data Signal | Recommended Retention Action |
| :--- | :--- | :--- |
| **📞 High-Friction Users** | **> 5 Support Calls** | Trigger an automatic **Priority Escalation** at the 4th support call to resolve root issues before churn occurs. |
| **💳 Overdue Accounts** | **Payment Delay ≥ 21 Days** | Send automated payment reminders at **Day 14** and offer flexible grace periods or auto-pay incentives before Day 21. |
| **📅 Monthly Subscribers** | **Monthly Plan (~99.8% Churn)** | Introduce targeted upgrade campaigns (e.g., *2 months free* or discounted rates) encouraging monthly users to switch to **Quarterly/Annual plans**. |
| **👵 Senior & Low-Spend Users** | **Age ≥ 51 & Spend < 500** | Conduct UX onboarding reviews for older demographics and deploy early-lifecycle engagement nudges to lift product adoption above the 500-spend threshold. |

## 5. Project Notebook

For the complete Python code and detailed analysis, see [Customer Churn EDA Notebook](Notebook/customer_churn_eda.ipynb).
