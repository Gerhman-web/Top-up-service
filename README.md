# NEXORA — Gaming Top-Up Marketplace UI

## Run locally
This is a static front-end build. Open `index.html` in a browser, or run a local server:

```bash
python -m http.server 8000
```

Then open http://localhost:8000

## Important: live top-up limitation
The website includes a 120-entry game discovery catalog and a responsive interface. It does NOT yet have a real top-up provider connected. Therefore it intentionally does not invent package prices or claim that orders are completed.

To activate real products and prices, obtain authorized API credentials and documentation from a top-up provider. Then implement the provider adapter, server-side catalog synchronization, checkout/payment verification, and secure webhook handling. Never place provider secrets in browser JavaScript.

## Artwork
Game artwork is loaded from external image hosts (Steam CDN / Wikimedia / Unsplash fallback). An internet connection is required for remote images. Image rights and availability should be verified before commercial launch.

## Production
This ZIP is a polished front-end starter, not a production payment system. It has no customer database, authentication backend, payment processing, or live order fulfillment.
