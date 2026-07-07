# Klaviyo SMS Report

An interactive SMS cost dashboard for one or more Klaviyo accounts, generated
and refreshed automatically by a Claude Cowork skill. It fetches your SMS send
volume, applies your per-region pricing, and produces a self-contained HTML
dashboard plus CSV exports — all stored locally on your machine.

![Klaviyo-branded dashboard](https://img.shields.io/badge/dashboard-Klaviyo%20branded-B1463B)

## What you get

- **`klaviyo-sms-report.html`** — the interactive dashboard (generated on first
  run from the template; contains your data, so it is **not** committed to git).
- **Filters** — message name, format (SMS/MMS/RCS…), account, region, a
  multi-select segments filter, date range, and per-page controls.
- **Pricing modal** — set global and per-account per-region rates, with
  paste-from-spreadsheet support. Costs recalculate instantly.
- **CSV export** — the currently filtered rows, with estimated cost.
- **`SETUP.html`** — a full, illustrated setup guide (open it in a browser).

## Requirements

- [Claude Desktop](https://claude.ai/download) with **Cowork**
- At least one connected Klaviyo account (a custom connector named
  `Klaviyo - {Your Label}`) exposing `query_metric_aggregates`

## Quick start

1. **Clone the repo**
   ```bash
   git clone https://github.com/<your-username>/klaviyo-sms-report.git
   cd klaviyo-sms-report
   ```
2. **Connect the folder to Cowork** (Claude Desktop → Cowork → connect the
   `klaviyo-sms-report` folder). Cowork can only read/write inside folders you
   explicitly connect.
3. **Connect your Klaviyo account(s)** in Claude settings.
4. **Run it** — in a Cowork task say: `Run SMS report`.
   - First run per account fetches 364 days; later runs fetch the last 30 days
     and merge with the local cache.
   - The skill creates `klaviyo-sms-report.html` from
     `klaviyo-sms-report.template.html`, injects your data, and writes reports
     and cache locally.
5. **Open `klaviyo-sms-report.html`** in your browser (bookmark it).

For screenshots and step-by-step details, open **`SETUP.html`**.

## Pricing

Rates live in `config/sms-pricing-config.json` (created on first run from the
defaults). Update them any time via the dashboard's **Pricing** modal, or copy
`config/sms-pricing-config.example.json` to `config/sms-pricing-config.json`
and edit it directly.

## Repo layout

```
klaviyo-sms-report.template.html   # tracked — the dashboard template (no data)
klaviyo-sms-report.html            # generated per user — gitignored (your data)
SETUP.html                         # setup guide
klaviyo-sms-report-skill.md        # the Cowork skill
klaviyo-sms-report-cowork-prompt.md# copy-paste prompt to schedule the skill
config/
  sms-pricing-config.example.json  # tracked — example rates
  sms-pricing-config.json          # gitignored — your rates
  sms-data-cache.json              # gitignored — your cached data
  sms-metric-ids.json              # gitignored — your metric IDs
reports/                           # gitignored — generated HTML/CSV archives
scripts/pre-commit                 # optional git hook to block data leaks
```

## Contributing / customizing

Edit the UI in **`klaviyo-sms-report.template.html`** (placeholders only — never
paste real data here). Your local `klaviyo-sms-report.html` and everything under
`config/` and `reports/` are gitignored, so your account data never gets
committed. To add the safety hook:

```bash
cp scripts/pre-commit .git/hooks/pre-commit && chmod +x .git/hooks/pre-commit
```
