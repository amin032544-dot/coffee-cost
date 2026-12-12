# Coffee Cost – PWA prototype

## Included
- Thai-language coffee bean cost calculator
- Yield (whole cups), leftover grams, and cost per cup
- Demo bean shop catalog; selecting a bean fills the calculator
- Gross profit planner using bean cost plus other per-cup costs
- PWA manifest, service worker, and app icons

## Run locally
Because service workers require HTTPS or localhost, run a local server:
`python -m http.server 8000`
Then open `http://localhost:8000/coffee_cost_app/` if serving the parent folder, or open the folder as the server root.

## Install on a phone
1. Upload the contents of this folder to a website with HTTPS.
2. Open the HTTPS URL in Safari (iPhone) or Chrome (Android).
3. iPhone: Share → Add to Home Screen. Android: browser menu → Install app / Add to Home screen.

## Before real sales
Replace the demo products and prices in `index.html`. Real checkout, payment gateway, order notifications, inventory sync, customer accounts, and admin dashboard are not connected in this prototype.
