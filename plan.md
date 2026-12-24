# Plan: Basketlogic (Market Basket Association Rules)

## Objective

**Given:** A shopping basket.

**Produce:** suggested items with support, confidence and lift.

## Success criteria

- The targets under Evaluation below are met, or the shortfall is explained.
- A working deliverable: a small app where picking items shows recommendations and the rule behind each.
- Another person can reproduce the results from a clean clone.

## Phases

### Phase 0: Setup and data

- Create the environment and pin dependencies.
- Obtain the data from the sources in [info.md](info.md), read the licence terms and record versions.
- Note the known issues before modelling: UCI Online Retail: invoices from a UK online gift retailer. Rows need grouping into baskets by invoice.
- Fix the evaluation split and random seeds before training anything.

### Phase 1: Build baskets

Group by customer-date or invoice and normalise item names.

### Phase 2: Mine itemsets

Apriori and FP-Growth, comparing runtime and memory across support levels.

### Phase 3: Rank rules

Filter by lift and conviction and remove redundant rules.

### Phase 4: Recommend

Turn rules into a frequently-bought-together lookup with a popularity fallback.

### Phase 5: Package and write up

- Build the deliverable: a small app where picking items shows recommendations and the rule behind each.
- Add tests for data processing and evaluation code.
- Write up results, failure cases and limitations, and update the README with run instructions.

## Models to compare

Most-popular items, Apriori rules, FP-Growth rules, item co-occurrence similarity.

Start with the simplest option and keep each added piece of complexity only if it measurably helps.

## Evaluation

Hit-rate@k on held-out later baskets, plus coverage; must beat the popularity baseline.

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| Spurious high-lift rules from rare items | Set a minimum support count |
| Seasonal effects | Split by time and compare rules across periods |

## Tools

Python, mlxtend, pandas, Streamlit

## Progress

- [ ] Phase 0: Setup and data
- [ ] Phase 1: Build baskets
- [ ] Phase 2: Mine itemsets
- [ ] Phase 3: Rank rules
- [ ] Phase 4: Recommend
- [ ] Phase 5: Package and write up
