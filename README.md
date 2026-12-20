![Operations Dashboard](banner.svg)

# Operations Dashboard (Power BI-style, zero-cost)

CSV in, one self-contained offline HTML dashboard out: KPIs, charts, tables
and alerts a small team can open by double-clicking — no Power BI licence,
no server, no account, no internet.

![Operations Dashboard demo — synthetic data](docs/screenshot.svg)

## What it does

Turns a simple operations CSV (`date, revenue, orders`, optionally
`category, channel, cost` — Arabic headers accepted too) into a single HTML
file with revenue/orders/AOV/profit/margin KPIs, revenue by category and
channel, a daily trend, breakdown tables and rule-based alerts (revenue drop,
negative margin, missing days). The generated page works offline on phone or
desktop and can be shared as one file.

## The problem

Small teams want the Power BI view of their numbers — "are we up or down,
which category/channel carries us, what needs attention this week?" — but
cannot justify per-seat licences and sharing costs, and do not want their
sales data sitting in someone else's cloud just to see a chart. Spreadsheets
hold the data; nobody builds the view.

## How it works

1. **Parse & validate** — English or Arabic headers (`التاريخ`, `المبيعات`,
   `الطلبات`, …), thousands separators and Arabic thousands marks handled;
   bad dates/numbers and missing required columns fail with a clear,
   line-numbered error instead of a silently wrong chart.
2. **Compute KPIs** — revenue, orders, average order value, cost, profit,
   margin %, average daily revenue, best category/channel, per-day series.
3. **Run alert rules** — last-7-days vs prior-7 revenue drop, negative
   margin, and gaps in the date range.
4. **Render one HTML file** — inline CSS/JS only, RTL Arabic layout by
   default (`--lang en` available), all user data HTML-escaped, zero external
   references (verified by test).

## Quick start

Requires Python 3.9+ only — no installs, no network, no API keys.

```bash
python3 dashboard.py examples/sample_synthetic.csv -o dashboard.html
python3 dashboard.py examples/sample_synthetic.csv -o dashboard.html --lang en
python3 -m unittest discover -s tests -v
# regenerate the synthetic sample (deterministic seed):
python3 examples/make_sample.py
```

Then open `dashboard.html` in any browser — offline.

## Example output (synthetic demo, actually run 2026-12-20)

```text
$ python3 dashboard.py examples/sample_synthetic.csv -o dashboard.html --lang en
OK: 798 rows, 2026-09-22..2026-12-20, revenue=3,104,815, orders=4,644, AOV=669 -> dashboard.html
  [danger] last 7 days down 42% vs prior 7
```

From the same run: 90 days, cost 1,799,289, profit 1,305,526, margin 42.0%,
best category beauty services (1,451,563), best channel Instagram
(1,051,540). The sample is generated synthetic data for a fictional
beauty-services business — the final-week dip is built in to trigger the
revenue-drop alert. A blank `examples/csv_template.csv` shows the input shape.

## Features

- Arabic + English headers, RTL output, `--lang ar|en`
- KPI cards, category/channel bars, daily trend, tables, alerts
- Strict input validation with line-numbered errors
- Output is one dependency-free HTML file; no `http://`/`https://` references
- Deterministic synthetic sample generator included

## Tech stack

Python 3 standard library only · generated HTML/CSS/JS (vanilla, inline)

## Tests

13/13 unit tests passing (`python3 -m unittest discover -s tests -v`, run
2026-12-20): English/Arabic header parsing, missing-column/bad-date/bad-number
errors, KPI math, all three alert rules plus a no-false-alert case, offline +
HTML-escaping guarantees, and CLI end-to-end on the synthetic sample.

## Original vs ready-made (honest)

Original, dependency-free code — not a fork, and **not** Microsoft Power BI
(no `.pbix` file is produced). Ready-made alternatives: **Power BI / Tableau**
(powerful, but paid licences for sharing), **Looker Studio** (free, but your
data goes to Google and viewers need accounts/links), **Metabase** (open
source, but needs a server to host). This generator is deliberately the
lightweight option for a weekly operations view: data never leaves the
machine, the output is a file you can send anyone, and the cost is zero. It
has no live connectors, no drill-down modelling and no scheduled refresh —
if you need those, you need real BI.

## Where it sits in the lead pipeline

GCC prospect research → ReachPilot (cleanup) → LeadPro (pipeline/CRM) →
sector kits (Roofing, NileCare). The dashboard is the **reporting layer**
across that pipeline and the wider business: the same CSV discipline, turned
into the numbers view an owner actually looks at each week.

## Status (honest)

Working pilot, tested end-to-end on synthetic data. Pre-revenue: packaged as
a fixed-scope "your CSV → your dashboard" setup; no paying client yet.

## Privacy note

This repository contains no client data, no prospect lists, no credentials and
no personal contact details. All demo/sample data is synthetic (`example.com`
addresses, fictional names and businesses).

---

Part of the portfolio of **Enjy Alkady** — AI operations & automation for small
businesses (Egypt / GCC). More projects: https://github.com/enjyalkady1988155-design
