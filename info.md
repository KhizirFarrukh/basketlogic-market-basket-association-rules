# Market Basket Association Rules

**Project name:** Basketlogic
**Category:** Unsupervised Learning
**Difficulty:** Beginner

## Overview

Mine frequent itemsets with Apriori and FP-Growth to surface product affinities, then rank rules by lift and conviction to drive a simple 'frequently bought together' recommender.

## Motivation

Knowing which items are bought together informs layouts, bundles and simple recommendations without any user profile.

## Problem definition

- **Input:** A shopping basket
- **Output:** suggested items with support, confidence and lift

## Data

A groceries transaction log and UCI Online Retail. Both need grouping rows into baskets.

- <https://www.kaggle.com/datasets/heeraldedhia/groceries-dataset>
- <https://archive.ics.uci.edu/dataset/352/online+retail>

## Approach

- **Build baskets:** Group by customer-date or invoice and normalise item names.
- **Mine itemsets:** Apriori and FP-Growth, comparing runtime and memory across support levels.
- **Rank rules:** Filter by lift and conviction and remove redundant rules.
- **Recommend:** Turn rules into a frequently-bought-together lookup with a popularity fallback.

**Models compared:** Most-popular items, Apriori rules, FP-Growth rules, item co-occurrence similarity.

## How success is measured

Hit-rate@k on held-out later baskets, plus coverage; must beat the popularity baseline.

## Challenges

- Spurious high-lift rules from rare items.
- Seasonal effects.

## Deliverable

A small app where picking items shows recommendations and the rule behind each.

## Technology

Python, mlxtend, pandas, Streamlit

## Possible extensions

- Network visualisation of product affinities.
