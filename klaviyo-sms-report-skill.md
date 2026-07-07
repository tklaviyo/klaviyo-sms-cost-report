---
name: klaviyo-sms-report
description: >
  Use this skill to run a Klaviyo SMS cost report dashboard across one or more
  connected Klaviyo accounts. Triggers: "run my SMS report", "show SMS costs",
  "SMS dashboard", "billable messages", "SMS usage", "SMS cost by region",
  "SMS report last 12 months", "full SMS history", "refresh SMS report".
  Discovers connected accounts dynamically — no hardcoding needed.
  First run per account fetches 364 days using week interval. Subsequent
  runs fetch last 30 days using day interval and merge with cache.
  Pricing is stored in a JSON file in the connected project folder and used
  for every run including CSV export. The dashboard has a required UI
  contract (modal pricing with paste-from-spreadsheet support, multi-select
  segment filtering, full filter set) defined in this skill — every run must
  verify the HTML still matches it before saving, so the dashboard is always
  identical regardless of who runs it or which machine it runs on.

compatibility:
  required_tools:
    - At least one tool matching: "Klaviyo - *:query_metric_aggregates"
  optional_tools:
    - Any tool matching: "klaviyo-*:klaviyo_get_metrics"
---

# Klaviyo SMS report skill

## Where files live

This skill writes to the **klaviyo-sms-report folder that the user connects
to Cowork** — not an arbitrary filesystem path. Cowork can only read and write
inside folders the user has explicitly connected. Do not attempt to write to
`~/Documents/...` or any other path outside the connected folder — it will
fail or require a permission prompt the user has not granted.

If no folder is connected yet, tell the user to connect the
`klaviyo-sms-report` folder before running the skill (see the setup guide,
Part 2).

## Output files (all saved inside the connected klaviyo-sms-report folder)

| File | Updated | Purpose |
|---|---|---|
| `klaviyo-sms-report.template.html` | Never (source, git-tracked) | Dashboard template with data placeholders — do not edit at runtime |
| `klaviyo-sms-report.html` | Every run (created from template if missing) | Interactive dashboard — root of the folder; git-ignored (holds data) |
| `reports/klaviyo-sms-report-{YYYY-MM-DD}.html` | Every run | Dated archive copy |
| `reports/klaviyo-sms-{YYYY-MM-DD}.csv` | Every run | Full data export with costs |
| `config/sms-pricing-config.json` | When pricing changes | Pricing config — persists across all runs |
| `config/sms-data-cache.json` | Every run | Merged data cache across all accounts |
| `config/sms-metric-ids.json` | First run per account | Cached metric IDs — never re-looked-up |
| `reports/run-log.txt` | Every run | One line per run with stats |

The `config/` and `reports/` subfolders already exist in the package. If
they are missing for any reason, create them inside the connected folder.

---

## Performance rules (follow strictly to keep runs fast)

1. **Never re-query metric IDs** — read from `config/sms-metric-ids.json` if it exists.
   Only call `get_metrics` for accounts not already in that file.

2. **Never regenerate the HTML template** — `klaviyo-sms-report.template.html`
   is a pre-built template committed to git (it holds only the placeholders,
   never data). The live dashboard is `klaviyo-sms-report.html`:
   - If `klaviyo-sms-report.html` does not exist, copy
     `klaviyo-sms-report.template.html` to it first.
   - Then replace only the two JS variable lines inside the **live** file:
     - `const SMS_DATA = [/* INJECT_DATA */];` → replace array contents only
     - `const META = {/* INJECT_META */};` → replace object contents only
   Use a targeted find-and-replace on those two lines. Never edit the template
   file and never rewrite the live file from scratch.

3. **Use week interval for 364-day fetches** — never use day interval for
   windows longer than 60 days. Week = 52 data points vs 364 for day.

4. **Fire all account queries before processing** — do not wait for one
   account to finish before starting the next.

