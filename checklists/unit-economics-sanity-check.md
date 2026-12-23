# Unit Economics Sanity Check

> Goal: check that your core SaaS metrics are calculated consistently and look plausible before you share them with investors, a board, or your team.

**Company:** [Name] · **Period reviewed:** [Month / quarter] · **Currency:** [Currency] · **Prepared by:** [Name] · **Date:** [YYYY-MM-DD]

> **About benchmarks:** the ranges below are **general, directional rules of thumb** often discussed in the SaaS community. They are not guarantees, targets or standards, and they vary widely by business model, price point, customer segment, sales motion and stage. Use them to spot questions worth asking, not to judge success or failure.

---

## 1. Definitions first

- [ ] MRR includes only recurring subscription revenue (exclude one-off fees, setup charges and pass-through costs unless you define otherwise).
- [ ] Annual contracts are divided by 12 to get MRR.
- [ ] New, expansion, contraction, reactivation and churned MRR are defined and tracked consistently.
- [ ] "Customer" / "account" is defined (e.g. paying accounts, excluding free trials).
- [ ] Gross margin definition is written down (which costs are included: hosting, support, payment processing, third-party licences…).
- [ ] The same definitions are used in the deck, the model and the data room.

## 2. Revenue movement

Ending MRR = Beginning MRR + New MRR + Expansion MRR − Contraction MRR − Churned MRR (+ Reactivation MRR)

- [ ] The MRR bridge reconciles to billing data for each month.
- [ ] Beginning MRR for each month equals ending MRR of the previous month.
- [ ] ARR = MRR × 12 (only meaningful for recurring revenue).

## 3. Gross margin

Gross margin % = (Revenue − cost of goods sold) ÷ Revenue

- [ ] COGS includes hosting/infrastructure, third-party services, payment fees and customer support/success costs you consider delivery costs.
- [ ] Gross margin is calculated on the same basis each period.

**Directional check:** many software businesses aim for high gross margins; consistently low margins can signal heavy services, infrastructure or support costs worth investigating.

## 4. Customer acquisition cost (CAC)

CAC = Sales & marketing spend in period ÷ New customers acquired in period

- [ ] S&M spend includes salaries, commissions, tools, ads, agencies and events related to acquisition.
- [ ] Decide and state whether CAC is blended (all channels) or paid-only.
- [ ] Consider a time lag: spend in one month may produce customers in later months.

## 5. Customer lifetime value (LTV)

Simple LTV = Average revenue per account per month × Gross margin % ÷ Monthly logo churn rate

- [ ] LTV uses **gross profit**, not revenue.
- [ ] Churn rate is measured over a long enough period to be meaningful; early-stage churn can be volatile.
- [ ] Very low churn makes LTV extremely sensitive; consider capping assumed lifetime.

## 6. LTV:CAC

LTV:CAC = LTV ÷ CAC

- [ ] Calculated with the definitions above.
- [ ] Compared across segments or channels if they differ a lot.

**Directional check:** a ratio around 3:1 is often cited as a healthy reference point. Much lower may mean acquisition is expensive relative to value; much higher may mean under-investment in growth. Context matters.

## 7. CAC payback period

CAC payback (months) = CAC ÷ (Average revenue per account per month × Gross margin %)

- [ ] Uses gross profit per account, not revenue.
- [ ] Checked by segment (self-serve vs. sales-led can differ significantly).

**Directional check:** shorter payback generally means cash is recovered faster, which matters most when runway is limited.

## 8. Retention

Logo retention = Customers remaining at end of period ÷ Customers at start of period (excluding new customers)

Net revenue retention (NRR) = (Beginning MRR + Expansion − Contraction − Churned MRR) ÷ Beginning MRR, for the same starting customers

Gross revenue retention (GRR) = (Beginning MRR − Contraction − Churned MRR) ÷ Beginning MRR (cannot exceed 100%)

- [ ] NRR and GRR are calculated on a fixed starting cohort, not including new customers.
- [ ] Monthly and annual retention are not mixed up.
- [ ] Cohort trends are reviewed in the [cohort retention starter](../templates/cohort-retention-starter.csv).

**Directional check:** NRR above 100% means expansion from existing customers outweighs losses; below 100% means the existing base is shrinking in revenue terms.

## 9. Burn and runway

Net burn = Cash out − cash in, per month (state whether one-off items are excluded)

Runway (months) = Cash balance ÷ Average monthly net burn

Burn multiple = Net burn ÷ Net new ARR (over the same period)

- [ ] Runway uses a realistic forward-looking burn, not only the best recent month.
- [ ] Cash balance excludes restricted or committed funds if relevant.
- [ ] Burn multiple is only interpreted when net new ARR is positive; it is not meaningful otherwise.

**Directional check:** a lower burn multiple generally means more efficient growth. What is reasonable depends heavily on stage and market conditions.

## 10. Final review

| Metric | Your value | Definition used | Notes / questions |
|---|---|---|---|
| Gross margin % | | | |
| CAC | | | |
| LTV | | | |
| LTV:CAC | | | |
| CAC payback (months) | | | |
| Logo retention | | | |
| Net revenue retention | | | |
| Runway (months) | | | |
| Burn multiple | | | |

- [ ] Every number can be traced back to source data.
- [ ] Anything that looks unusually good or bad has an explanation written down.
