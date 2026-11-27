<p align="center">
<img src="headshot-400.jpg" alt="Daniel Patterson" width="170" height="170" style="border-radius:50%;">
</p>

<h1 align="center">Daniel Patterson</h1>
<h3 align="center">Healthcare Revenue Cycle &amp; Financial Analytics</h3>
<p align="center"><b>Business Process Analyst III, Encompass Health</b> &middot; Tampa, FL<br>SQL &middot; R &middot; Python &middot; Power BI &middot; Reporting Automation &middot; Statistical Analysis</p>

<p align="center">
<a href="https://www.linkedin.com/in/daniel-patterson-b03a5718b"><img src="https://img.shields.io/badge/LinkedIn-Connect-1B365D?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="https://github.com/danielpatterson1"><img src="https://img.shields.io/badge/GitHub-Follow-1B365D?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
<a href="mailto:dpatterson6575@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-1B365D?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
<a href="Daniel_Patterson_Resume.pdf"><img src="https://img.shields.io/badge/Resume-Download-C9A227?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Resume"></a>
</p>

<p align="center">
<img src="https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white" alt="R">
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=microsoftsqlserver&logoColor=white" alt="SQL">
<img src="https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black" alt="DuckDB">
<img src="https://img.shields.io/badge/Quarto-75AADB?style=flat-square&logo=quarto&logoColor=white" alt="Quarto">
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">
</p>

<p align="center"><i>I design automated reporting pipelines, reconciliations and operational dashboards for healthcare revenue cycle<br>and finance teams, and conduct independent analysis on public healthcare and safety datasets.</i></p>

<p align="center"><b>M.S. Analytics, Georgia Institute of Technology</b> (Computational Data Analytics, expected December 2028) &middot; <b>B.A. Economics and Econometrics, University of South Florida</b></p>

---

## Project Index

