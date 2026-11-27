<div align="center" markdown="1">

# Work Wins & Case Studies

**Analytics · Automation · Operational Reporting · Data Storytelling**

<a href="./"><img src="https://img.shields.io/badge/←_Back_to_Portfolio-1B365D?style=for-the-badge" alt="Back to portfolio"></a>
<a href="./About.html"><img src="https://img.shields.io/badge/About_Me-1B365D?style=for-the-badge" alt="About"></a>
<a href="Daniel_Patterson_Resume.pdf"><img src="https://img.shields.io/badge/Resume-C9A227?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Resume"></a>

<sub>Updated November 2026 · Figures are stated as scale and ratio rather than exact internal amounts</sub>

</div>

<br>

---

## Overview

Over the last two years I have built analytics, automation, and reporting systems that made financial data more accurate, got insights to leadership faster, and gave operations tighter control across cash reconciliation, credit balance, Medicaid AR, bad debt, and refund reconciliation.

In 2026 I was promoted to Business Process Analyst III and given nearly full ownership of enterprise wide bad debt and underperformer reporting across every facility in the network. Since then I have built the claim to cash dashboard the business office runs its mornings on and automated the daily cash posting review; both were presented at the quarterly town hall. The flagship bad debt report was selected for presentation up the leadership chain.

| Theme | What it looks like |
|:---|:---|
| **Claim to cash visibility** | Every discharge followed from claim generation to payment, with one click from any number to the accounts behind it |
| **Reconciliation at scale** | Matching across multiple sources and roughly a billion dollars in annual deposit volume at a 98.5% match rate |
| **Automation** | Manual recurring reports converted into scheduled pipelines with one click refresh and automated distribution |
| **Payment integrity** | Duplicate detection and root cause analysis driving a sustained about 60% month over month reduction |
| **Enterprise reporting** | Frameworks scaled from single facility pilots to network wide across 170+ hospitals |
| **Standards** | Report layout standard and audit guidelines adopted across the analyst team |

---

## Flagship: Claim to Cash Dashboard

**The problem.** Leadership could see the accounts receivable total but not where individual claims were stuck: which had never been built, which were built but never sent, which the payer had answered, and which had gone silent. Finding out meant pulling a spreadsheet and filtering it by hand.

**What I built.** An eleven page dashboard that follows every discharge since the start of the fiscal period through claim generation, release, payer response and payment, and shows where each one stopped. Every chart opens the accounts behind it, in the report itself, with an Excel export of exactly those rows, so nobody has to ask analytics for a list. Over the first three weeks it grew on user feedback: unreleased claims split by cause (never built, held on a billing edit, built but never sent), a Medicare book of business by discharge month and fiscal intermediary, electronic versus paper claim routing by payer, and the clearinghouse claim identifiers on every account so the AR team can go straight from the list to the claim.

| Measure | Result |
|:---|:---|
| Discharges followed | 100K+ across 170+ facilities |
| Expected payment tracked | $1.5B+ |
| Report pages | 11, every chart clickable to the accounts |
| Time to adoption | Director and AR teams working from it within two weeks |

**Why the click through mattered.** The first version answered "what is the number". The click through changed the question to "why is this facility different", and the director found a paper claim pattern for one payer group and a data gap on two accounts directly from the report, without a data request. It was presented at the quarterly town hall.

End to end ownership: source design across the patient accounting, claim output and hospital reference data, the derived field logic for every stage, the click through and export layer, the daily automated render and send, and every revision from three rounds of director and manager feedback.

---

## Flagship: Daily Cash Posting Review

**The problem.** An assistant director reviewed the bank deposit log against patient accounting postings by hand every morning: raw exports, manual row deletions, a pivot of variance count and dollars by facility, and an email. The judgment behind that review rested with a single person.

**What I built.** A daily dashboard that reproduces the review from the source feeds and applies the reviewer's rules: which deposits are genuinely open, which are auto posts still inside their posting window, which are set aside with a reason that has since gone stale, and which have never been touched. Views by facility, by assigned rep, and over time, with a separate copy for Puerto Rico and every bar clickable to the deposits behind it. It was validated in parallel against the manual review: nothing on the reviewer's list was missing from the report, and every difference traced to a documented rule the reviewer confirmed.

