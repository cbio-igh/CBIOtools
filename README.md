# CBIO+ Tools

Planning tools for projects that use the Census-Based, Impact-Oriented approach with Care Groups (CBIO+).

## Tools

- **CBIO+ Project Budget Calculator** (`budget-calculator/index.html`). A single-file browser tool that drafts a budget for a maternal and child health / nutrition project or a cardiometabolic (hypertension) project. Inputs are the catchment population, staffing ratios, the interventions switched on, and unit costs. It shows the budget by category, by funder (implementing organization and IGHA, with in-kind support as a memo) and by year, gives unit costs and a planning-level impact estimate. "Save this page" downloads a copy that reopens with the figures already set.

  **Download Excel budget** produces a workbook with two sheets. The Budget sheet gives the date it was made, then lists the main parameters (population, staffing ratios, project length, contingency / FOREX rate, exchange rate; the list differs for the two project types), then the budget by cost category with a subtotal for each, a contingency / FOREX reserve row, the total, and the total in local currency. Inputs are in blue. Quantities and costs are formulas, so the budget recalculates when an input is changed in Excel. The Settings sheet records every setting chosen in the tool.

  Maternal and child health budgets (December 2026) also have lines for portable routers and data bundles for syncing tablets, database hosting, a laptop for the data administrator, and height / length boards (zero until a number is entered; the anthropometry kit is now scale and MUAC tapes only). Community mapping guides have their own unit cost, so that they and household-numbering paint can be set to zero when the census is recorded on a digital map with GPS.

  The cardiometabolic defaults (updated 25 December 2026) follow the planned hypertension and diabetes demonstration in Accra, Ghana: 4,550 people over 18 months, 48 Leader Neighbors, 7 Leader Neighbor Trainers and 2 Promoters (CHOs). Its prices come from the draft Ghana budget of 24 November 2026. **They are placeholders. Prices differ between settings and change from year to year, so replace them with local prices.** Three figures are not taken directly from that budget: routers and data bundles are example prices; the Trainer kit is the budget price less $87 for a cheap used bicycle; and the Survey supervisor is paid the enumerator rate plus 20 percent.

  For this project type the budget also has a Leader Neighbor stipend with a lower rate for the last months, a transport allowance for Trainers, blood sugar testing with repeat and laboratory tests, and a census and surveys section in which enumerator pairs are paid for each 3-hour shift. The contingency / FOREX reserve applies to the implementing organization's lines only. The Meaningful app licence row is kept in both project types and starts at zero users.

- **Sample budgets** (`budget-calculator/samples/`). Saved copies of the calculator filled in for two example 24-month maternal and child health projects in Kenya, each with its Excel workbook: `sample-mch-2400hh-104k` (2,400 households, about $104,000) and `sample-mch-1200hh-50k` (1,200 households, within $50,000). They match the example work plans kept with the CBIO+ MCH Register. A saved copy holds the calculator as it was on the day it was saved, so re-save the samples after changing the calculator.

## Using the tools

Each tool is one HTML file with no installation. Open it in a browser, or use the web address once GitHub Pages is turned on for this repository (Settings, Pages, deploy from the `main` branch, root folder):

- https://cbio-igh.github.io/CBIOtools/
- https://cbio-igh.github.io/CBIOtools/budget-calculator/

The calculator loads its fonts from Google Fonts when online and falls back to system fonts offline. All calculation runs in the browser; nothing is sent to a server.

## Notes

The calculator's figures are planning-level approximations. Verify local wages, ratios and prices before submitting a budget.
