<div align="center">

# Phase 2 — Classification and Clustering

### Household Characteristics, Vehicle Availability, and Travel Behaviour

[Home](Home) &nbsp;·&nbsp; [Phase 1](Phase-1) &nbsp;·&nbsp; [Phase 3](Phase-3)

</div>

---

## Purpose

Phase 2 explored the structure of the data using PCA, predicted household vehicle ownership, and compared supervised classification with household clustering.

---

## Principal Component Analysis

We joined trip records with selected household attributes using `HOUSEID`.

The seven PCA inputs were trip distance, trip duration, traveller age, household size, household vehicle count, worker count, and driver count. After cleaning and standardization, **920,406 observations** remained. Note: corrected Dec 7, 2026 — originally six inputs; re-run with seven after Phase 2 feedback, adding driver count (DRVRCNT).

| Component | Explained variance |
|---|---:|
| **PC1** | 39.62% |
| **PC2** | 21.30% |
| **PC3** | 14.98% |
| **Total** | **75.9%** |

PC1 mainly reflected household composition and workforce characteristics, with driver count loading most strongly. PC2 was dominated by trip distance and duration. PC3 mainly reflected vehicle availability and traveller age.

---

## Vehicle Ownership Classification

We predicted four household vehicle ownership classes.

| Class | Meaning |
|---|---|
| **0** | No vehicles |
| **1** | One vehicle |
| **2** | Two vehicles |
| **3+** | Three or more vehicles |

The seven predictors were household size, driver count, worker count, income category, homeownership, number of young children, and urban classification.

After cleaning, **125,298 households** remained. We used a stratified 80/20 training/test split and five-fold cross-validation within the training set.

| Final model | Held-out test accuracy |
|---|---:|
| **Decision tree** | **68.28%** |
| **Categorical Naïve Bayes** | **67.28%** |

The decision tree used a maximum depth of 10. Categorical Naïve Bayes used `alpha = 0.1`. Both models were evaluated on the same **25,060 test households**, with confusion matrices and one-vs-rest ROC curves.

---

## Household Clustering

We applied k-means using the same seven household predictors. Numeric predictors were standardized, and nominal categories were one-hot encoded.

| Number of clusters | SSE |
|---:|---:|
| 3 | 413,388.26 |
| 4 | 360,377.71 |
| **5** | **323,705.25** |

Five clusters produced the lowest observed SSE. Increasing the number of clusters generally reduces SSE, so cluster interpretation remains important when assessing the usefulness of the grouping.

For a separate predictive comparison, clusters were mapped to their most frequent training-set vehicle class.

| Clustering model | Held-out mapped accuracy |
|---|---:|
| Three clusters | 51.50% |
| Four clusters | 55.62% |
| **Five clusters** | **61.46%** |

Both final classifiers achieved higher vehicle ownership prediction accuracy than the strongest clustering run.

---

## Progress on Research Objectives

Vehicle ownership classification directly addressed our fourth original question.

We refined the fifth question to match the household characteristics used in clustering.

> Can households be grouped into meaningful profiles based on household size, driver count, worker count, income category, homeownership, number of young children, and urban classification? How closely do these groups correspond to vehicle ownership classes?

The transportation-mode and regression questions remained areas for further modelling.

---

<div align="center">

[← Phase 1](Phase-1) &nbsp;·&nbsp; [Continue to Phase 3 →](Phase-3)

**EECS 4412 · Data Mining**

Lassonde School of Engineering · York University

</div>