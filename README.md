# Vital Path Deliveries — V2

A local-first, browser-based courier bid calculator, route-stacking evaluator, delivery log, and business dashboard.

## Run locally
1. Extract the ZIP.
2. Open `index.html` in a modern browser. For install/offline PWA behavior, serve the folder from a local or hosted HTTP server.
3. Use **Settings** to confirm the van's actual payload capacity from its certification label.
4. Export the delivery log CSV regularly.

## Publish to GitHub Pages (recommended branch workflow)
1. Open your repository `Massam24/promaster-bid-calculator`.
2. Create/switch to branch `v2-profitability`.
3. Upload the contents of this package (not the outer ZIP folder) to the repository root, or use Git:
   ```bash
   git checkout -b v2-profitability
   # copy these files into your repository root
   git add .
   git commit -m "Build V2 profitability-first courier calculator"
   git push -u origin v2-profitability
   ```
4. In GitHub, open **Settings → Pages**. Configure deployment from the `v2-profitability` branch and `/ (root)` for preview, or use Actions if the repository already has a Pages workflow.
5. Test the live preview and preserve V1. Merge the V2 branch into `main` only after validation.

## Included features
- Offer evaluation with ACCEPT / COUNTER / CAUTION / REJECT grading.
- Minimum bid based on modeled costs and all three user-defined profit floors.
- Loaded plus deadhead/reposition mileage.
- Route stacking incremental economics and feasibility checks.
- Completed delivery log, separate opportunity/cancelled statuses, CSV export.
- Dashboard with platform and weekly/monthly summaries.
- Editable operating assumptions saved in browser local storage.

## Initial settings
- $50 minimum net per working hour.
- $100 minimum net per delivery.
- $1.25 minimum net per total operating mile.
- $3.50/gal fuel; 17 MPG planning assumption.
- $0.12/mile maintenance reserve (editable planning allowance).
- $800/month insurance; $250/month oil changes; 4,000 monthly miles.
- $6,000 vehicle purchase price tracked for reference only. **No purchase-price recovery is included in costs or bids.**
- Weight tier and payload utilization surcharge rates default to $0 until calibrated.
- Payload field starts at 4,340 lb as a **placeholder only**. Verify the actual vehicle's certification/tire-and-loading label and replace it before relying on payload checks.

## Cost model and limitations
Fuel + maintenance reserve + per-mile allocation of monthly insurance and oil are modeled as operating cost. Enter tolls, parking and other direct job costs in the calculator/log. The model does not automatically include taxes, financing, depreciation, permits, cargo dimensions, axle-by-axle loading, repair overruns, or all contract-specific requirements. Verify actual times and constraints.

The score is a heuristic (net/mile 30 points, net/hour 25, job net 20, loaded-mile ratio 15, payload fit 10). It does not replace hard safety or contract checks. Payload at/over the configured limit, known delivery-window conflict, or known cargo/contract incompatibility triggers REJECT / DO NOT STACK.

## Data and future integrations
This build stores data in local browser storage on one device/browser profile. It does not sync across devices and does not connect directly to Roadie, Curri, FRAYT, Veho, GoShare, or OnWay APIs. CSV export is provided. Supabase or another backend can be added in a later iteration after schema and access rules are configured.

## V1 preservation
Keep this work on `v2-profitability` and leave the existing V1 `main` branch untouched until V2 has been tested and explicitly approved for merge.
