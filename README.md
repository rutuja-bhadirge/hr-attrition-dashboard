# HR Attrition Analytics Dashboard (Power BI)

An end-to-end Power BI project that answers three questions for an HR team: **who is leaving, why, and where should we act first?**

Of the 1,470 employees in the dataset, **237 have left (16.1% attrition)**. The dashboard breaks that number down by role, tenure, pay, overtime and more, and judges every group against the company average.

---

## Data source

The data is the **IBM HR Analytics Employee Attrition & Performance** dataset from [Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset) (original: 1,470 employees, 35 columns). It is a **fictional dataset created by IBM data scientists**, so the findings below illustrate the analysis approach and are not conclusions about a real company.

The version used here was a course copy with 10 duplicate rows added (1,480 rows) and three extra helper columns (`EmpID`, `AgeGroup`, `SalarySlab`). After removing the duplicates it matches the original 1,470 records.

---

## Dashboard preview

| Page | Preview |
|---|---|
| **1. Overview**: where attrition is highest | ![Overview](screenshots/page1_overview.png) |
| **2. Drivers**: why people leave | ![Drivers](screenshots/page2_drivers.png) |
| **3. Insights & Actions**: who to retain first | ![Insights and Actions](screenshots/page3_insights.png) |

A PDF copy is included: [`HR_Attrition_Dashboard.pdf`](HR_Attrition_Dashboard.pdf)

---

## Key findings

| Finding | Evidence |
|---|---|
| **Overtime is the strongest driver** | 30.5% attrition with overtime vs 10.4% without. Overtime staff are 28% of employees but 54% of leavers. |
| **Entry-level staff on overtime are at greatest risk** | 156 employees at job level 1 who work overtime leave at **52.6%**. |
| **The first two years matter most** | 34.9% of first-year employees leave, and 43% of all leavers left within two years of joining. |
| **Low pay is linked to leaving** | Attrition is 21.8% under 5k a month vs 3.8% above 15k. Leavers earned about 4,787 on average vs 6,833 for stayers. |
| **Role matters more than department** | Sales Representatives leave at 39.8%, Laboratory Technicians at 23.9%. By department: Sales 20.6%, HR 19.0%, R&D 13.8%. |
| **Young employees leave most** | 35.8% attrition in the 18-25 age group. |
| **Stock options are linked to retention** | 24.4% attrition with no stock options vs 9.4% and 7.6% at options levels 1 and 2. |

### Recommended actions

1. Cap overtime for entry-level staff, starting with Laboratory Technician and Sales Representative teams.
2. Strengthen onboarding in the first two years (structured plan, 30/90-day check-ins, mentor).
3. Review pay for roles under 5k a month and set a clear progression path.
4. Extend stock options to high-risk roles.

> **Note:** these patterns show association, not proof of cause. Some groups are small (for example, only 24 Sales Representatives work overtime), so those rates are indicative, not precise.

---

## Why rates, not counts

A chart of raw leaver counts mostly reflects headcount. For example, Life Sciences has the most leavers because it is the biggest education group, but its attrition rate (14.7%) is below average. Technical Degree (24.2%) and HR (25.9%) backgrounds actually leave at much higher rates.

So every chart in this dashboard shows **attrition rate** (leavers ÷ employees in that group) against a **16.1% company-average line**. Bars above the line are coral, and bars below it are blue.

---

## Process

### 1. Data cleaning (Power Query)
- Removed **10 duplicate employee records** (1,480 rows down to 1,470).
- Fixed an inconsistent category (`TravelRarely` vs `Travel_Rarely`).
- Removed columns with no information (`EmployeeCount`, `StandardHours`, `Over18`) and an unused duplicate ID.
- Left blank values in `YearsWithCurrManager` as blanks rather than filling them with made-up numbers.
- Created readable labels for 1-4 rating scales and education levels.
- Built an **Attrition Flag** (1/0), **Tenure Band** and sort columns so charts appear in a logical order.

### 2. Data model and DAX measures
```
Total Employees      = COUNTROWS(Employees)
Attrition Count      = SUM(Employees[Attrition Flag])
Attrition Rate       = DIVIDE([Attrition Count], [Total Employees])
Company Attrition Rate = CALCULATE([Attrition Rate], ALL(Employees))
Rate vs Company      = [Attrition Rate] - [Company Attrition Rate]
High-Risk Attrition Rate =
    CALCULATE([Attrition Rate], Employees[OverTime] = "Yes", Employees[JobLevel] = 1)
Overtime Share of Leavers =
    DIVIDE(CALCULATE([Attrition Count], Employees[OverTime] = "Yes"), [Attrition Count])
```

### 3. Dashboard design
- 3 pages with a consistent header, KPI cards, synced slicers and a restrained palette (navy, coral for attrition, slate blue).
- Visuals: column and bar charts with a company-average reference line, a heatmap matrix (job role by overtime), a scatter plot (income against tenure), a decomposition tree, and the Key Influencers visual.

---

## Tools
Power BI Desktop, Power Query, DAX

## Files
```
hr-attrition-dashboard/
├── HR_Attrition_Dashboard.pbix     # Power BI report
├── HR_Attrition_Dashboard.pdf      # PDF export
├── dataset/HR_Analytics.csv        # Course copy of the IBM Kaggle dataset (see Data source)
├── screenshots/
│   ├── page1_overview.png
│   ├── page2_drivers.png
│   └── page3_insights.png
└── README.md
```

## How to open
Download the `.pbix` file and open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).

---

## Author
**Rutuja Bhadirge** · GitHub: [rutuja-bhadirge](https://github.com/rutuja-bhadirge)
