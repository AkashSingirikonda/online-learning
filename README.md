# From Exponential Weights to Coin Betting — Website

A long-form essay rendered as a self-contained static site. Source markdown is embedded inside `index.html` and rendered at load time with [marked](https://marked.js.org/) + [KaTeX](https://katex.org/) (loaded from jsDelivr CDN).

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Main page. Open this. |
| `additive_exponential.html` | Figure 1.1 — Additive vs multiplicative weights |
| `portfolio.html` | Figure 2.1 — Exponential weights on a stock portfolio |
| `ftrl_vs_ftl_iterate_trajectory.html` | Figure 3.1 — FTL vs FTRL trajectories |
| `optimizer_comparison.html` | Figure 4.1 — GD · AdaGrad · RMSProp · Adam · AMSGrad |
| `5_1-adam-counterexample.html` | Figure 5.1 — Adam on the Reddi-Kale-Kumar counterexample (1D) |
| `5_2-adam-spiral.html` | Figure 5.2 — Adam stuck in a spiral (2D) |

The six visualization files are embedded as iframes inside `index.html`. They must sit in the **same directory** as `index.html` for the relative URLs to work.

## Running locally

Because `index.html` loads the visualization files via `<iframe src="…">`, most browsers will block them when opened from `file://`. Use a local server:

```bash
# Python
python3 -m http.server 8000
# then open http://localhost:8000/

# or with Node
npx serve .
```

## Deploying

Drop the whole folder onto any static host (GitHub Pages, Netlify, Cloudflare Pages, S3 + CloudFront, …). No build step required.

## Customization notes

- **Theme** — light/dark mode is automatic via `prefers-color-scheme`. The warm cream/rust palette matches the visualization files.
- **Fonts** — Fraunces for display, Source Serif 4 for body, JetBrains Mono for code. Loaded from Google Fonts.
- **Math** — written with `\[…\]` and `$…$` mixed (the source markdown uses both). The runtime distinguishes block from inline math by the whitespace inside the brackets.
- **Editing the essay** — modify `content.md` (kept alongside `index.html` for reference) and re-run `inject.py` to regenerate `index.html`. Or edit the markdown directly inside the `<script id="markdown-source">` block at the bottom of `index.html`.
# online-learning
