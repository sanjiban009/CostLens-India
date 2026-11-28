# CostLens India | Manufacturing Cost Intelligence

An offline cost optimisation dashboard for a fictional Indian footwear manufacturer in Howrah, Kanpur and Hosur. The demo shows FY 2026–27 through October 2026 and comparable months from FY 2025–26, using ₹ lakh and ₹ crore.

![CostLens executive overview](screenshots/01-executive-overview.png)

## Open locally

1. Extract the full ZIP.
2. Open **index.html** in a browser. Keep the **data** folder beside it.
3. Set the period, plant, category and savings scenario. Use the management brief, monthly chart and budget bridge to identify cost pressure.
4. Select a cell in the plant × category matrix to drill into that slice. Use **Reset filters** to return to the company view.
5. Review the savings register for the action, owner, expected impact and verification evidence. Changes to initiative status are stored by the browser when local storage is available. **Export action plan CSV** uses the current register filters.

## Project files

| File or folder | Contents |
| --- | --- |
| [index.html](index.html) | Dashboard interface, calculations, filters, and CSV export |
| [data/source-data.js](data/source-data.js) | Data records loaded by the offline dashboard |
| [data/CostLens_India_Dataset.xlsx](data/CostLens_India_Dataset.xlsx) | Excel source workbook with 252 cost records, nine initiatives and three savings scenarios |
| [data/monthly-cost-ledger.csv](data/monthly-cost-ledger.csv) | Plant, period and cost-category budget and actuals |
| [data/savings-initiatives.csv](data/savings-initiatives.csv) | Initiative assumptions, owners and next actions |
| [data/scenario-assumptions.csv](data/scenario-assumptions.csv) | Capture assumptions for all three scenarios |
| [docs/data-dictionary.md](docs/data-dictionary.md) | Row definitions, units, scope and modelling formulas |
| [screenshots](screenshots/) | Five browser captures showing the overview, monthly spend, diagnostics, register and mobile layout |

The data is synthetic. Editing the Excel or CSV copies does not refresh the dashboard. To customise the demo, edit the browser source records in **data/source-data.js** and update the accompanying workbook and CSV copies as needed.

## Publish on GitHub Pages

Upload the extracted folder contents, preserving subfolders, to the root of your repository. Open **Settings → Pages**, choose **Deploy from a branch**, and select the branch containing **index.html** with **/ (root)**. Open the URL shown there after deployment.
