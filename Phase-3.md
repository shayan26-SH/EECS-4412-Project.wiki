<div align="center">

# Phase 3 — Association and Sequential Mining

### Household Characteristics, Vehicle Availability, and Travel Behaviour

[Home](Home) &nbsp;·&nbsp; [Phase 1](Phase-1) &nbsp;·&nbsp; [Phase 2](Phase-2)

</div>

---

## Purpose

Phase 3 extends the project by examining household characteristics that occur together and trip-purpose patterns that occur in order during a person’s travel day.

---

## Connection to Our Original Questions

Our original questions focused on classification, regression, and clustering.

Association mining extends the household ownership and household profile questions. Sequential mining extends our investigation of travel behaviour by examining ordered trip purposes.

---

## Method 1 — Association Analysis

### Research Question

Which combinations of household characteristics occur most frequently, and which association rules derived from them have the highest and lowest confidence?

### Data and Method

We used **125,320 cleaned household records**. Each household became a transaction containing categories for household size, driver count, worker count, income, vehicle ownership, and urban classification.

We used **FP-Growth** to identify the five most frequent itemsets containing at least two items. We generated rules from these itemsets and selected two with the highest confidence and two with the lowest confidence.

### Frequent Itemsets

| Itemset | Household count | Support |
|---|---:|---:|
| **Two or more drivers and urban-area classification** | **48,165** | **38.43%** |
| Two or more drivers and two household members | 45,905 | 36.63% |
| Two or more drivers and two vehicles | 40,248 | 32.12% |
| One driver and one household member | 36,564 | 29.18% |
| Two or more drivers and two or more workers | 36,304 | 28.97% |

### Selected Rules

| Rule | Confidence |
|---|---:|
| **Two or more workers → two or more drivers** | **97.11%** |
| One household member → one driver | 91.29% |
| Two or more drivers → two or more workers | 48.43% |
| Two or more drivers → two vehicles | 53.69% |

The highest-confidence rule showed that **97.11% of households with multiple workers also had multiple drivers**.

We evaluated the two highest-confidence rules using lift, leverage, conviction, cosine, and Jaccard.

---

## Method 2 — Sequential Analysis

### Research Question

What are the two most frequent ordered trip-purpose patterns, and which sequential rules derived from these patterns have the highest confidence?

### Data and Method

We used **923,371 retained trips belonging to 219,166 people**.

Trips were grouped by `HOUSEID` and `PERSONID` and ordered using `TDTRPNUM`. We used **PrefixSpan** to find frequent trip-purpose patterns containing at least two events.

Patterns preserve order and allow intervening trips. Each person contributes at most one count to a pattern’s support.

### Frequent Patterns

| Pattern | Person count | Support |
|---|---:|---:|
| **Non-home-based → non-home-based** | **79,443** | **36.25%** |
| Non-home-based → home-based shopping | 68,670 | 31.33% |

### Sequential Rules

| Rule | Confidence |
|---|---:|
| **Non-home-based → later non-home-based** | **61.92%** |
| Non-home-based → later home-based shopping | 53.52% |

Both rules use an antecedent present in **128,307 person sequences**.

The first rule means that 61.92% of people whose sequences contained a non-home-based trip recorded another non-home-based trip later in the day.

Home-based shopping includes travel between home and shopping activities in either direction. The category alone does not identify shopping as the destination.

---

## Interpretation and Scope

Association results describe co-occurrence among household characteristics. Sequential results describe event order within recorded travel days.

All reported supports use unweighted retained records. The findings describe the analysed sample, and the rules establish associations rather than causation.

The final objectives review brings together the original questions, the revised household profile question, and the new association and sequential questions, distinguishing supported findings from questions requiring further analysis.

---

<div align="center">

[← Phase 2](Phase-2) &nbsp;·&nbsp; [Project Workflow](Project-Workflow-—-From-Data-to-Findings) &nbsp;·&nbsp; [Return to Home](Home)

**EECS 4412 · Data Mining**

Lassonde School of Engineering · York University

</div>