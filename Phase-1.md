<div align="center">

# Phase 1 — Exploring the Data

### Household Characteristics, Vehicle Availability, and Travel Behaviour

[Home](Home) &nbsp;·&nbsp; [Phase 2](Phase-2) &nbsp;·&nbsp; [Phase 3](Phase-3)

</div>

---

## Purpose

Phase 1 established our dataset, research questions, and initial findings. We examined the Household, Vehicle, and Trip tables to understand their structure and identify patterns worth investigating.

---

## Dataset Structure

| Entity | Records | Selected attributes |
|---|---:|---:|
| **Household** | **129,696** | 14 |
| **Vehicle** | **256,115** | 12 |
| **Trip** | **923,572** | 12 |

We selected attributes relevant to household composition, income, vehicle availability, vehicle use, and travel behaviour.

---

## Original Research Questions

1. How accurately can household circumstances, traveller characteristics, trip purpose, and day of the week predict transportation mode?
2. Does including transportation mode, trip purpose, and day of the week improve trip-duration predictions compared with distance alone?
3. How does annual vehicle mileage vary with vehicle type, vehicle age, household worker count, and income?
4. How accurately can household characteristics classify households by vehicle ownership?
5. Can households be grouped into interpretable travel-day profiles?

---

## Data Preparation

We reviewed attribute definitions and measurement types using the NHTS codebook. Preparation included handling missing-response codes, converting numeric text, preserving valid zeros, and checking how records connect across tables.

For calendar-month calculations, we converted survey dates into a continuous month index. Sampling and percentile cutoffs were used where needed to make visualizations readable.

---

## Visual Exploration

| Visualization | Attribute or relationship examined |
|---|---|
| **Bar chart** | Transportation mode frequencies |
| **Pie chart** | Household income categories |
| **Histogram** | Trip distance |
| **Box plot** | Annual vehicle mileage |
| **Scatter plot** | Vehicle age and annual mileage |

---

## Main Findings

- Cars accounted for **42.98% of valid trip records**, making them the most frequently recorded transportation mode.
- The **$50,000–$74,999** category was the most common household income group.
- Trip distance was strongly right-skewed. The mean was **11.45 miles**, while the median was **3.45 miles**.
- Median self-reported annual vehicle mileage was **8,000 miles**.
- The vehicle-age scatter plot suggested that older vehicles generally had lower annual mileage, with substantial variation.

These findings describe the unweighted records included in each analysis.

---

## Connection to Phase 2

The exploratory work guided feature selection, cleaning decisions, and the choice to investigate household vehicle ownership through classification and clustering.

---

<div align="center">

[Continue to Phase 2 →](Phase-2)

**EECS 4412 · Data Mining**

Lassonde School of Engineering · York University

</div>