5. **Read pricing from the connected folder** — load `config/sms-pricing-config.json`
   at the start of every run. Do not prompt the user for pricing during a
   scheduled run.

6. **No shell commands, no screen permissions** — do not attempt to "open"
   the HTML file via a shell command (`open`, `start`, etc). This requires OS
   permissions the user has not granted and will fail or trigger a permission
   prompt. Simply save the file. The user opens it manually or via their
   browser bookmark.

---

## Step 0 — Discover connected accounts

Inspect available tools for any matching: `Klaviyo - {LABEL}:query_metric_aggregates`

Extract label from tool name:
- `Klaviyo - KService DEMO:query_metric_aggregates` → `KService DEMO`
- `Klaviyo - Shopify DEMO:query_metric_aggregates`  → `Shopify DEMO`

Slug = label lowercased, spaces → underscores. Example: `kservice_demo`

---

## Step 1 — Load metric IDs (fast path)

Read `config/sms-metric-ids.json` from the connected folder.

Structure:
```json
{ "KService DEMO": "UFARer", "Shopify DEMO": "U8jYpz" }
```

For each discovered account:
- If label exists in file → use cached ID. Skip API call entirely.
- If label absent → call `klaviyo_get_metrics` tool, find metric named
  (case-insensitive): "Relayed SMS" / "SMS Sent" / "Sent SMS" / "SMS Relayed"
- Add found ID to the JSON object and write file back.
- If not found → log error for that account, skip it, continue others.

---

## Step 2 — Smart fetch strategy (per account)

Read `config/sms-data-cache.json`. Check for key `last_fetched_{slug}`.

| Condition | Window | Interval | Reason |
|---|---|---|---|
| Key absent → first run | today − 364 days → today | `week` | 52 pts vs 364 for day |
| Key present → update | today − 30 days → today | `day` | Small window, day is fine |
| User says "full refresh" | today − 364 days → today | `week` | Rebuild from scratch |

⚠️ Never use `day` interval for windows > 60 days — too slow.
⚠️ Never exceed 364 days per request — API errors above this.
⚠️ After successful fetch write today's ISO date to `last_fetched_{slug}` in cache file.

---

## Step 3 — Query aggregates (all accounts, don't wait between them)

For each account:
```json
{
  "model": "claude",
  "body": {
    "data": {
      "type": "metric-aggregate",
      "attributes": {
        "metric_id": "<from step 1>",
        "measurements": ["count"],
        "interval": "<week|day>",
        "page_size": 500,
        "timezone": "UTC",
        "by": ["Message Name", "Message Format", "To Phone Region", "Segment Count"],
        "filter": [
          "greater-or-equal(datetime,<start>T00:00:00)",
          "less-than(datetime,<end+1day>T00:00:00)"
        ]
      }
    }
  }
}
```

⚠️ `greater-or-equal` and `less-than` only — no other operators.
⚠️ End date filter = end_date + 1 day with `less-than`.

---

## Step 4 — Process rows

For each row where `count[i] > 0`:
```
date     = dates[i] as YYYY-MM-DD
name     = dimensions[0]
format   = dimensions[1]  // e.g. "SMS", "MMS", "RCS" — display whatever string is returned
region   = dimensions[2] or "Unknown"
seg      = max(1, round(parseFloat(dimensions[3])))
sent     = count[i]
billable = count[i] × seg
account  = account label
```

⚠️ `Message Format` does not have a fixed enum baked into this skill. Unlike
the old `Message Type` field (which only had 4 known values), Message Format
values come straight from Klaviyo as-is. Do not assume a closed list — pass
through whatever value the API returns, and let the dashboard render it
generically (see UI specification below).

Do NOT store `cost` — calculated at inject time from pricing file.

---

## Step 5 — Merge with cache

Cache file: `config/sms-data-cache.json`

Structure:
```json
{
  "last_fetched_kservice_demo": "2026-06-18",
  "last_fetched_shopify_demo": "2026-06-18",
  "rows": [ ...all processed row objects... ]
}
```

