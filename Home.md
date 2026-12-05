<div align="center">

# Household Characteristics, Vehicle Availability, and Travel Behaviour

### EECS 4412 · Data Mining

Lassonde School of Engineering · York University · Fall 2026

[Home](Home) &nbsp;·&nbsp; [Phase 1](Phase-1) &nbsp;·&nbsp; [Phase 2](Phase-2) &nbsp;·&nbsp; [Phase 3](Phase-3) &nbsp;·&nbsp; [Project Workflow](Project-Workflow-—-From-Data-to-Findings)

</div>

---

Welcome to our project wiki. We use the **2017 National Household Travel Survey (NHTS)** to investigate household characteristics, vehicle ownership, and daily travel behaviour.

Our analysis follows the project through three phases, from exploring the data to predicting vehicle ownership and discovering association rules and travel sequences.

## Explore the Project

| Phase | Focus | Methods |
|---|---|---|
| [Phase 1](Phase-1) | Understanding the dataset and defining research questions | Data cleaning, descriptive statistics, and visualization |
| [Phase 2](Phase-2) | Reducing dimensions, predicting vehicle ownership, and grouping households | PCA, decision trees, Categorical Naïve Bayes, and k-means |
| [Phase 3](Phase-3) | Discovering household associations and ordered travel patterns | FP-Growth and PrefixSpan |

---

## Results at a Glance

| Analysis | Result |
|---|---|
| Dimensionality reduction | Three principal components retained **76.66%** of the variance |
| Vehicle ownership classification | Decision tree test accuracy of **68.28%** |
| Household clustering | **Five clusters** produced the lowest SSE among the tested values |
| Household association | **97.11%** of households with two or more workers also had two or more drivers |
| Travel sequences | **Non-home-based → non-home-based** appeared in **36.25%** of analysed person sequences |

---

## Our Team

- **Shayan Rabiee**
- **Dylan Smith**
- **Hanifah Lameed**

---

## Dataset

We work with three related entities.

| Entity | What one record represents |
|---|---|
| **Household** | One surveyed household |
| **Vehicle** | One vehicle associated with a household |
| **Trip** | One recorded trip taken by a person |

`HOUSEID` connects households with vehicle and trip records. Within trip records, `HOUSEID` and `PERSONID` identify a person, while `TDTRPNUM` determines trip order.

---

## Project Resources

- [Source code and data](https://github.com/shayan26-SH/EECS-4412-Project)
- [Repository README](https://github.com/shayan26-SH/EECS-4412-Project/blob/main/README.md)
- [NHTS website](https://nhts.ornl.gov/)
- [2017 NHTS codebook](https://nhts.ornl.gov/media/2017/doc/codebook_v1.2.pdf)

---

<div align="center">

**EECS 4412 · Data Mining**

Lassonde School of Engineering · York University

</div>