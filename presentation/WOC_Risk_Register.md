# WOC Risk Register: Capital Investment Dashboard and Request Workflow

**Team:** The Financers (Kolby Crawford, Henry Scott, Isaac Stalberger, Alaina Mears) · **Track E:** Financial Analytics & Decision Support
**Scope:** risks from putting WOC's capital investment data, the capital request workflow and AI-drafted investment summaries into one shared system.
**Ratings:** team assessments (High, Medium, Low). Controls are sized for a mid-sized company with limited IT staff.

| # | Risk, in business terms | Likelihood | Impact | Control for WOC | Owner | Lesson from our labs |
|---|---|---|---|---|---|---|
| 1 | Former seasonal employees keep access to financial data after they leave | High | High | Role-based logins (store managers see their store; Finance Director and executives see all). Access removed on an employee's last day through an offboarding checklist. Quarterly access review. | Operations Manager with IT | The WOC case notes dozens of former seasonal staff still have system access. |
| 2 | Stores enter wrong or inconsistent numbers, so the dashboard misleads decisions | High | High | Required fields and input validation on the request form. One ROI definition owned by the Finance Director. Monthly reconciliation of dashboard totals against accounting records. | Finance Director | Lab 3: a blank or $0 cost broke the ROI calculation. Lab 7: form validation stopped incomplete requests. |
| 3 | An AI-drafted investment summary misstates a request's figures or makes an unsupported claim | Medium | High | AI drafts only and never approves. A person checks every figure against the dashboard. Requests over $25,000, or where AI and dashboard figures differ, go to the Finance Director. Low-confidence AI output always goes to a person. | Finance Director | Lab 8: testing caught an unsupported claim, fixed with a new rule and a retest. Lab 10: the prototype was only 51% sure on one item. |
| 4 | Dashboard vendor outage, price increase or lock-in | Low | Medium | Choose a managed BI vendor with an uptime commitment. Export all data monthly in a standard format (CSV). Review the contract each year. | Finance Director | Lab 10: hybrid sourcing keeps core ownership in-house. |
| 5 | Managers see the request form as red tape and work around it | Medium | Medium | Keep the form under five minutes. Train each store in one session. Show that data-backed requests get faster answers. Pilot at one store first. | Executive Leadership | Lab 10: pilot one site with go/no-go KPIs before scaling. |

## Top three for the presentation
Risks 1, 2 and 3 appear on slide 10 of our presentation, along with risk 4. Risk 5 is the adoption challenge on the roadmap slide.
