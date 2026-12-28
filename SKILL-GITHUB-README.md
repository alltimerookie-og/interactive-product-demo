# Interactive Product Demo

One clickable product slice in **one self-contained HTML file** — interactive prototype or exact static mockup. No build step, no external assets, works offline.

<p align="center">
  <img src="assets/logo.png" width="260" alt="Interactive Product Demo logo">
</p>

<p align="center">
  <b>Splash → Auth → Tutorial → Core app</b> · viewer-adaptive device shell · built-in comments → <code>changes.txt</code> → next version
</p>

---

## What it is

Turn **"make me a demo"** into a believable, clickable product slice in a single HTML file.

- **Prototype (default):** real-feel interaction, a full journey, states, restart — built on the viewer-adaptive presentation shell.
- **Static mockup:** exact screens of the key journey moments, only when the brief asks for stills.

Everything is inline CSS/JS/data. Images are data URIs or drawn — there are no side files and no network calls. Simulated data, payments, AI, and camera are honestly labeled on screen so the demo never breaks mid-presentation.

---

## Watch the tour

[paste your GitHub attachment URL here on its own line — GitHub renders it as a video player]

29-second silent tour: Split → Clover → Kettle, then the comment flow ending in a `changes.txt` export.

---

## What you get

| Deliverable | What it is |
|---|---|
| `<Product>-demo.html` | The self-contained interactive prototype (or static screens) |
| `<Product>-README.md` | 9-section plain-language reviewer guide |
| `<Product>-DESIGN.md` | Technical design record for engineers |

Each build ships in its own versioned folder (`v1`, `v2`, …) — earlier versions are never overwritten.

---

## Screenshots

Real Chrome captures at 2× DPR from the shipped demos.

| | | |
|---|---|---|
| <img src="assets/hero.png" width="240"> | <img src="assets/clover-desktop.png" width="240"> | <img src="assets/kettle-desktop.png" width="240"> |
| Split v2 — groups (desktop) | Clover v1 — today (desktop) | Kettle cross-v1 — menu (desktop) |

Phone & tablet variants live in `assets/`.

---

## Features

- **One-file-only rule** — inline all CSS/JS; images as data URIs or drawn
- **Viewer-adaptive shell** — real device presets (iPhone 16, Pixel 8, Galaxy S24, iPad, desktop), drawer/bottom-sheet panel on small viewers, fit-not-clip, 44 px min touch targets, visible focus, `prefers-reduced-motion` fallbacks
- **Mandatory journey** — splash → auth → tutorial → core app, with hash sub-states (`#/screen/sub-state`)
- **Global toggles** — persona (new/returning/premium), online/offline, empty/populated
- **Client feedback** — Comments mode → comment popover → `changes.txt` (`[C#]` blocks) → return round → `<Product>-v<N+1>/`
- **Opt-in paywall** — preview → plans → simulated payment → success/restore
- **Checks** — render, nav targets, toggles, fit/alignment, text, dialogs/sheets, optional Python lint + viewport checks

---

## How to install

The skill is a plain folder — anything that reads `SKILL.md` frontmatter can run it.

| Tool | Location |
|---|---|
| Claude Code / Claude-family | `~/.claude/skills/interactive-product-demo/` |
| OpenCode | `.opencode/skills/interactive-product-demo/` or `~/.config/opencode/skills/interactive-product-demo/` |
| OpenAI Codex | `.claude/skills/interactive-product-demo/` (or `SKILL.md` at project root) |
| Gemini CLI / Zed | project `skills/` or `.zed/skills/` folder |
| Cursor / Windsurf | keep the folder, point a rule at it |
| GitHub Copilot | doc-only: keep `SKILL.md` + `assets/` in the repo |

Restart/reload your tool after installing. Update = copy the new folder over the old.

---

## Quick start

```
# install
cp -r interactive-product-demo/ ~/.config/opencode/skills/interactive-product-demo/

# use
/build "A habit tracker called Sunrise, mobile-first, for busy parents"
```

`/build` runs the full workflow: interview → design → build → QA → ships `<Product>-v1/`. `/return <changes.txt>` runs one feedback round and ships `v2`.

---

## 💬 Support me — I'm in Bangladesh, no Payoneer

I build and ship this skill from **Bangladesh**, where GitHub Sponsors payouts, PayPal, Stripe, and Buy Me a Coffee are **not available** to me. I can't use Payoneer either.

These routes **do** work from Bangladesh:

| Platform | Payout to Bangladesh | Minimum |
|---|---|---|
| **Gumroad** | Local bank in BDT | US$100 balance |
| **Patreon** | Bank transfer, USD→BDT | fee + conversion |
| **হবে নাকি Coffee?** | bKash, Nagad, Rocket, bank | ৳500 |
| **GitHub Sponsors** | *not supported yet* — waitlist | — |

[Gumroad → BDT bank](#) · [Patreon → BDT bank](#) · [হবে নাকি Coffee → bKash/Nagad](#) · [GitHub Sponsors waitlist](#)

Replace the `#` links above with your real pages, then commit `.github/FUNDING.yml` so GitHub shows the **Sponsor** button on this repo.

Email: `shefayet.dev@gmail.com` · Web: `www.nobodhara.tech`

---

## License

Proprietary. All contents self-authored; no third-party code, assets, or guidance. See `LICENSE`.