| Measure | Result |
|:---|:---|
| Match against the manual review | Nothing missed |
| Dollars sitting over 30 days, launch to three weeks later | Down 78% |
| Deposits over 30 days old, same period | Down about 40% |
| Distribution | Fourteen recipients daily; managers forward it to their teams |

**What the managers said.** One click access to outstanding items by facility or by employee; the lists of what needs a new note, a carry forward update or an escalation; auto posts inside their window kept apart from those past it; and high dollar items visible at a glance so they can point their teams at what matters that day. Aged dollars declined because they became visible every morning.

---

## Flagship: Medicare Cash Reconciliation Platform

**The problem.** The Cash team had no reliable ongoing way to confirm that received cash was being posted timely and accurately. What existed was a manual comparison between two systems.

**What I built.** A reconciliation framework spanning five separate data sources. A large share of the effort went into standardizing account numbers and payment identifiers across systems that each formatted them differently, stripping prefixes, letters, and inconsistent formatting so records could be matched with confidence. On top of the standardized identifiers I built a confidence scoring model that rates each payment match by how many independent sources support it.

Initial reconciliation covered roughly 35K payment records tied to nearly 30K accounts, with about two thirds independently supported by at least one outside source. From there it evolved into an operational dashboard tracking deposits by facility and fiscal intermediary, calculating true posting lag, the actual number of days between a deposit landing and the matching payment posting, rather than relying on a date tolerance approximation.

| Measure | Result |
|:---|:---|
| Match rate, deposits traced to posting activity | **98.5%** |
| Match rate by dollar value | **99.5%** |
| Exact penny level agreements between systems | **5K+** |
| Median posting lag | **Same day** |
| Unmatched deposits narrowed to actionable exceptions | **About 100** |

> **Why the median mattered as much as the exceptions.** The reconciliation was commissioned to find problems, and it did surface an auto posting break worth reviewing. But the same day median also confirmed that existing posting processes were working well, which is a finding leadership needed just as much and would not have had otherwise.

End to end ownership: requirements discovery, identifier standardization, matching and confidence scoring methodology, and the transition from a one time workbook analysis into a recurring operational monitoring tool.

---

## Flagship: Enterprise Bad Debt Reporting Program

**The goal.** Give hospital leadership a clean, repeatable read on bad debt: how it trends quarter over quarter, where the biggest cleanup opportunities sit, and which segments drive the picture.

It started as a single facility pilot, with the structure and visual language designed from the outset to translate to every other facility. The pilot proved out well enough that I was given nearly full ownership of the program, and the finished report was selected for presentation up the leadership chain.

The pilot became the flagship implementation for a broader initiative, expanding into an executive package consolidating write off trends, root cause classification, financial risk concentration, and improvement recommendations. That analysis surfaced a coordination of benefits write off pattern that led to discussions on new front end tracking methods.

Rather than looping the per facility build, I rearchitected the reporting logic into a single package covering every facility across the network at once, delivered ahead of a hard deadline and confirmed by the requesting stakeholder same day. The framework was later extended into a seven page regional rollup for Regional Controllers.

---

## Flagship: Credit Balance Operational Report

Built to give the department a single, accurate picture of credit balance activity: monthly and weekly trends, decentralized versus centralized comparisons, team throughput, payer drivers, and compliance timing.

The design choices carry the report. Daily average inventory and dollars smooth out noise so trends stay readable. Team drilldowns let managers see accounts, dollars, payer mix, and throughput at their own level. A pre and post view brackets a major operational restructuring, a weekly lens catches inflow shifts and timing outliers, and responsible party insights show when a payer is driving the numbers.

It became the department wide standard layout and introduced the Executive Summary plus KPI Box format now used across other departmental reports.

---

## Payment Integrity

<details markdown="1">
<summary><b>Duplicate payment review and monitoring platform</b></summary>

<br>

**The review.** Find the duplicates, determine the cause, quantify exposure, drive remediation. The analysis surfaced seven figures in duplicate payments, roughly 60% from delayed insurance postings, 28% from automatic posting errors, and 12% from cash posting errors.

