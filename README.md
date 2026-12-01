# LifePlan

A private, browser-based life and financial planning dashboard. Answer a short questionnaire and LifePlan builds a personalised year-by-year plan across Family, Home, Career and Financial Freedom, in today's money.

Live site: https://lifeplan1967.netlify.app

## Features
- Guided questionnaire that builds a personalised plan
- Dashboard covering cash flow, net worth, debts, pensions and ISAs
- Scenario comparison against a saved baseline
- Multiple property moves and extra income types
- Save in the browser, download/import an editable `.json` plan
- Annual results as CSV, print or save as PDF
- **Private share links**: copy a link that opens your exact plan on another device (see below)

## Privacy
Everything runs in the browser. There is no backend, no account and no database.

Share links store a compressed copy of the plan after the `#` in the URL. Browsers do not send that part of a link to the web server, so the plan is never uploaded. Anyone holding the link can see the plan, so only share it with people you trust. When a shared link is opened, LifePlan removes the plan from the address bar straight away.

## History
- Started as a personal spreadsheet.
- V1 to V41 built as a single HTML file with ChatGPT and deployed to Netlify by drag-and-drop.
- From V41 (Dec 2026), moved into GitHub and developed with Claude Code.

## Running locally
It is a single file. Open `index.html` in a browser, or serve the folder with any static server.
