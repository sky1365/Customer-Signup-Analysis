#  Customer Sign-Up Behaviour Analysis

This repository contains a data quality audit and analysis of customer sign-up behaviour at **Rapid Scale**, a fast-growing SaaS company.  
The project was developed as part of a Business Intelligence task to support the **Monthly Business Review (MBR)**.


##  Project Objectives
- Identify data quality issues (missing values, duplicates, inconsistent categories).
- Understand user acquisition trends (sources, regions, plans).
- Analyse marketing opt-in behaviour and demographics.
- Provide actionable recommendations for the Marketing and Onboarding teams.


##  Dataset
- **customer_signups.csv** (300 rows, 10 columns)
- Columns include: `customer_id`, `name`, `email`, `signup_date`, `source`, `region`, `plan_selected`, `marketing_opt_in`, `age`, `gender`.

##  Key Steps
1. **Data Cleaning**
   - Handled missing values (e.g., filled `region` with *Unknown*, `age` with median, dropped rows without email).
   - Standardised categorical values (e.g., `Pro/PRO/pro → pro`, `nil → no`).
   - Converted `signup_date` to datetime and created weekly signup periods.
   - Removed duplicate customer IDs.

2. **Data Quality Audit**
   - Initial audit showed missing values in `email`, `region`, `signup_date`, `age`, and `gender`.
   - After cleaning, all critical fields are consistent and reliable.

3. **Analysis**
   - Sign-ups by week, source, and plan.
   - Marketing opt-in rates by gender and age.
   - Plan preferences by age bands.

##  Key Insights
- **Top Acquisition Source:** LinkedIn (highest sign-ups last month).  
- **Most Popular Plan:** Premium, especially among users aged 25–34.  
- **Marketing Opt-In:** Female users opt in more frequently than male users.  
- **Data Quality Issues:** Region and age fields contained missing/inconsistent data.

##  Recommendations
- Focus marketing budget on LinkedIn and Google (highest conversion sources).  
- Improve onboarding for Premium users, especially in the 25–34 age band.  
- Tailor opt-in campaigns for underperforming demographics (e.g., male users).  
- Standardise data entry forms to reduce inconsistent category values.  

## How to Use
1. Clone this repository:  
   ```bash
   git clone https://github.com/<your-username>/Customer-Signup-Analysis.git
