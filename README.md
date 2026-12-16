# Vianjali — Lifestyle • Wellness • Home

Official website of **Vianjali Lifestyle Co.** — floral scented candles, home
decor & wellness essentials. Cash on Delivery available across India.

- Instagram: [@vianjali_co](https://www.instagram.com/vianjali_co/)
- Phone / WhatsApp: 7808816874
- Live site (once Pages is enabled): https://vivekkumardev31-design.github.io/vianjali/

## What is in this repo?

| File | Purpose |
| --- | --- |
| `index.html` | Full static site: hero, 15 products, category filters, client-side cart, COD checkout form, SEO meta + JSON-LD |
| `assets/logo.png` | Vianjali sage/gold logo (used in header, hero and footer) |
| `sitemap.xml` | Sitemap for Google Search Console |
| `robots.txt` | Allows all crawling, points to the sitemap |

## Notes

- **Static site:** the cart works in the visitor's browser (localStorage) and
  the COD form shows an order confirmation, but orders are **not saved on a
  server**. The page tells customers to confirm on WhatsApp/call 7808816874
  or DM @vianjali_co.
- **Glow rule:** candle glow comes only from the flame point at the wick —
  soft, natural, fading out a short distance. No ring, no big bulb halo,
  no whole-candle glow.
- **Prices:** all 15 products are priced below MRP (40% margin basis).

## Push & publish (GitHub Pages)

Prerequisite (one-time, by the repo owner): create an **empty public**
repository named `vianjali` under `vivekkumardev31-design`, and install /
select it in the Muse GitHub App at
https://github.com/apps/meta-muse-ai/installations/new — then say "done".

Then, from this folder:

```bash
git init
git add .
git commit -m "Vianjali website — GitHub Pages launch"
git branch -M main
git remote add origin https://github.com/vivekkumardev31-design/vianjali.git
git push -u origin main
```

Enable Pages: GitHub repo → **Settings → Pages** → Source: **Deploy from a
branch** → Branch: `main`, folder `/ (root)` → Save.

Live URL: https://vivekkumardev31-design.github.io/vianjali/

## After launch

1. Add the live URL to Google Search Console and submit `sitemap.xml`.
2. Add the live URL to the Instagram bio link (@vianjali_co).
3. Point the custom domain at Pages later, once the domain is purchased.