| Project | What it does | Deliverable |
|:---|:---|:---|
| **Cash Posting Reconciliation** | Three pass deposit to posting matching with exceptions routed by owner and validation checks gating every render (synthetic data) | [View report](https://danielpatterson1.github.io/cash-posting-reconciliation/) · [Code](https://github.com/danielpatterson1/cash-posting-reconciliation) |
| **Aged Trial Balance Dashboard** | Discharge to payment AR view with a reason and next step for every open balance (synthetic data) | [View dashboard](https://danielpatterson1.github.io/healthcare-atb-dashboard/) · [Code](https://github.com/danielpatterson1/healthcare-atb-dashboard) |
| **Medicare Payment Variability** | Benchmarks 2,845 providers against DRG level peer norms to flag where charges and payments decouple | [View dashboard](Healthcare_Revenue_Leakage_Recovery_Model.html) |
| **U.S. Healthcare Cost & Efficiency** | Traces six decades of national spending, payer mix shifts, and where cost growth concentrates | [View dashboard](U.S._Healthcare_Dashboard.html) |
| **Tesla Fatal Crash Involvement** | Tests an adverse weather safety hypothesis against 37,654 fatal crashes, and shows why it fails | [View report](./tesla-report.html) |
| **Work Wins & Case Studies** | Production analytics at enterprise scale | [View case studies](./Work-wins.html) |
| **About Me** | Background and technical stack | [Read more](./About.html) |

---

## Medicare Payment Variability

### Revenue Leakage Detection Model

<p>
<img src="https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white" alt="R">
<img src="https://img.shields.io/badge/Quarto-75AADB?style=flat-square&logo=quarto&logoColor=white" alt="Quarto">
<img src="https://img.shields.io/badge/CMS_Claims-1B365D?style=flat-square" alt="CMS Claims">
<img src="https://img.shields.io/badge/Peer_Benchmarking-1B365D?style=flat-square" alt="Peer Benchmarking">
<img src="https://img.shields.io/badge/Outlier_Detection-1B365D?style=flat-square" alt="Outlier Detection">
</p>

Hospitals billing the same DRG do not get paid the same way. Some of that spread is legitimate: case mix, wage index, teaching status, outlier payments. Some of it is not, and identifying the difference is the core work of payment integrity review.

This model separates the two. It benchmarks **2,845 providers** against DRG level peer norms, measures how far each provider's charge to payment relationship departs from its comparison group, and ranks the resulting gaps so the largest and most anomalous rise to the top of a work queue.

| Providers benchmarked | Variance exposure identified | Concentration |
|:---:|:---:|:---:|
| **2,845** | **$8.2B** | **Top 10 providers** |

**How the model works**

| Step | What it does |
|:---|:---|
| DRG level peer grouping | Compares each provider only against hospitals billing the same procedure, so case mix does not masquerade as anomaly |
| Charge to payment decoupling | Measures where submitted charges and realized Medicare payments move independently rather than together |
| Variance decomposition | Separates spread that DRG and provider characteristics explain from spread that they do not |
| Outlier ranking | Scores and sorts providers by departure from peer norm, producing a prioritized review list |
| Concentration analysis | Establishes that exposure is heavily top loaded rather than evenly spread, which is what makes it actionable |

> **On what exposure means.** Exposure is a screening signal that flags where payment patterns diverge from peer norms. It is not a recovery estimate. Converting any share of it into recoverable revenue would require claim level adjudication data the public files do not contain. The value of the model is triage: it tells you which 10 providers to look at first out of 2,845, not what you will collect.

**Why it matters.** This is the same shape of problem payment integrity vendors and payer SIU teams solve daily. The exercise here was building the screening layer end to end on public data, including the discipline of labeling the output as a lead list rather than a recovery forecast.

**[Open the dashboard →](Healthcare_Revenue_Leakage_Recovery_Model.html)**

---

## U.S. Healthcare Cost, Payments, and Efficiency

<p>
<img src="https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white" alt="R">
<img src="https://img.shields.io/badge/plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white" alt="plotly">
<img src="https://img.shields.io/badge/CMS_NHEA-1B365D?style=flat-square" alt="CMS NHEA">
<img src="https://img.shields.io/badge/Time_Series-1B365D?style=flat-square" alt="Time Series">
<img src="https://img.shields.io/badge/Interactive-1B365D?style=flat-square" alt="Interactive">
</p>

The United States spends more per person on healthcare than any comparable country and does not get proportionally more health for it. The observation is widely cited but explains little on its own. This dashboard examines it in detail using the CMS National Health Expenditure Accounts.

| Annual national spending | Share of GDP | Publicly funded |
|:---:|:---:|:---:|
| **$5T+** | **about 18%** | **about one third** |

The finding that reframes the rest: decomposing growth shows that **higher cost per person, not population growth, drives most of the increase**. That redirects the question from demographics to unit cost. Spending per person has also grown faster than GDP per capita, which is the affordability gap and the part that compounds.

**What the dashboard covers**

| View | Question it answers |
|:---|:---|
| Spending trends | How has national health expenditure grown over time in absolute terms, per capita, and as a share of GDP? |
| Category breakdown | How much goes to hospital care, physician and clinical services, prescription drugs, and administration? |
| Payer mix | How has the split between Medicare, Medicaid, private insurance, and out of pocket spending shifted? |
| Growth decomposition | Which categories are accelerating, which have flattened, and where is growth compounding? |
| Efficiency measures | Where does spending growth outpace the growth in services delivered? |

> **On what this data can and cannot show.** The NHEA measures dollars, not health. Nothing here supports a claim about whether the spending buys value, only about where it goes. The efficiency views compare spending growth against population and income growth, which is a useful proxy rather than a productivity measure.

**[Open the dashboard →](U.S._Healthcare_Dashboard.html)** · [Executive summary](U.S._Healthcare_README.md) · [Source code](U.S._Healthcare_Report_RMD.Rmd)

---

## Tesla Fatal Crash Involvement

### Geography, Weather, and Exposure · NHTSA FARS 2023

<p>
<img src="https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white" alt="R">
<img src="https://img.shields.io/badge/Quarto-75AADB?style=flat-square&logo=quarto&logoColor=white" alt="Quarto">
<img src="https://img.shields.io/badge/Logistic_Regression-1B365D?style=flat-square" alt="Logistic Regression">
<img src="https://img.shields.io/badge/Power_Analysis-1B365D?style=flat-square" alt="Power Analysis">
</p>

Tests whether Tesla vehicles are disproportionately involved in fatal crashes during adverse weather, using all 37,654 fatal crashes in the 2023 FARS file.

> **The headline result is a null.** Raw figures suggest a rain effect. It does not survive testing. The association is not statistically distinguishable from zero, it is fully consistent with the geographic concentration of the Tesla fleet in warm states that get rain and little snow, and it is smaller than the available sample could reliably detect.

**What the analysis does to establish that**

| Method | Purpose |
|:---|:---|
| Logistic regression, state fixed effects | Separates a weather signal from fleet geography |
| Single state sensitivity check | Holds climate and road network constant by construction |
| Wilson score intervals | "Above baseline" means resolvable, not just numerically different |
| Minimum detectable effect | Bounds the null instead of leaving it ambiguous |
| Model year hardware split | Tests the camera only mechanism claim on its own terms |
| Inline generated figures | No number in the prose can drift from the code behind it |

**[Read the full report →](./tesla-report.html)**

---

## Work Wins & Case Studies

Production analytics work, summarized without proprietary figures. Further detail is available on request.

- **Enterprise cash reconciliation platform.** Reconciles deposits against posting activity at a 98.5% match rate across roughly a billion dollars in annual volume. Surfaced a multimillion dollar auto posting break that manual review had not caught.
- **Bad debt write off reporting program.** Parameterized pipeline generating facility level dashboards across 170+ hospitals from a single source file, extended into a regional rollup for Regional Controllers.
- **Duplicate payment detection.** Identified duplicate payment exposure at roughly 99% precision, drove a about 60% month over month reduction through payer and day trend root cause analysis, and rebuilt the review as a DuckDB backed analytics platform with full history.
- **Due diligence write off automation.** Automated Medicaid, BCBS and QMB workflows that have identified more than $1M in substantiated write off value, each validated account by account.
- **Underperformers reporting.** All facility and team level scorecards used by operations leadership.
- **Credit balance and Medicaid AR reporting suite.** Recurring operational reporting with scheduled distribution.

**[Full case studies →](./Work-wins.html)**

---

## Technical Stack

| Area | Tools |
|:---|:---|
| **Languages** | R, Python, SQL |
| **Data** | DuckDB, SQL Server, Parquet/Arrow, dplyr, pandas |
| **Reporting & BI** | Power BI, Quarto, RMarkdown, flexdashboard, ggplot2, plotly, Excel/VBA |
| **Statistics** | Logistic regression, hypothesis testing, power analysis, uncertainty quantification |
| **Workflow** | Git, parameterized pipelines, automated scheduling |

---

<h3 align="center">Get in touch</h3>

<p align="center">
<a href="https://www.linkedin.com/in/daniel-patterson-b03a5718b"><img src="https://img.shields.io/badge/LinkedIn-1B365D?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="mailto:dpatterson6575@gmail.com"><img src="https://img.shields.io/badge/Email-1B365D?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
<a href="https://github.com/danielpatterson1"><img src="https://img.shields.io/badge/GitHub-1B365D?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
</p>

<p align="center"><sub>Independent projects use public datasets (CMS, NHTSA FARS) and reflect my own analysis.<br>Employment work is summarized without proprietary figures.</sub></p>
