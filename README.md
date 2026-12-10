# DailyFootball — Official Website

Static marketing site for **DailyFootball** (`com.pengsihang.DailyFootball`), an iOS app that presents one piece of football history for every day of the year.

## Pages

| File | Purpose |
|---|---|
| `index.html` | Product overview: features, app preview, widgets, FAQ, App Store link |
| `terms.html` | Terms of Service (complete) |
| `privacy.html` | Privacy Policy (complete) |
| `assets/og.png` | Social sharing card (1200×630) |
| `404.html` | Styled not-found page |

No build step, no dependencies, no trackers. Plain HTML + CSS + a few lines of JS.

## Deploy

Hosted with **GitHub Pages** from the `main` branch (root).

```bash
git add -A
git commit -m "Update site"
git push origin main
```

GitHub rebuilds the site automatically; the live URL is
`https://poeticbear.github.io/dailyfootball-site/`.

The Privacy Policy URL can be used as the App Store Connect privacy policy link.