**The fixes.** Improved EDI response tracking, extended the posting delay threshold to cut false duplicate flags, tightened detection logic, and added QA checks around large batches. Result was a **about 60% month over month reduction** with a clean downward trend after remediation, and a segment level breakdown the team used to build targeted training.

**The platform it became.** I centralized all reporting logic and historical data into a single database backed source of truth, expanding visibility beyond duplicates to all reviewed postings, small balance reviews, and team level workload metrics. Added weekly and monthly trend views, historical tracking, and a calendar heat map so leadership can spot which dates cluster the most duplicate volume. I also built a management review tab for filtering and investigating duplicate populations directly, a gap I identified and closed proactively rather than one that was requested.

I presented the findings to a cross functional audience of 100+ team members covering financial exposure, root causes, dashboards, and process changes. The work was later featured in an internal recognition program highlighting analyst contributions.

</details>

<details markdown="1">
<summary><b>Due Diligence initiative and automation</b></summary>

<br>

This initiative was self directed. I identified a recurring pattern of stalled, unresolved balances sitting on the active worklist during day to day operational work, and built a review process to work through them systematically.

The process included a repeatable review flow to flag and resolve aged worklist balances, a documented process map, and an automated reporting solution. Filters and payer classification logic went through several rounds of stakeholder feedback before landing.

It recovered a substantial balance population, moved to daily automated distribution with zero calculation errors during team review, and was adopted as an ongoing operational process rather than a one time effort.

The framework carried forward. In 2026 I built automated Medicaid, BCBS, and QMB due diligence reports on top of it, together supporting seven figures in substantiated write offs. Since launch the reports have picked up mass upload capability, upgraded visuals, and automated exception handling, and moved to a sustainable weekly distribution cadence.

</details>

<details markdown="1">
<summary><b>Automated refund accuracy reconciliation</b></summary>

<br>

Refunds were occasionally being mailed to outdated vendor addresses because manual matching could not keep pace with vendor file changes.

I built cross team reconciliation logic matching refund recipients against the current vendor list of record, first using address matching, then reengineered around a more reliable ID based match that improved accuracy and cut manual review. The process runs on automated daily distribution to AR teams, eliminating the manual pull, the review handoff and the associated risk of misdirected refunds.

</details>

---

## Reporting Frameworks

<details markdown="1">
<summary><b>Underperformers reporting suite</b></summary>

<br>

Leadership needed to see where operational performance was drifting early enough to act. I built the executive summary page for an all facility underperformers report, consolidating KPIs, root cause analysis, and facility trends with automated data refresh. After validation work resolved early reporting discrepancies, the report was delivered and went through several enhancement rounds covering calculation methodology and alignment with reporting standards before finalization.

In parallel I built the team level version: foundational report structure, KPI scorecards, a Cash to Net by facility view, an out of compliance tracker, and a responsible party analysis page. I then took ownership of scaling that structure across every team through an automated looping process.

</details>

<details markdown="1">
<summary><b>Automated credit balance reporting suite</b></summary>

<br>

A fully automated R and HTML reporting pipeline consolidating operational credit balance metrics: balance tier breakdowns, facility level analytics, responsible party insights, team workflows covering accounts, compliance, and aging, and aging buckets tied to operational status.

One click refresh, lower error risk, faster cadence, and a reusable framework I have built other reports on top of since.

</details>

<details markdown="1">
<summary><b>Medicaid AR analysis</b></summary>

<br>

Built to find where balance concentration, plan level delays, and operational risk were concentrated.

Findings: balances concentrated in a small number of high volume facility groups; a handful of payer plan codes accounting for a disproportionate share of impact; select segments seeing discharge to payment delays of well over a year; and payments concentrated within a specific high volume claim series.

The report gave the team targeted follow up insights, clear segmentation to guide operations, auto refresh capability, and plan level payment behavior visibility that did not exist before.

</details>

<details markdown="1">
<summary><b>Document processing audit and cleanup</b></summary>

<br>

Built and led an audit and tracking framework supporting a full cleanup of a document processing backlog, standardizing the review process, flagging processing errors, and capturing accounts needing further research or training. The tooling gave leadership visibility into team wide progress and supported onboarding as more team members joined the effort.

