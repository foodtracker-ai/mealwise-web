# mealwise.si

Marketing site for the Mealwise iPhone app (coming soon). One static page: `index.html` plus images in `img/`. No build step.

## Run locally

```bash
python3 -m http.server 4173
```

## Swap in real app screenshots

The phones show placeholder screens: `img/today.svg`, `img/scan.svg`, `img/suggest.svg`, `img/progress.svg`.
Drop real iPhone screenshots (1179×2556 or any 390:844 ratio PNG) into `img/` and change the matching `src` in `index.html`.

## When the app is live

Replace each `<span class="store">…</span>` in `index.html` with Apple's official "Download on the App Store" badge linking to the App Store listing.

## Deploy

Vercel serves the repo as-is; every push to `main` redeploys.
