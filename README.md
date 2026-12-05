# 🏥 Hospital Emergency Room Dashboard (Excel)

## Project Overview
An interactive **monthly report dashboard** for a hospital emergency room, built
end to end in Microsoft Excel. It tracks patient volume, waiting time,
satisfaction, admissions and department referrals, so hospital management can
spot delays and plan resources.

## Dashboard Preview
![Dashboard Preview](Final%20Dashboard%20of%20Hospital%20emergency%20room.png)

## Objectives
- Monitor patient volume month by month
- Measure average wait time and patient satisfaction
- Understand admission rates and department referrals
- Analyze patients by age group and gender
- Check how many patients were attended within the target time

## Key Metrics (Jan 2024 view)
| Metric | Value |
|---|---|
| Total Patients | 513 |
| Average Wait Time | 36.32 |
| Patient Satisfaction Score | 4.96 |
| Admitted Patients | 269 (52.44%) |
| Not Admitted | 244 (47.56%) |

## Key Insights
- **Admissions:** Slightly more than half of patients (52.44%) were admitted.
- **Referrals:** Most patients (299) had no department referral; General Practice (103) and Orthopedics (65) were the top referrals.
- **Timeliness:** 62% of patients were attended after the target time, which highlights a wait-time improvement area.
- **Demographics:** Patient counts are spread fairly evenly across age groups, and the gender split is 53% male and 47% female.

## Dashboard Features
- KPI cards with sparklines
- Year and Month slicers for dynamic filtering
- Admission status table with % bars
- Bar, column, pie and donut charts

## Project Workflow
1. Data import and cleaning with **Power Query**
2. Calendar (date) table creation
3. Data model built in **Power Pivot**
4. Calculated columns and measures using **DAX**
5. PivotTables and PivotCharts
6. Dashboard design and slicers
7. Insights and reporting

## Tools & Skills Used
- Microsoft Excel
- Power Query
- Power Pivot and DAX
- PivotTables and Slicers
- Dashboard Design

## Project Structure
- `data/` – raw hospital ER data
- `dashboard/` – final Excel dashboard
- `presentation/` – project presentation (PPT)
- `images/` – dashboard screenshots

## How to Use
1. Download `Hospital-ER-Dashboard.xlsx` from the `dashboard` folder.
2. Open it in Microsoft Excel (2016 or later recommended for Power Pivot).
3. Use the Year and Month slicers to filter the report.

## Acknowledgement
Project learned and built following the tutorial by Satish Davle.

## Author
Ananta Singh Baghel
LinkedIn: www.linkedin.com/in/
ananta-singh-baghel-575821452

