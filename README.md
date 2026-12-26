# Vital Path Deliveries V2 — Short-Hop Update

This update extends the existing V2 application with short-hop exceptions, cluster evaluation, route-support / deadhead-avoidance reporting, and calendar-day profitability.

## Features
- Existing bid calculator and editable cost assumptions.
- Short-Hop / Route-Support classification. Under-$100 jobs can be deliberately evaluated as exceptions.
- Exception still requires positive modeled contribution and does not override payload or time-conflict hard stops.
- Cluster builder for 2–5 gigs with combined revenue, miles, time, weight, and direct costs.
- Deadhead avoided-cost indicator reported separately. It is not added to accounting net profit, avoiding double counting.
- Route stacking incremental economics.
- Delivery log with classification and status.
- Dashboard daily grouping by calendar date (midnight–midnight), plus platform, weekly and monthly summaries.
- CSV export and browser local storage.

## Initial assumptions
$50 minimum net/hour; $100 standard minimum net/delivery; $1.25 minimum net/total operating mile; $3.50/gallon; 17 MPG; $0.12/mile maintenance reserve; $800 monthly insurance; $250 monthly oil; 4,000 monthly miles. $6,000 vehicle purchase price tracked only; no purchase recovery is included. Weight surcharge rates start at $0.
The 4,340 lb payload field is a placeholder. Verify actual vehicle certification / tire-and-loading label and axle limits.

## Install / publish
1. Preserve the existing `v2-profitability` branch.
2. Create a new branch named `v2-short-hop` from `v2-profitability`.
3. Upload the CONTENTS of this package to the repository root, preserving the folder structure:
   - `index.html`
   - `css/styles.css`
   - `js/app.js`
   - `manifest.webmanifest`
   - `service-worker.js`
   - `README.md`
   - `icons/` if included
4. GitHub Pages normally publishes one configured branch per repository. To preview without changing the current live site, use a separate test repository or temporarily change Pages publishing source and then restore it. Branches remain preserved regardless.
5. Test the application before merging `v2-short-hop` into `v2-profitability`.

## Important calculation notes
- Daily reports group by the delivery date as entered, calendar day.
- Standard net = revenue minus modeled fuel, maintenance reserve, allocated insurance/oil, and entered direct costs.
- Avoided deadhead is an informational opportunity-cost indicator only; it is not added to reported net profit or daily revenue.
- Cluster results use combined elapsed time and total operating miles; do not double count miles/time across jobs.
- The score is heuristic and does not replace checking delivery windows, contracts, cargo dimensions, axle limits, insurance and safe loading.
- Local storage is browser/device-specific. Export CSV backups. No multi-device sync or direct platform API integration.