The initiative closed out a major document category entirely and drove the overall backlog down to roughly **15% of its original size**. I also built reporting to identify documents that failed to post due to missing or incomplete information, enabling targeted root cause follow up rather than blanket rework.

</details>

<details markdown="1">
<summary><b>Additional reports and leadership briefings</b></summary>

<br>

- **Medicaid performance dashboard.** Recurring automated operations dashboard consolidating key metrics into a single leadership facing view, with a supporting user guide. Refined across several review cycles based on direct executive feedback.
- **Vendor wind down reporting.** Cross functional dashboard tracking the wind down of a major vendor relationship, giving leadership visibility into balance movement. Presented to the executive team.
- **Workers' compensation aged inventory dashboard.** Jointly led an analytics package quantifying aged balances, activity gaps, and compliance issues across multiple states and facilities.
- **Variance and underperformer analysis.** Leadership facing summary covering variance to goal, collectible balances, and root cause analysis for underperforming segments.
- **State specific Medicaid write off automation.** Two automated reports identifying accounts eligible for adjustment under state specific billing rules, reducing manual research.
- **Payer specific due diligence extension.** Extended the framework to a major national payer's secondary account population, catching and fixing a data accuracy issue during the project, before final findings.
- **Automated enrollment tracking.** Replaced manual tracking with a scheduled, validated report supporting timely follow up on an enrollment transition process.
- **Placement holds audit.** Reconciled charge, receipt, adjustment, insurance, and patient balance data at the account level to validate accuracy and support downstream billing decisions.
- **Closed archive reconciliation report.** Built in DuckDB to catch accounts silently exiting active inventory without appearing on standard reconciliation files. This closed a previously unmonitored control gap.
- **Daily automated duplicate payment report.** Triggered by posting staff confirmation, giving leadership near real time visibility into credit balance posting accuracy.

</details>

---

## Standards, Documentation, and Mentorship

Contributions that extend beyond individual deliverables.

I authored the business process team report layout standard, a reusable template the team has adopted across analyst work, and created the document audit guidelines that serve as a reference for audit procedure consistency. I also produced a 15 document technical package covering the full automated reporting portfolio, establishing reproducibility and handoff standards for the function.

I onboarded and mentored an analytics intern on audit procedures, cash posting review, and account resolution.

**Speaking.** Delivered two back to back presentations to groups of 50+ team members covering analytical findings, operational exposure, and workflow recommendations, both including live dashboard walkthroughs and Q&A with managers and senior staff. Completed a Train the Trainer program and delivered a 30 minute workflow improvement presentation shared across leadership.

---

## Recognition

- Promoted to **Business Process Analyst III**, a role shaped in part around this body of work
- Trusted with nearly full ownership of enterprise bad debt reporting across all facilities
- Bad debt pilot report selected for presentation up the leadership chain
- Reporting format adopted organization wide
- Invited to present findings to leadership groups and a 100+ person cross functional audience
- Recognized for visual design, clarity, and legibility, with same day sign off on delivered work
- Claim to cash dashboard adopted by the director and AR teams within two weeks and presented at the quarterly town hall
- Daily cash posting review adopted by every central business office manager for their teams

---

## What This Work Demonstrates

| Strength | Evidence |
|:---|:---|
| **Automation mindset** | Pipelines that refresh themselves and distribute on a schedule |
| **Data storytelling** | KPI structures, summaries, and visuals leadership relies on |
| **Ownership** | Noticing problems and building the fix unasked, then being trusted with enterprise programs |
| **Collaboration** | Pulling AR, operations, vendor management, and IT into a shared view |
| **Measurable impact** | Cash accuracy, compliance visibility, refund routing accuracy, duplicate reduction |
| **Continuous improvement** | Substantial growth in R, DuckDB, and dashboard engineering over a short window |

<div align="center" markdown="1">

<a href="./"><img src="https://img.shields.io/badge/View_all_projects-1B365D?style=for-the-badge" alt="View all projects"></a>
<a href="./About.html"><img src="https://img.shields.io/badge/About_Me-1B365D?style=for-the-badge" alt="About"></a>

<sub>Employment work is described without proprietary figures, internal system names, or client identifying detail.<br>
Further detail is available on request.</sub>

</div>