On update run:
1. Load existing `rows` array from cache file
2. Remove rows where `account` matches current account AND `date` falls
   within the fetched window (prevents duplicates)
3. Append new rows for that account
4. Repeat for each account
5. Sort all rows by date descending
6. Write full updated object back to `config/sms-data-cache.json`

On first run: write all rows directly.

---

## Step 6 — Load pricing

Read `config/sms-pricing-config.json` from the connected folder.

Structure:
```json
{
  "global": { "US": 0.012345, "CA": 0.018000 },
  "overrides": {
    "KService DEMO": { "US": 0.010000 },
    "Shopify DEMO": {}
  }
}
```

If file does not exist, create it at `config/sms-pricing-config.json` with defaults:
```json
{ "global": { "US": 0.012345, "CA": 0.018000 }, "overrides": {} }
```

Lookup function:
```
costPerMessage(account, region):
  check overrides[account][region] → return if found
  check global[region] → return if found
  return 0
```

---

## Step 7 — Inject data into HTML template (fast — targeted replace only)

Load `klaviyo-sms-report.html` from the connected folder root. If it does not
exist (e.g. a fresh clone from git), first copy
`klaviyo-sms-report.template.html` to `klaviyo-sms-report.html`, then proceed.
Only ever inject data into the live `klaviyo-sms-report.html` — never write data
into `klaviyo-sms-report.template.html`.

Calculate cost for every row: `cost = billable × costPerMessage(account, region)`

Build replacement strings:

```js
// Replace this exact line:
const SMS_DATA = [/* INJECT_DATA */];
// With:
const SMS_DATA = [/* ...actual row objects as JSON... */];

// Replace this exact line:
const META = {/* INJECT_META */};
// With:
const META = { generated: "...", accounts: [...], fetchMode: "...", dateRange: {...} };
```

⚠️ `META.generated` must be the exact ISO datetime the run completed (e.g.
`2026-06-18T08:00:42.000Z`), not just a date. The dashboard uses this to show
a precise "last updated" time and to detect if a scheduled run was missed
(shows a stale warning if more than 36 hours old).

Find and replace only those two lines in the file. Write back.
Copy to dated archive: `reports/klaviyo-sms-report-{YYYY-MM-DD}.html`

⚠️ Do NOT rewrite the HTML file from scratch — only replace the two data lines.
⚠️ Do NOT regenerate CSS, structure, or JS — it's already correct in the template.

---

## Step 7a — Verify the UI contract before writing back (mandatory, every run)

This dashboard has a fixed, required feature set. Before saving the file back
to disk, confirm the loaded HTML still contains every item below by checking
for the marker strings shown. **Do not skip this check** — it is what keeps
every run, every machine, and every rebuild producing the same dashboard.

| Feature | Required marker(s) to find in the file | If missing |
|---|---|---|
| Pricing opens as a wide centered modal (not inline panel) | `class="modal-overlay"` and `id="pricing-modal"` | Restore from `## UI specification` below — do not ship an inline panel |
| Paste-from-spreadsheet box, global pricing | `id="paste-global"` and `parsePastedPricing(` | Restore — must accept pasted region+cost pairs |
| Paste-from-spreadsheet box, per-account overrides | `paste-override-${slug}` template logic inside `buildPricingPanel` | Restore — every account override section needs its own paste box |
| Segments column shows true per-row value (1, 2, 3, 4...) | `r.seg > 1 ? ... pill-seg ... : r.seg` in the table render function | Restore — never hardcode or cap this to 1 |
| Segments filter is multi-select, not single dropdown | `id="f-segs-panel"` and `class="multiselect"` | Restore — single-select select is not acceptable |
| Message name filter (text search) | `id="f-name"` | Restore |
| Format filter | `id="f-type"` (field renamed to Message Format, element id unchanged) | Restore |
| Account filter | `id="f-acct"` | Restore |
| Region filter | `id="f-region"` | Restore |
| Date from / Date to filters | `id="f-from"` and `id="f-to"` | Restore |
| Per-page selector | `id="f-perpage"` | Restore |
| Clear filters button | `clearFilters()` | Restore |
| CSV download with costs | `function downloadCSV` | Restore |
| Status bar with staleness detection | `isStale` and `status-dot stale` | Restore |

