# WOC Capital Investment Dashboard (Lab 7 applied to WOC): Prompt Log

**Team:** The Financers (Kolby Crawford, Henry Scott, Isaac Stalberger, Alaina Mears) · **Track:** E, Financial Analytics & Decision Support
**AI tool:** Claude (Anthropic), used with the instructor's permission for AI-assisted ("vibe-coded") development
**Date built:** November 18, 2026
**Files:** `woc_dashboard_v1.html`, `woc_dashboard_v2.html` (final), in this folder

## What the prototype does
A single-page web app that loads all 400 WOC capital investments (`woc_track_e_finance.csv`) and gives managers three views:

1. **Portfolio overview:** KPIs (total invested, net profit, portfolio ROI, share of investments losing money), a heatmap of average ROI by asset type and store, and average ROI by store. Filters by store and asset type. Clicking a heatmap cell opens those investments.
2. **All investments:** a searchable, sortable, filterable table of every investment, with a "losing money only" filter.
3. **Evaluate a capital request (added in v2):** a store manager enters a proposed purchase. The tool calculates first-year ROI, compares it with the same asset's history at the same store, flags optimistic estimates, suggests the best-performing store for that asset, applies a $25,000 Finance Director review threshold, and returns one of three verdicts: *Supported by store data*, *Needs Finance Director review*, or *Evidence does not support this request*.

## Which part of the WOC solution it supports
It is a working version of the dashboard and capital request workflow in our recommendation. It closes two gaps from our current-state process map:
- **No store benchmark:** every request is now compared with that asset's results at that store.
- **No shared view of results:** executives, the Finance Director and store managers see the same numbers.

It also supports planning the fourth store, because the evaluator ranks every store for each asset type.

## Prompts and iterations

### Prompt 1 (team request)
> Build a working prototype for our WOC Track E project: an AI-assisted proof of concept demonstrating one feature of the executive dashboard (asset comparisons, investment summaries, or financial performance visualization), using the woc_track_e_finance.csv dataset. It needs to be connected to our WOC recommendation, work in a browser, and live in our GitHub repository.

### Design decisions made from Prompt 1
- One HTML file with the dataset embedded and no external libraries, so it opens from GitHub or a laptop with no setup or internet connection.
- Use the dataset's own ROI definition: (revenue − maintenance − cost) ÷ cost.
- Use the same colors as our deck: blue for positive ROI, orange for negative. (Blue/orange instead of green/red so the chart stays readable for color-blind viewers.)
- Show the data limitations on the page (year-to-date figures, no utilization or useful-life fields), matching slide 5 of our deck.

### Iteration 1 → `woc_dashboard_v1.html`
Built the **Portfolio overview** and **All investments** views. Checked the output against our Tableau analysis: $11.0M invested, −$693K net profit, −6.3% portfolio ROI, 57% of investments losing money, and the same ROI-by-store-and-asset grid as our Tableau view (for example, skis +75.2% in Park City, −33.2% Downtown).

**What v1 was missing:** it showed what *had* happened, but did not help anyone make the *next* decision. A store manager still had no way to test a new purchase before pitching it, which is the "no standard ROI estimate" and "no store benchmark" gap in our process map.

### Prompt 2 (iteration request)
> Add a capital request evaluator. A store manager enters a request name, store, asset type, cost, expected revenue and expected maintenance. Validate the inputs, including blocking a $0 cost (the divide-by-zero bug from our Lab 3 Thunkable app). Calculate first-year ROI, compare it with that asset's history at that store (average, typical range, share that lost money), flag estimates that are unusually optimistic, show which store performs best for that asset, send anything over $25,000 to the Finance Director, and give a clear verdict. Make it obvious that the tool supports the decision and a person makes it.

### Iteration 2 → `woc_dashboard_v2.html` (final)
Added the **Evaluate a capital request** view. The input validation fixes the problem identified in our Lab 3 reflection, where a blank or zero cost produced an error.

### Testing
Tested in a browser (desktop and phone width) with these cases:

| Test | Input | Result |
|---|---|---|
| Blank form | Submit with no values | Error messages on each missing field; no calculation |
| Optimistic request at a weak store | E-Bikes at Sandy, $30,000 cost, $42,000 revenue, $3,000 maintenance | *Needs Finance Director review*: estimate +30.0% vs. Sandy's e-bike average −19.5%; 67% of past Sandy e-bike purchases lost money; suggests Downtown SLC (+35.9%); over $25,000 threshold |
| Reasonable request at a strong store | E-Bikes at Downtown SLC, $20,000 cost, $26,000 revenue, $2,000 maintenance | *Supported by store data* |
| Losing request | Store Remodel at Park City, $20,000 cost, $15,000 revenue, $2,000 maintenance | *Evidence does not support this request* |
| Heatmap click | Click "High-End Skis / Park City" | Opens the 34 matching investments |

## Limitations and next steps
- Results use 2025 year-to-date data only. With multi-year data, the evaluator could forecast lifetime ROI and payback period.
- Benchmarks for some store and asset pairs rest on 23 to 41 past purchases, so a few outliers can move the averages.
- A production version would load live data from the managed BI platform recommended in our platform evaluation, require a login by role, and save each request's status (Submitted → Reviewed → Approved → Tracked).

## Human review
The team reviewed the prototype's numbers against our Lab 2 Tableau analysis and tested each feature before committing. Consistent with our responsible AI rules (slide 9), the AI built the tool, and the team verified the results.
