# HR Attrition Analysis Dashboard (Tableau)

Two interactive Tableau dashboards that explore who leaves an organisation and what leavers have in common, using a sample HR dataset of 1,470 employee records.

🔗 **Live dashboard:** [View on Tableau Public](https://public.tableau.com/views/HRAttritionAnalysisDashboard_17968415123700/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

## Dashboards
1. **Workforce Overview**: headcount by department, gender split, age distribution and job satisfaction by role.
2. **Attrition Drivers**: attrition rate by department, overtime, income band, tenure and business travel.

## Screenshots
### Workforce Overview
<img width="1920" height="1080" alt="dashboard1-workforce-overview png" src="https://github.com/user-attachments/assets/57c20801-99cd-4147-846a-c3f418fca44a" />


### Attrition Drivers
<img width="1920" height="1080" alt="dashboard2-attrition-drivers png" src="https://github.com/user-attachments/assets/982feefa-2644-49ab-89d5-9d21a3a59c86" />


## Key Findings
Overall attrition is **16.1%** (237 of 1,470 employees).

| Factor | Higher attrition | Lower attrition |
|---|---|---|
| Overtime | Works overtime: **30.5%** | No overtime: **10.4%** |
| Tenure | 0–2 years: **29.8%** | 10+ years: **8.1%** |
| Monthly income | Under 3K: **28.6%** | 10K+: **8.9%** |
| Business travel | Travels frequently: **24.9%** | Non-travel: **8.0%** |
| Department | Sales: **20.6%**, HR: **19.0%** | R&D: **13.8%** |

R&D has the most leavers in absolute numbers only because it is the largest department (961 employees). Sales and HR lose a larger *share* of their people.

## Skills Demonstrated
- Tableau Public: dashboard design, KPI summary, filter actions and navigation between dashboards
- Calculated fields (attrition rate) and custom bands (income, tenure)
- Comparing groups by **rate rather than count**
- Data validation (totals cross-checked against the source data)

## Dataset
A sample HR analytics dataset (1,470 employee records, 35+ fields such as department, age, income, overtime and job satisfaction) downloaded from Kaggle. It is a practice dataset, so the findings illustrate the method and do not describe a real company. The dataset does not state a currency for monthly income.

## Method
1. Reviewed the fields and validated totals (e.g. 237 leavers ÷ 1,470 employees = 16.1%).
2. Created an attrition rate field and income and tenure bands.
3. Built every attrition chart on rates, not counts.
4. Combined the charts into two dashboards with titles, formatting, filters and key insights.

## Limitations
- The findings are associations, not proven causes. The factors overlap (for example, newer employees tend to earn less).
- The data is a sample, and some groups may be small.

## Author
**Zainab Mapkar** : Computer Science Graduate, Sharjah, UAE 

[LinkedIn Profile](www.linkedin.com/in/zainab-mapkar-902529328)
