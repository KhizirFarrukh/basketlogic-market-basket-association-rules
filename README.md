# Basketlogic: Market Basket Association Rules

Mine frequent itemsets with Apriori and FP-Growth to surface product affinities, then rank rules by lift and conviction to drive a simple 'frequently bought together' recommender.

> **Status: planning.** This repository currently holds the project documentation. There is no code and there are no results yet.

## What it does

Knowing which items are bought together informs layouts, bundles and simple recommendations without any user profile.

| | |
|---|---|
| **Input** | A shopping basket |
| **Output** | suggested items with support, confidence and lift |
| **Category** | Unsupervised Learning |
| **Difficulty** | Beginner |

## Planned work

1. **Build baskets**
2. **Mine itemsets**
3. **Rank rules**
4. **Recommend**

The end product: a small app where picking items shows recommendations and the rule behind each.

## Data

A groceries transaction log and UCI Online Retail. Both need grouping rows into baskets.

- <https://www.kaggle.com/datasets/heeraldedhia/groceries-dataset>
- <https://archive.ics.uci.edu/dataset/352/online+retail>

Data is not stored in this repository. Download it into `data/` (git-ignored) and follow each source's licence and terms.

## Getting started

```bash
git clone <this-repository-url>
cd basketlogic-market-basket-association-rules
python -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
```

Run instructions will be added as the code is written.

**Planned stack:** Python, mlxtend, pandas, Streamlit

## Planned layout

```text
data/        raw and processed data (not committed)
notebooks/   exploration
src/         pipeline, training and evaluation code
tests/       unit tests
reports/     figures and written results
```

## Documentation

- [plan.md](plan.md): how the work will be done
- [info.md](info.md): full project description
