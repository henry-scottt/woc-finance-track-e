# woc-finance-track-e
Location-specific ROI dashboard for Wasatch Outdoor Co. capital investment decisions — IS Finance track project.
# WOC Capital Planning Decision Support System
**KPMG-Sponsored IS Consulting Challenge · IS 3060 · Team: The Financers · Track E: Financial Analytics & Decision Support**

Repository: https://github.com/henry-scottt/woc-finance-track-e

| Team Member | Role |
|---|---|
| Kolby Crawford | Project Lead |
| Henry Scott | Solution Designer |
| Isaac Stalberger | Presentation Lead |
| Alaina Mears | Data Analyst |

## Problem Statement
Wasatch Outfitters Collective (WOC) invested about $11.0M in 400 capital assets across its Downtown SLC, Sandy, and Park City stores in 2025. Purchases were approved on managerial intuition and tracked in disconnected spreadsheets. Year to date, the portfolio shows a net loss of about $693K (−6.3% ROI), and 57% of investments have a negative ROI. With a fourth location planned, WOC needs a consistent, data-driven way to evaluate capital investments by location.

## Consulting Question
How should WOC use financial data and decision support systems to evaluate capital investments and improve location-specific investment decisions?

## Key Finding
Asset performance depends on location. High-end skis average +75.2% ROI in Park City but −33.2% Downtown; e-bikes average +35.9% Downtown but lose money in Park City and Sandy. Company-wide rules would lead to poor decisions, so WOC needs store-level decision support.

## Recommendation
WOC should build a standardized, store-level ROI dashboard and capital request workflow before it opens a fourth store:
1. **Standardize** one ROI method and capture missing data (utilization, useful life, multi-year results).
2. **Decide by store** using a capital request workflow and an executive dashboard that benchmarks each request against that asset's results at that location.
3. **Plan with evidence** by using comparable-store data to choose the fourth location's asset mix.

## Repository Structure
| Folder | Milestone | Course Lab | Artifacts |
|---|---|---|---|
| `/milestone-01` | Financial Performance Analysis | Lab 2: Tableau Data Visualization | `Tableau_Workbook_Lab_2_Part_2.twb`, dashboard screenshots, reflection, `woc_track_e_finance.csv` |
| `/milestone-02` | Decision Support & Business Analysis | Lab 6: Gemini Business Collaboration | Lab 6 team report (decision support method, AI validation table, risk matrix) |
| `/milestone-03` | Executive Decision Dashboard Prototype | Lab 3: Thunkable Mobile App | WOC Capital Investment ROI Calculator link, screenshots, consulting memo |
| `/milestone-04` | Cloud Analytics Evaluation | Lab 5: Google Cloud Compute Engine | Business reflection, Compute Engine and NGINX screenshots |
| `/milestone-05` | AI-Assisted Dashboard Prototype | Lab 7: Building a Web Page with ChatGPT | `index_v1.html`, `index_v2.html`, `index_v3.html`, Lab 7 report |
| `/milestone-06` | Financial Governance & Implementation | Lab 11: Enterprise Implementation and Change Management | [Add after Lab 11 is completed] |
| `/final-presentation` | Executive Consulting Presentation | — | Final slide deck (PDF or PPTX export) |

## Artifact Descriptions
**Milestone 1: Financial Performance Analysis.** Tableau dashboard built on the WOC dataset with three views: Average ROI by Asset Type and Location, Initial Cost vs. Net Profit by Asset Type, and Total Revenue vs. Total Maintenance Cost by Location. Identified that Park City is the only store with positive net profit and that the same asset type performs very differently by store. Also identified data gaps: figures are year-to-date only, and the dataset has no utilization or useful-life fields.

**Milestone 2: Decision Support & Business Analysis.** Team business analysis applying business intelligence and decision support methods (market research, competitor analysis, process mapping, risk matrix, and a conditional recommendation) with AI assistance. The case was an e-bike import business; its decision support method and AI validation findings (2 of 5 AI claims fully verified) inform the WOC capital planning process and responsible AI rules.

**Milestone 3: Executive Decision Dashboard Prototype.** Thunkable mobile app that lets a store manager enter an asset name, initial cost, and expected annual revenue to receive a standardized ROI percentage. Planned improvements: maintenance cost input, store benchmarks, and input validation.

**Milestone 4: Cloud Analytics Evaluation.** Deployed two e2-medium VMs and an NGINX web server on Google Cloud Compute Engine. Evaluated cost, performance, and scalability tradeoffs, recommending autoscaling for growth, a U.S. region near Utah, and managed services given WOC's limited IT staff.

**Milestone 5: AI-Assisted Dashboard Prototype.** Three iterations of a ChatGPT-assisted web application (as-is, improved, innovative) for a university advising process, featuring a validated request form, a shared staff dashboard, and a four-stage status tracker. The design pattern maps to a WOC capital request workflow: Submitted → Reviewed → Approved → Tracked.

**Milestone 6: Financial Governance & Implementation.** [Add after Lab 11: implementation roadmap, governance roles, reporting standards, training, and change management plan.]

## Note on the Project Plan
Our original proposal planned a database schema, Wix prototype, and backend prototype. Over the semester, our work followed the Track E milestone sequence defined by the course (Labs 2, 6, 3, 5, 7, and 11), and the folders above reflect the artifacts we actually produced.

## Data Source
`woc_track_e_finance.csv`: 400 capital investment records (Jan–Dec 2025) with location, asset type, initial cost, year-to-date revenue and maintenance cost, net profit, and ROI.
