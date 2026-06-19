# NORD × Phoenix — Fire-Safety E-Commerce Platform + Operator Console

A self-contained, **static** multi-page platform: a storefront plus a full **NORD IMS / OMS**
operator console. No build step, no framework runtime — pure HTML/CSS/JS that runs anywhere.

## Deploy to Netlify (testing)
1. **Drag-and-drop:** zip-free — drop this whole folder onto https://app.netlify.com/drop.
2. **Or via Git:** connect the repo; build command = *(empty)*, publish directory = `.`.

Config lives in `netlify.toml` (publish `.`, security headers, caching, `/admin` redirect, `404.html`).
Vercel works too (`vercel.json`). Open via the deployed URL (not `file://`) so shared-origin
localStorage state works across pages.

## Demo sign-ins
**Storefront accounts** (user icon → account): browse as guest, or
- `customer@nordfire.co.uk / customer` — Registered (list pricing)
- `client@harbourfm.co.uk / client` — Client account (T2)
- `trade@bromleyfire.co.uk / trade` — Trade account (T3 + Net-30)

**Operator console** (`/admin/`, gated):
- `admin@nordfire.co.uk / admin` — Administrator
- `manager@nordfire.co.uk / manager` — Manager

## Structure
```
/                       storefront homepage (cinematic video hero)
  products.html         browse + filters          cart.html / checkout.html
  product.html?sku=…    product detail            account.html   sign-in / dashboard
  order-tracking.html   live tracking             wishlist.html / invoice.html
  /admin/               operator console (IMS / OMS) — 15-item sidebar, auth-gated
    index.html          operations dashboard      inventory.html   stock by territory
    orders.html         OMS: queues, bulk dispatch, KPIs
    order-details.html  full order processing · 3PL/courier rate-shop · tracking · RMA · carrier API
    listing-library.html   Listing Library (unified PIM): catalogue + variants/media/AI-SEO/enrich/bulk/validation/export
    storefront-studio.html full visual editor: sections, copy, media (crop/scale/bg-remove/watermark), theme
    media-library.html · analytics.html · oms-analytics.html · audit-log.html
    import-export.html · settings.html · users.html · customers.html · quotes.html
  /netlify/functions/  serverless stubs: scrape · enrich · shopify-push · export
  /assets/
    nord.css            design system (Phoenix-light + NORD ember)
    nord.js             shared chrome + cart/wishlist/auth/state
    data.js             merged catalogue (NORD-Commerce + TG range) + admin datasets
    hub-core/ext/more.js  Product Upload Hub engine + modules
    oms.js              order management engine (workflow, logistics, RMA, API sim)
    studio.js + media-editor.js   storefront studio + canvas media editor
    media/hero.mp4      hero video (PLACEHOLDER — swap for on-brand footage)
```

## Notes for testing
- **Working demo data, client-side only.** Edits (catalogue, orders, studio, accounts) persist in the
  browser's localStorage. AI generation, web-scraping, carrier/Shopify APIs are realistic **simulations** —
  production needs a backend. Reset buttons exist in the relevant tools.
- **Product photos** load from an external CDN (tgproducts.co.uk); fire-detection items render branded
  SVG tiles. Everything else is self-contained.
- `assets/media/hero.mp4` is **placeholder footage** — drop your clip there + a `hero-poster.png`.

## Run locally
```bash
python3 -m http.server 8000     # http://localhost:8000  (console → /admin/)
```