If **any** marker is missing, do not proceed with a partial dashboard. Use
the full reference markup in `## UI specification` (below) to restore the
missing piece(s) into the file before continuing to Step 8. This applies
whether the file was hand-edited, regenerated by another tool, or corrupted —
the dashboard must always ship with the complete feature set, never a
reduced version.

---

## UI specification (authoritative — the dashboard must always match this)

This section is the source of truth for the dashboard's required UI. If
`klaviyo-sms-report.html` is ever lost, regenerated, or rebuilt from scratch,
rebuild it so that every point below is true. This is not optional polish —
treat every line as a requirement, not a suggestion.

### Branding (Klaviyo)
The dashboard uses the Klaviyo brand palette, driven entirely by CSS variables
in `:root` (with a `prefers-color-scheme: dark` variant). Keep these on any
rebuild:
- **Accent** (buttons, logo mark, focus rings, active pagination): burnt
  sienna `--orange: #B1463B` (dark `#8f3830`).
- **Ink / text**: near-black `--ink`/`--text: #1D1E20`.
- **Surfaces**: warm "snow" tones — page `--bg: #FFFCF9`, panels
  `--bg2: #FAF6F0`, subtle `--bg3: #F2ECE3`.
- **Secondary badge colors**: midnight blue `#242D62`, green `#1E6463`,
  plum `#744A6E`, sienna `#B1463B`, sandy amber `#8a5a1f`.
- Logo mark is an ink-black rounded square with a snow-white "K"; the browser
  tab uses a matching inline-SVG favicon and `theme-color: #B1463B`.
Do not reintroduce the old orange (`#FF5A00`) theme.

### Pricing configuration
- Opens as a **modal overlay**, not an inline panel pushed into the page flow.
  Centered, max-width ~880px, dimmed backdrop, closes on: × button, Cancel
  button, clicking outside the modal, and the Escape key.
- Contains a **Global rates** section: table of region + cost-per-message
  rows (6 decimal places, `step="0.000001"`), add/remove rows.
- Contains a **paste-from-spreadsheet** control in the Global rates section:
  a collapsible `<details>` box with a textarea where the user pastes two
  columns (region, cost) copied directly from Excel/Google Sheets. Must
  parse tab-separated, comma-separated, and multi-space-separated input,
  one pair per line. Pasting must add new regions and update existing ones
  by region code, not duplicate them.
- Contains a **per-account overrides** section: one collapsible sub-section
  per discovered account, each with its own region/cost table, its own
  add-row button, and its **own paste-from-spreadsheet box** scoped to that
  account only. Empty override section = that account uses global rates.
- Apply / Reset to defaults / Cancel buttons. Apply recalculates all costs
  immediately and writes to `config/sms-pricing-config.json`.

### Filters (must allow filtering by every dashboard value)
- **Message name** — free text search, case-insensitive substring match.
- **Format** — single-select dropdown, populated dynamically from whatever
  `Message Format` values are present in the data (e.g. `SMS`, `MMS`, `RCS`).
  Do not hardcode a fixed list of options — discover them from the rows,
  same as Account and Region.
- **Account** — single-select dropdown, populated from discovered accounts.
- **Region** — single-select dropdown, populated from data.
- **Segments** — **multi-select** dropdown (checkboxes), not a single-select.
  Must let the user pick any combination of segment counts present in the
  data (e.g. select only 2 and 4, or all of them). Includes "Select all" and
  "Clear" shortcuts inside the dropdown panel. Button label summarises the
  current selection (e.g. "All segments", "2, 3 segs", or "N segment values"
  if more than three are selected).
