Customer Behaviour Analysis and Churn Risk Assessment

An end-to-end data analytics solution examining subscriber behavior, attrition drivers, and retention opportunities for a subscription-based telecommunications provider.

Project Objectives

• Clean and structure raw telecommunications subscriber data for analysis.
• Calculate baseline customer retention, churn rates, and monthly revenue at risk.
• Identify behavioral, lifecycle, and service-usage patterns driving customer attrition.
• Segment subscribers into actionable risk profiles and build an interactive Power BI dashboard.
• Deliver evidence-based recommendations to reduce churn and improve customer experience.

Tools & Tech Stack

• Microsoft Excel: Data cleaning, redundant column removal, missing value standardization, data quality auditing, and feature engineering (Tenure Cohort, Total Services Subscribed).
• Python (Pandas): Exploratory data analysis (EDA), cross-tabulation of churn drivers, and rule-based behavioral segmentation (Customer Segment).
• Power BI Desktop: DAX measure modeling and single-page interactive executive dashboarding.

Repository Files

• Telco_customer_churn.xlsx — Raw IBM Telco Customer Churn dataset (Source: Kaggle).
• Data Quality Audit Log(Customer Behaviour Analysis).xlsx — Five-category data quality audit table documenting anomalies, affected counts, and remediation actions.
• churn_and_customer_analysis.ipynb — Python (Pandas) Jupyter Notebook for exploratory analysis and customer segmentation.
• Telco_Final_For_PowerBI.xlsx — Cleaned and segmented dataset feeding the Power BI report.
• Telco_customer_churn.pbix — Interactive Power BI executive dashboard.

Key Findings & Metrics

• Subscriber Base: 2,128 Month-to-month Fiber Optic customers (966 Active / 1,162 Churned).
• Churn & Retention Rate: 54.61% Churn Rate vs. 45.39% Retention Rate, resulting in $100,482 in lost Monthly Recurring Revenue (MRR).
• Lifecycle Risk: Early-stage subscribers (0–6 Months) experience over 70% churn, whereas customers retained beyond 2 years drop below 40% churn.
• Primary Churn Drivers: Frontline support dissatisfaction (Attitude of support person), rival speed/data offerings, and product dissatisfaction.
• Customer Segments:
	• High-Risk Newcomers (~65% churn): Month-to-month customers in their first 12 months.
	• At-Risk High Spenders (~43% churn): Established customers (>12 months) paying $80+/month.
	• Steady Mid-Tier (~41% churn): Established customers (>12 months) paying under $80/month.

Strategic Recommendations

1. 180-Day Onboarding Program: Proactive check-ins at Days 14, 45, and 90 with a Month-7 loyalty incentive to curb early-stage drop-off.
2. Support Quality Overhaul: Empathy and first-contact resolution training plus automated supervisor escalation on low support ratings.
3. Contract Upgrade & Speed Incentives: Offer high-spending Month-to-month users free speed boosts or 10% discounts to transition onto 1- or 2-year plans.
4. Protective Add-On Bundling: Include complimentary 3-month trials of Tech Support and Online Security and improve website self-service tools.
