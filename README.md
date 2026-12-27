# CopyTrade Tracker

O'Reilly Holdings & Proprietary Trading Firm — BWP-anchored copy-trading telemetry, fee accounting, multi-currency conversion (`BWP`, `USD`, `EUR`, `CNY`), JSON backup/restore, and 365-day capped PDF statement export.

## Repository Structure

- `index.html` — Multi-view obsidian desk shell
- `src/styles.css` — Tailwind/theme styles and print rules
- `src/app.js` — BWP source-of-truth ledger engine, Chart.js telemetry, JSON/CSV backup, and jsPDF exporter
- `.github/workflows/deploy.yml` — Automated GitHub Pages deployment workflow

## Deploy to GitHub Pages

1. Push this folder to a GitHub repository on the `main` branch.
2. In GitHub, open **Settings → Pages** and set **Source** to **GitHub Actions**.
3. Wait for the `Deploy CopyTrade Tracker to GitHub Pages` workflow to complete.
