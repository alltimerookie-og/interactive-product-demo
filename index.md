# github-showcase/ index

Staging folder for the Interactive Product Demo GitHub repository.

## Files

| File | Purpose |
|---|---|
| `index.html` | Landing page: hero, logo, video, screenshot gallery, donation section |
| `README.md` | GitHub repo home (same content, markdown) |
| `.github/FUNDING.yml` | GitHub “Sponsor” button links (fill in real URLs) |
| `assets/logo.png` | Rounded 512×512 logo mark |
| `assets/video-poster.jpg` | Poster frame with play button |
| `assets/social-preview.png` | 1280×640 repo social preview |
| `assets/demo-tour.mp4` | 29 s silent tour (Split → Clover → Kettle → Comments) |
| `assets/*.png` | Real Chrome screenshots + collages |
| `docs/demos/*.html` | Live demos under GitHub Pages |
| `docs/.nojekyll` | Bypass Jekyll on GitHub Pages |

## How to publish

1. Create a new public GitHub repo (e.g. `interactive-product-demo`).
2. Copy every file in this folder into the repo root.
3. Upload `assets/demo-tour.mp4` through any issue/PR comment on GitHub, copy the `https://github.com/user-attachments/assets/…` URL, and paste it **on its own line** in `README.md` under “Watch the tour”.
4. Replace the `#` donation links in `index.html`/`README.md` and fill `.github/FUNDING.yml` with your real Gumroad / Patreon / হবে নাকি Coffee / GitHub Sponsors waitlist URLs.
5. Enable GitHub Pages from the `docs/` folder (Settings → Pages → Build and deployment → Branch: main, Folder: /docs).
6. Commit and push.

## Bangladesh payout note

GitHub Sponsors, PayPal, Stripe and Buy Me a Coffee do **not** pay out to Bangladesh. Working routes: Gumroad (BDT bank, $100 min), Patreon (USD→BDT bank), হবে নাকি Coffee (bKash/Nagad/bank, ৳500 min).
