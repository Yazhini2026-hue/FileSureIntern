TARANGINI PACKAGING PRIVATE LIMITED — DASHBOARD

Files:
- index.html: dashboard interface and JavaScript logic
- filings.json: supplied company dataset (kept as the data source)

Run:
1. Keep index.html and filings.json in the same folder.
2. Open a terminal in this folder.
3. Run: python -m http.server 8000
4. Open http://localhost:8000 in your browser.

A local server is needed because the page loads filings.json using fetch().
The dashboard uses HTML5, CSS3, Vanilla JavaScript and inline SVG.
Hover over or keyboard-focus a chart bar to see the exact amount or the 2020–21 missing-data explanation.

The Costs KPI is an estimate calculated as reported revenue minus reported profit; costs are not directly supplied in the JSON.
Director status is marked NeedsReview where current role confirmation is absent from the supplied data.
