# SaaS Unit Economics Starter Kit

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Made for](https://img.shields.io/badge/for-SaaS%20%7C%20startup%20founders%20%7C%20operators-blue.svg)](#who-this-is-for)

Free, open-source CSV templates and Markdown checklists for **global SaaS and startup founders** who want to track recurring revenue, runway, retention and unit economics, and prepare an investor data room, without starting from a blank spreadsheet.

No sign-up, no email gate, no region-specific assumptions. Use any currency; the CSV example columns are labelled USD only to make the sample data clear.

## Contents

- [Who this is for](#who-this-is-for)
- [What's included](#whats-included)
- [Quick start](#quick-start)
- [The metrics workflow](#the-metrics-workflow)
- [Key formulas](#key-formulas)
- [Contributing](#contributing)
- [License](#license)

## Who this is for

- Early-stage SaaS and subscription founders tracking MRR, burn and runway
- Operators and finance leads preparing monthly metrics or board updates
- Founders preparing a seed or Series A data room

## What's included

| File | Use it when… | Time to complete |
|---|---|---|
| [`templates/saas-kpi-and-runway-tracker.csv`](templates/saas-kpi-and-runway-tracker.csv) | You want one monthly view of MRR movement, burn, runway, CAC and LTV | 30–60 min per month |
| [`templates/cohort-retention-starter.csv`](templates/cohort-retention-starter.csv) | You want to see whether customers and revenue stay over time | 1–2 hours to populate |
| [`checklists/unit-economics-sanity-check.md`](checklists/unit-economics-sanity-check.md) | Before sharing metrics with investors, a board or your team | 30–45 min |
| [`checklists/investor-data-room-checklist.md`](checklists/investor-data-room-checklist.md) | You are preparing for a seed or Series A fundraise | A few days, spread out |

All rows in the CSV templates are **example data** and are labelled as such. Replace them with your own numbers.

## Quick start

```bash
git clone https://github.com/1297ABY5/saas-unit-economics-starter-kit.git
cd saas-unit-economics-starter-kit
```

Or open any file above and click **Raw** to copy it. The CSVs open in Excel, Google Sheets, LibreOffice or Numbers.

1. Fill in the [SaaS KPI and runway tracker](templates/saas-kpi-and-runway-tracker.csv) month by month.
2. Build your [cohort retention grid](templates/cohort-retention-starter.csv) from customer-level billing data.
3. Run the [unit economics sanity check](checklists/unit-economics-sanity-check.md) before you share any numbers.
4. If you are fundraising, work through the [investor data room checklist](checklists/investor-data-room-checklist.md).

## The metrics workflow

```
 Billing & accounting data ──► Monthly KPI & runway tracker ──► Cohort retention grid ──► Sanity check ──► Board update / investor data room
```

## How to read the cohort grid

Each signup cohort has two rows: **logo retention %** (share of the cohort's original customers still paying) and **net revenue retention %** (the cohort's recurring revenue as a share of its starting MRR, including upgrades and downgrades). Month 0 is the signup month and is 100 by definition. Blank cells are months that haven't happened yet for that cohort.

## Key formulas

| Metric | Formula |
|---|---|
| Ending MRR | Beginning MRR + New MRR + Expansion MRR − Churned MRR (− Contraction MRR, if tracked separately) |
| Net new MRR | Ending MRR − Beginning MRR |
| Runway (months) | Cash balance ÷ average monthly net burn |
| CAC | Sales & marketing spend in a period ÷ new customers acquired in that period |
| LTV (simple) | Average revenue per account per month × gross margin % ÷ monthly logo churn rate |
| CAC payback (months) | CAC ÷ (average revenue per account per month × gross margin %) |
| LTV:CAC | LTV ÷ CAC |
| Net revenue retention | (Beginning MRR of a cohort + expansion − contraction − churn) ÷ beginning MRR of that cohort |
| Burn multiple | Net burn ÷ net new ARR |

In the KPI tracker example data, LTV is illustrative and assumes a monthly logo churn input that is not shown as its own column.

Definitions vary between companies and investors. Write down the definitions you use and apply them consistently.

## Contributing

Contributions from anywhere in the world are welcome: better wording, translations, formula corrections, or new templates. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE) © 2026 Rustic Ridge. Use, adapt and share freely, including commercially. Templates are not financial, accounting, tax or investment advice.

---

<sub>

**Want the full Excel/PDF toolkit?** These starters cover the essentials. From [Rustic Ridge](https://rusticridge.gumroad.com?utm_source=github&utm_medium=readme&utm_campaign=saas-unit-economics-starter-kit): the paid [SaaS & Startup Financial Model, Runway & Investor Pitch Kit](https://rusticridge.gumroad.com/l/saas-financial-model-kit/LAUNCH25?utm_source=github&utm_medium=readme&utm_campaign=saas-unit-economics-starter-kit) and the [E-Commerce Unit Economics, ROAS & Margin Control Kit](https://rusticridge.gumroad.com/l/ecommerce-margin-roas-kit/LAUNCH25?utm_source=github&utm_medium=readme&utm_campaign=saas-unit-economics-starter-kit). The links apply code `LAUNCH25` for 25% off. Want all 10 toolkits? Get the [$149 All-Access Bundle](https://rusticridge.gumroad.com/l/all-access-bundle?utm_source=github&utm_medium=readme&utm_campaign=saas-unit-economics-starter-kit).

</sub>
