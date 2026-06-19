# NORDFIRE — GitHub → Netlify continuous deploy

This folder is a complete, static site root (publish `.`). Once it's on GitHub and
linked to Netlify, **every `git push` auto-builds and deploys**. No build step.

## 1. Push this folder to GitHub

From inside this folder:

```bash
git init
git add -A
git commit -m "NORDFIRE platform — production build"
git branch -M main

# Target the existing repo:
git remote add origin https://github.com/Rallyeryan/nord-fire-store-designv1.git
git push -u origin main --force   # --force only if overwriting an old commit
```

> Prefer a brand-new repo? `gh repo create nord-fire-store --private --source=. --push`

## 2. Link the repo to Netlify (one-time, browser only)

Netlify → **Add new site → Import an existing project → GitHub** → authorise →
pick `nord-fire-store-designv1`. Confirm the build settings (already in `netlify.toml`):

- **Build command:** *(empty)*
- **Publish directory:** `.`
- **Functions directory:** `netlify/functions`

Click **Deploy**. Netlify bundles the functions with esbuild and publishes.

## 3. (Optional) Function secrets

The four serverless functions (`scrape`, `enrich`, `shopify-push`, `export`) run as
self-contained demo stubs with no secrets. For live behaviour, set these in
Netlify → Site configuration → Environment variables:

```
PROXY_URL · PROXY_TOKEN · ENRICH_API_KEY ·
SHOPIFY_STORE · SHOPIFY_TOKEN · SHOPIFY_API_VERSION
```

## 4. Done

Push to `main` → Netlify auto-builds and deploys. Demo sign-ins:

- Storefront: `customer@nordfire.co.uk / customer` · `trade@bromleyfire.co.uk / trade`
- Operator console (`/admin/`): `admin@nordfire.co.uk / admin` · `manager@nordfire.co.uk / manager`

> The GitHub→Netlify link in step 2 requires a browser OAuth authorisation that only
> you can perform — everything else is ready to push as-is.