- **Date from / Date to** — date range filters.
- **Per page** — 25 / 50 / 100 rows.
- **Clear filters** — resets every filter above, including the segment
  multi-select, back to defaults.
- All filters combine with AND logic and update the summary cards and table
  in real time without a page reload.

### Table
Columns: Date, Message name, Format (badge), Account (badge), Region (pill),
Segs (plain number if 1, amber pill if > 1 — always the row's true value,
never capped), Sent, Billable (bold blue if > Sent), Est. cost ($, gray if
zero/unpriced).

### Summary cards
Messages sent, Billable messages, Est. cost, Unique messages, Date range —
all recalculated from the currently filtered rows.

### Status bar
Shows exact last-updated date and time from `META.generated`. Turns amber
and shows a stale warning if more than 36 hours have passed since that
timestamp.

### CSV export
Exports the currently filtered rows with all columns including Est. Cost
(6 decimal places), UTF-8 BOM encoding.

---

## Step 8 — Write CSV with costs

All rows from cache, sorted date descending, costs calculated from pricing file.

```
Columns: Date, Message Name, Format, Account, Region, Segments, Sent, Billable, Est. Cost
Cost: 6 decimal places
Encoding: UTF-8 with BOM (Excel compatible)
Filename: reports/klaviyo-sms-{YYYY-MM-DD}.csv
```

Keep last 90 CSVs in reports/ — delete older ones.

---

## Step 9 — Append run log

File: `reports/run-log.txt`

```
{ISO datetime} | {fetch_mode} | {accounts} | {rows} | {sent} | {billable} | {est_cost} | {status}
```

---

## Step 10 — Done

Do not attempt to open the HTML file automatically — this requires OS-level
permissions (screen recording / automation access) that the user has not
granted to Claude Desktop, and will either fail silently or trigger an
unexpected permission prompt.

Simply confirm to the user in the chat that the run is complete, with a
short summary (accounts queried, row count, totals, cost). The user opens
`klaviyo-sms-report.html` manually — once bookmarked, this is a single click.

---

## Pricing config management

The HTML dashboard has a pricing modal UI. When the user clicks Apply:
- Write the updated config to `config/sms-pricing-config.json` in the connected folder
- The next scheduled Cowork run automatically uses the new rates
- No manual steps needed

When user says "Update SMS pricing" or "Change pricing":
- Tell the user to open `klaviyo-sms-report.html` and click Pricing in the nav

---

## Error handling (per account, non-blocking)

| Error | Log message | Action |
|---|---|---|
| Metric not found | "SMS metric not found: {account}" | Skip account, continue others |
| 400 date filter | "Date filter error: {account}" | Log and skip |
| 429 rate limit | "Rate limited: {account}" | Wait 30s, retry once |
| No data returned | "No data: {account} {window}" | Skip, keep existing cache |
| File write failure | "Write failed: {file}" | Log, continue, don't crash |
| Folder not connected | "klaviyo-sms-report folder not connected to Cowork" | Stop and ask user to connect it |

---

## Manual trigger phrases

| Phrase | Action |
|---|---|
| "Run SMS report" | Smart fetch (30d update or 364d first run) |
| "Run full SMS refresh" | Force 364-day week-interval re-fetch all accounts |
| "Export SMS CSV" | Write CSV from cache, no new fetch |
| "Update SMS pricing" | Tell user to open the dashboard and use the pricing modal |
| "Clear SMS cache" | Delete config/sms-data-cache.json and config/sms-metric-ids.json |
| "Show run log" | Print last 10 lines of reports/run-log.txt |

---

## Adding a new account

1. Connect a new custom connector in Claude Settings, name it `Klaviyo - {Label}`
2. Say "Run SMS report" — skill detects it, fetches 364 days, adds to cache
3. Open the dashboard's pricing modal — new account section appears automatically
4. No edits to this skill file needed
