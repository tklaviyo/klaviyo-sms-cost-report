# Klaviyo SMS report — Cowork task prompt

Copy the prompt below into a new Cowork task, then type /schedule to set it daily.

Before running this, make sure the `klaviyo-sms-report` folder is connected
to Cowork (see SETUP.html Part 2). Cowork can only read and write inside
folders you've explicitly connected — it cannot save to arbitrary paths.

---

## Cowork prompt (copy this)

```
Run the klaviyo-sms-report skill.

Use the connected klaviyo-sms-report folder for all reads and writes —
do not write anywhere outside this folder.

Discover all connected Klaviyo accounts automatically (tools named "Klaviyo - *").

Load metric IDs from config/sms-metric-ids.json — only call get_metrics for any
accounts not already in that file. Do not re-query known metric IDs.

Determine fetch mode per account by reading config/sms-data-cache.json:
- Account not in cache → first run: fetch 364 days using WEEK interval
- Account in cache → update run: fetch last 30 days using DAY interval
Never use day interval for windows longer than 60 days.

Fire all account queries before processing any results.

Load pricing from config/sms-pricing-config.json. If the file does not exist,
create it with defaults (US: 0.012345, CA: 0.018000) and continue.
Do not prompt the user for pricing during a scheduled run.

Merge new rows with config/sms-data-cache.json. Calculate costs from pricing file.

Update the HTML dashboard. If klaviyo-sms-report.html does not exist yet (e.g.
a fresh git clone), first copy klaviyo-sms-report.template.html to
klaviyo-sms-report.html. Then replace only the two data lines in the live
klaviyo-sms-report.html:
  const META = {/* INJECT_META */};      ← replace with actual meta
  const SMS_DATA = [/* INJECT_DATA */];  ← replace with actual rows
Do NOT rewrite the rest of the HTML file. Never edit klaviyo-sms-report.template.html.

Before saving, verify the file still contains the full required UI: the
pricing modal overlay, the paste-from-spreadsheet boxes (global and per
account), the multi-select segments filter, the message name / format /
account / region / date / per-page filters, and the status bar staleness
check. These are defined in detail in the skill's "UI specification"
section. If any of these are missing from the file, restore them from
that specification before saving — never ship a reduced version of the
dashboard.

Save outputs inside the connected folder:
- klaviyo-sms-report.html               (root — targeted data inject only)
- reports/klaviyo-sms-report-{date}.html (dated archive copy)
- reports/klaviyo-sms-{date}.csv         (all rows with costs, UTF-8 BOM)
- config/sms-data-cache.json             (updated merged cache)
- config/sms-metric-ids.json             (updated if new accounts found)

Keep last 12 HTML archives and last 90 CSVs in reports/. Delete older ones.
Append one line to reports/run-log.txt with datetime, fetch mode, accounts,
row count, totals, estimated cost, and status.

Do not attempt to open the HTML file or run any shell/open commands — just
save the files and confirm completion with a short summary in the chat.
```

---

## How to schedule it

1. Open Claude Desktop → Cowork tab
2. Connect the `klaviyo-sms-report` folder if you haven't already (see SETUP.html Part 2)
3. Click "+ New task"
4. Paste the prompt above
5. Run it once manually to confirm it works
6. Type /schedule in the chat input
7. Set frequency: Daily
8. Set time: 08:00 (or your preferred time)
9. Click Schedule

---

## Expected run times (after optimisation)

| Run type | Expected time |
|---|---|
| First run (364 days, week interval) | 2–4 minutes |
| Daily update (30 days, day interval) | 30–60 seconds |

---

## Manual trigger phrases

| Say this in the Cowork task | What happens |
|---|---|
| "Run SMS report now" | Smart fetch (update or first run) |
| "Run full SMS refresh" | Force 364-day week-interval re-fetch all accounts |
| "Export SMS CSV only" | Write CSV from existing cache, no new fetch |
| "Show run log" | Print last 10 lines of run-log.txt |
| "Update SMS pricing" | Tells you to open the dashboard and use the pricing modal |
| "Clear SMS cache" | Deletes config/sms-data-cache.json and config/sms-metric-ids.json |

---

## Pricing config

Your pricing is stored in:
```
klaviyo-sms-report/config/sms-pricing-config.json
```

To update rates: open `klaviyo-sms-report.html` in your browser, click Pricing,
make changes, click Apply. The JSON file is updated automatically.
The next scheduled Cowork run picks up the new rates with no manual steps.

You can also edit config/sms-pricing-config.json directly in any text editor.

---

## First run note

The very first run fetches 364 days per account using week-level grouping
(52 data points per dimension rather than 364). Expect 2–4 minutes.
Every run after that is a 30-day day-interval update — under a minute.

The dashboard does not open automatically — this avoids requiring screen
or automation permissions for Claude Desktop. Open `klaviyo-sms-report.html`
manually (or via your bookmark) any time after a run completes.
