# WOC Capital Planning Decision Support System
**KPMG-Sponsored IS Consulting Challenge · IS 3060 · Team: The Financers · Track E: Financial Analytics & Decision Support**

| Team Member | Role |
|---|---|
| Kolby Crawford | Project Lead |
| Henry Scott | Solution Designer |
| Isaac Stalberger | Presentation Lead |
| Alaina Mears | Data Analyst |

## Problem Statement
Wasatch Outfitters Collective (WOC) invested about $11.0M in 400 capital assets across its Downtown SLC, Sandy and Park City stores in 2025. Purchases were approved on managerial intuition and tracked in separate spreadsheets. Year to date, the portfolio shows a net loss of about $693K (−6.3% ROI), and 57% of investments have a negative ROI. With a fourth location planned, WOC needs a consistent, data-driven way to evaluate capital investments by location.

## Consulting Question
How should WOC use financial data and decision support systems to evaluate capital investments and improve location-specific investment decisions?

## Key Finding
Asset performance depends on location. High-end skis average +75.2% ROI in Park City but −33.2% Downtown; e-bikes average +35.9% Downtown but lose money in Park City and Sandy. A company-wide rule would lead to poor decisions, so WOC needs store-level decision support.

## Recommendation
WOC should build a standardized, store-level ROI dashboard and capital request workflow, and pilot it before opening a fourth store:
1. **Standardize** one ROI method and capture missing data (utilization, useful life, multi-year results).
2. **Decide by store** by checking every request against that asset's results at that store.
3. **Pilot, then scale:** prove it at Sandy first and keep a person in charge of every approval.

## Repository Structure
| Folder | Course Lab | What's inside | How it supports the WOC recommendation |
|---|---|---|---|
| `/lab-02-tableau` | Lab 2: Tableau Data Visualization | `Tableau_Avg_ROI_by_Asset_and_Location.png` (screenshot), `WOC_Tableau_Dashboard.twb`, `woc_track_e_finance.csv` | Analysis of all 400 WOC investments: ROI by asset type and location, cost vs. net profit, revenue vs. maintenance by location |
| `/lab-03-thunkable` | Lab 3: Thunkable Mobile App | `Lab3_WOC_ROI_Calculator.pdf` | Mobile ROI calculator for WOC store managers, with reflection and consulting memo |
| `/lab-07-web-prototype` | Lab 7: Building a Web Page with ChatGPT | `advising-site/` (Lab 7 site, three versions, report); `woc-dashboard/` (WOC prototype and prompt log) | AI-built web prototype: request form, validation, tracker and dashboard, applied to WOC capital requests |
| `/lab-08-ai-assistant` | Lab 8: AI Social Media Assistant | `Lab8_AI_Social_Media_Assistant.pdf` | AI assistant design with human review and a tested failure case, applied to AI-drafted investment summaries |
| `/lab-10-ai-proposal` | Lab 10: AI Executive Proposal | `Lab10_AI_Executive_Proposal.pdf` | AI proof of concept, pilot plan, sourcing and governance, applied to WOC's rollout and oversight rules |
| `/presentation` | Final presentation | `WOC_Track_E_Presentation.pptx` and `.pdf`, `Presentation_Script.pdf`, `WOC_Risk_Register.md` | Executive consulting presentation and the risk register behind its governance slide |

## Artifact Descriptions
**Lab 2: Tableau dashboard (WOC data).** Tableau workbook built on the WOC dataset with three views: Average ROI by Asset Type and Location, Initial Cost vs. Net Profit by Asset Type, and Total Revenue vs. Total Maintenance Cost by Location. It showed that Park City is the only store with positive net profit and that the same asset performs very differently by store. It also exposed data gaps: figures are year to date only, and there are no utilization or useful-life fields.

**Lab 3: Thunkable ROI calculator (WOC).** A mobile app where a store manager enters an asset name, initial cost and expected annual revenue and gets a standardized ROI percentage. Testing showed that a blank or $0 cost broke the calculation and that leaving out maintenance overstates ROI; both are fixed in the Lab 7 WOC prototype.

**Lab 7: AI-built web prototype.** In Lab 7 we used ChatGPT to build three versions of a request site for another client, a university advising office (`advising-site/`), adding a validated request form, a status tracker and a staff dashboard. We then applied the same pattern, using AI-assisted coding, to build a WOC capital investment dashboard (`woc-dashboard/`). Open `woc_dashboard_v2.html` in any browser; no setup needed. It shows portfolio KPIs, ROI by asset type and store, and a searchable table of all 400 investments, and it evaluates a new capital request against that asset's history at that store, applies a $25,000 Finance Director review threshold, and returns a verdict. `PROMPT_LOG.md` documents the prompts, iterations and tests.

**Lab 8: AI assistant with human review.** An AI assistant built for another client (Patagonia) that drafts posts from structured inputs and a knowledge base, with a person approving every draft. Testing caught an unsupported claim, which we fixed with a new rule and a retest. For WOC, the same design lets AI draft investment summaries while the Finance Director checks every figure.

**Lab 10: AI executive proposal.** An AI proof of concept for another client (Decathlon) built in Google Teachable Machine: 93% validation accuracy, but only 51% confidence on one item. The proposal covers a pilot plan with go/no-go KPIs, hybrid sourcing and governance. For WOC, it shapes our rollout (pilot at one store first) and our rule that low-confidence or high-value cases go to a person.

**Presentation, script and risk register.** A 12-slide, roughly 10-minute executive presentation with screenshots from each lab, split evenly across our four presenters (Kolby slides 1–3, Alaina 4–6, Henry 7–9, Isaac 10–12); the speaking script; and a five-risk register (likelihood, impact, control, owner) behind the governance slide.

## Data Source
`woc_track_e_finance.csv`: 400 capital investment records (Jan–Dec 2025) with location, asset type, initial cost, year-to-date revenue and maintenance cost, net profit and ROI.
