# CoreFire · Tetrosyl PFE — Web App Review

**Package reviewed:** `CoreFire_Tetrosyl_Netlify_Deploy.zip`
**Reviewer:** Claude Code · **Date:** 2026-06-28
**Outcome:** All errors found and corrected → `CoreFire_Tetrosyl_Netlify_Deploy_FIXED.zip` (Netlify drag-and-drop ready)
**Status:** 6 errors actioned (3 stale-data + 3 reskin legibility). Component script syntax-checked; both dashboards smoke-tested.

---

## 1. Scope

All 37 files were reviewed:

| Area | Files |
|------|-------|
| Dashboards | `index.html` (canonical), `dashboard.html` (older copy) |
| Delivery portal | `Client Portal.dc.html` + `support.js` (Design-Component runtime) |
| Controls | `controls.html` |
| Proposals | `uploads/.../index.html` + 3 site proposals |
| Documents | `documents/index.html`, `documents/document.html` (signable engine) |
| Review reports | Bury / Newgate House / Rochdale `*_Review_Report.html` |
| Config | `netlify.toml`, `_redirects` |
| Assets / data | logos, `.xlsx` registers & reviews, site-pack ZIPs |

---

## 2. Errors found & fixed

The estate was re-costed at some point (**Bury 226→246**, **Newgate House 110→134**; portfolio **511→555 appliances**, **£58.7k→£63.0k**), but three places still carried the old figures.

### 2.1 — `Client Portal.dc.html` · stale 5-yr total `[FIXED]`
- **Was:** KPI strip hardcoded `£58,684` (old portfolio total).
- **Should be:** the portal's own site data sums to **£63,035.61** (matches the Proposals page).
- **Fix:** `£58,684` → `£63,035`. The appliance-count KPI beside it is computed live, so it was already correct (555).

### 2.2 — `dashboard.html` · orphaned page on the old dataset `[FIXED]`
- **Was:** a superseded copy of the dashboard still on the **entire** old dataset — 511 appliances, £58.7k, old per-site units/costs/mix. Nothing links to it and `/dashboard` already routes to `index.html`, but it would still serve wrong numbers at `dashboard.html` if deployed.
- **Fix:** updated hero text, KPIs, the "555 appliances, mapped" heading and the `SITES` data array to match canonical `index.html`. Cumulative spend now reconciles to **£63,035.61** (£63.0k).

### 2.3 — `controls.html` · missing nav link `[FIXED]`
- **Was:** nav lacked the "Proposals ↗" link present on every other page.
- **Fix:** added it for consistency.

### 2.4 — `Client Portal.dc.html` · invisible button/tab labels `[FIXED]`
- **Was:** the monochrome reskin changed the accent from red → near-white (`#e9e9e9`) but left JS-generated buttons on **white text** — so primary CTAs ("Execute agreement", "Go to Works Delivery", "Open signable RAMS", "Download complete site pack"), the active tab label, and the locked-notice button rendered white-on-near-white (effectively invisible). The `nord-skin` override only patches class-based elements, not these inline/React ones.
- **Fix:** set those four spots' text to `#111` (dark), matching the dark-on-light convention used by the template-level buttons.

### 2.5 — `Client Portal.dc.html` · invisible printed certificate headings `[FIXED]`
- **Was:** `printDoc()` (Handover / O&M / Completion / Acceptance printouts) styled `<h2>` headings `#e9e9e9` — near-white on white paper.
- **Fix:** headings + underline set to `#111` so printed certificates are legible.

### 2.6 — `dashboard.html` · off-theme stray red `[FIXED]`
- **Was:** the "Approved & signed" KPI used a leftover red gradient (`#ff5a5a`) and the text-selection colour was white-on-light — both missed by the monochrome reskin.
- **Fix:** KPI gradient aligned to `index.html`'s greyscale; selection set to dark-on-light.

---

## 3. Verified correct (no change needed)

- **Proposals index** — 555 appliances, **£63,035.61** combined 5-yr; per-site Year-1 + 4×annual maths checks out for all three sites.
- **Site proposals** (Bury/Newgate/Rochdale) — headline figures and 5-yr totals internally consistent.
- **Bury review report** — equipment lines sum to the stated totals (£15,819.70 supply, £28,019.70 5-yr).
- **Documents engine & bundler** — signable doc flow and ZIP packaging logic sound.
- **`netlify.toml` / `_redirects`** — valid; `publish = "."`, no build step; pretty-URL aliases resolve.
- **Smoke test** — both dashboards render with **555 / £63.0k** and no script errors from the edits.

---

## 4. Notes (by design — not errors)

- **Backend:** live status, resets and the "Download complete site pack" bundler talk to a Supabase project (`corefire-portal`) and only activate over http(s). Over `file://` the pages fall back to built-in static data (the **● static** badge). This is intended.
- **Supabase key:** the embedded value is a *publishable* (anon) key — safe to ship client-side; row-level security governs access.
- **CDNs:** Three.js, D3 and Supabase load from CDNs, so the visualisations need an internet connection. The pages degrade gracefully if a CDN is unavailable.
- **`dashboard.html` vs `index.html`:** retained as a separate (emoji-styled) page rather than deleted — now shows correct data. Consider removing it later, since only `index.html` is linked.

---

## 5. Deliverable

`CoreFire_Tetrosyl_Netlify_Deploy_FIXED.zip`
- 37/37 files (full parity — nothing dropped or added)
- Root-relative layout matching `publish = "."`
- Drag-and-drop into Netlify → deploys with no build step
