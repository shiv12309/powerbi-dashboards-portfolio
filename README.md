# Power BI Dashboards Portfolio

End-to-end business intelligence and HR analytics dashboards built in **Power BI Desktop**. Because GitHub cannot preview `.pbix` files directly, this `README.md` summarizes each dashboard, links to the downloadable files in the repository, and highlights key metrics and business insights.

## Dashboards Included

| # | Dashboard / Page | Focus Area | File |
| :--- | :--- | :--- | :--- |
| 1 | [**HR Attendance & Leave Analysis**](#1-hr-attendance--leave-analysis) | Attendance rate, sick/LOP days, late arrivals, overtime, and WFO compliance | [`attendance-leave.pbix`](attendance-leave.pbix) |
| 2 | [**Attrition & Retention**](#2-attrition--retention) | Exits, voluntary/regrettable attrition, retention %, and exit reasons | [`attrition-retention.pbix`](attrition-retention.pbix) |
| 3 | [**Payroll & Compensation**](#3-payroll--compensation) | Employer cost, component breakdown, department/city pay, and statutory TDS | [`payroll-compensation.pbix`](payroll-compensation.pbix) |
| 4 | [**Performance & L&D**](#4-performance--ld) | Performance ratings, training hours, completion status, and promotions | [`performance-ld.pbix`](performance-ld.pbix) |
| 5 | [**Talent Acquisition**](#5-talent-acquisition) | Hiring funnel, source of hire, cost per hire, and offer decline reasons | [`talent-acquisition.pbix`](talent-acquisition.pbix) |
| 6 | [**Workforce Overview**](#6-workforce-overview) | Headcount, demographics, location split, tenure, and hiring trends | [`workforce-overview.pbix`](workforce-overview.pbix) |

## Key Techniques & Analytical Approach

- **Interactive Slicers & Cross-Filtering:** Dynamic filters for Year, Month, Department, City/Location, Gender, and Exit Type to slice KPIs across every view.
- **KPI Design & Storytelling:** Built dedicated executive summary cards, trend lines, waterfall/treemap breakdowns, and recruitment funnels for quick decision-making.
- **DAX & Calculations:** Created custom measures for rates, ratios, YoY growth, and per-employee averages (e.g., Cost per Employee, Offer-to-Join Ratio, WFO Compliance %).

## Dashboard Walkthroughs & Key Takeaways

### 1. HR Attendance & Leave Analysis
<img width="512" height="284" alt="image_582068" src="https://github.com/user-attachments/assets/93dcd697-f850-4d44-a3d3-6d54128161ae" />

- **Attendance & Leave KPIs:** **91.3%** Attendance Rate, **12.13** Sick Days/Employee, **0.97** LOP Days/Employee, **0.65** Late Arrivals/Employee, and **5.32** Overtime Hours/Employee.
- **WFO & Department Trends:** **57.63%** overall WFO Compliance, led by Administration & Facilities; Engineering accounts for the largest total leave volume across departments.
- [Back to table](#dashboards-included)

### 2. Attrition & Retention
<img width="512" height="285" alt="image_582102" src="https://github.com/user-attachments/assets/1b7b2ee8-ba6d-472f-bfe5-a1849ff61059" />

- **Attrition Snapshot:** **987** total exits (**42.93%** attrition, **57.07%** retention), with **36.06%** voluntary attrition, **22.44%** regrettable attrition, and **8.26%** early attrition.
- **Exit Drivers & Peaks:** **83.99%** (**829**) of exits were voluntary vs. **16.01%** (**158**) involuntary; monthly exits peaked in **June (114)**, with **Work-Life Balance (99)** as the top voluntary exit reason and **Sales & Business Development (38.05%)** showing the highest voluntary attrition rate.
- [Back to table](#dashboards-included)

### 3. Payroll & Compensation
<img width="512" height="282" alt="image_587300" src="https://github.com/user-attachments/assets/08e2191e-7137-4fe0-bb7c-99884ddb5154" />
<img width="512" height="287" alt="image_5873da" src="https://github.com/user-attachments/assets/d0403cf4-2be1-47b2-ace2-f43cbfe67512" />
<img width="512" height="289" alt="image_5876bd" src="https://github.com/user-attachments/assets/410a8fed-4530-4c84-b174-f33d5b1feefb" />

- **Cost Overview:** **₹538.29 Cr** Employer Cost, **₹505.65 Cr** Gross Pay, **₹416.10 Cr** Net Pay, **98.72K** Avg Fixed Gross, and **9.21%** Bonus % of Gross across an average monthly headcount of **1.27K**.
- **Seasonal & Hub Patterns:** **June 2025** peaked at **₹31.4 Cr** (vs. **₹15.7 Cr** in December) due to annual bonuses and increment arrears; **Engineering (₹209.02 Cr)** and **Bengaluru** lead overall employer cost, with **₹114K** Avg Fixed Gross in Bengaluru.
- **Statutory & Deductions:** **₹656M** TDS Total, **₹32.63 Cr** Statutory Cost, **44** ESI-covered employees, and **0.08%** LOP Rate; **Karnataka** contributed the highest Professional Tax (**₹27.24L**).
- [Back to table](#dashboards-included)

### 4. Performance & L&D
<img width="512" height="286" alt="image_58773d" src="https://github.com/user-attachments/assets/15cd5f30-e10b-4806-9c96-21dd49ef5475" />

- **Ratings & Promotions:** **35.7%** of employees rated 4–5, **4.08** Average Feedback score, and **33.4%** promotion rate; annual promotions climbed from **45 (2021)** to **142 (2025)**.
- **Training Impact:** **13,841** completed training records led by **Technical (14.9K hours)** and **Compliance (7.5K hours)** categories.
- [Back to table](#dashboards-included)

### 5. Talent Acquisition
<img width="512" height="286" alt="image_5877bd" src="https://github.com/user-attachments/assets/d0770bef-1af4-4233-a6f3-7dabd83f5da1" />

- **Hiring Funnel & Speed:** From **3,379** applications in 2025 to **142** joins (**63.7d** Time to Hire, **84.2d** Time to Join, **45.04** Time to Fill, **91.5%** Offer-to-Join Ratio, **71.72%** Offer Acceptance, and **67.7%** filled within SLA).
- **Source & Cost:** **₹42K** average Cost Per Hire; **Naukri.com (22.36%)**, **Campus Placement (18.8%)**, and **Employee Referrals (17.25%)** led hires, while **Relocation (26)** and **Better Offer (20)** were top decline reasons.
- [Back to table](#dashboards-included)

### 6. Workforce Overview
<img width="512" height="286" alt="image_587ac1" src="https://github.com/user-attachments/assets/513896e0-7b3d-49e6-b602-71445a7e7061" />

- **Headcount & Diversity:** **2,299** total employees (**1,312** active, **987** exited) across **13** departments and **6** locations, with a **35.3%** female workforce (**811** female, **1,488** male).
- **Distribution:** **Engineering (824)** is the largest department and **Bengaluru (708)** is the top hub, followed by **Hyderabad (426)** and **Pune (420)**; hiring recovered to **252** in 2025 after dipping to **164** in 2023.
- [Back to table](#dashboards-included)

## How to Open the Reports

1. Click any `.pbix` file in the table above (or in the repository file list) and select **Download** / **View raw**.
2. Open the file in **Power BI Desktop** to explore all interactive slicers, tooltips, and drill-through views.
