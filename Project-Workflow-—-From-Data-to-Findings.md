```mermaid
flowchart TD
    classDef default fill:#e8edf3,color:#172033,stroke:#526176,stroke-width:2px
    classDef data fill:#dbeafe,color:#172554,stroke:#2563eb,stroke-width:2px
    classDef phase fill:#dcfce7,color:#14532d,stroke:#15803d,stroke-width:2px
    classDef result fill:#fef3c7,color:#78350f,stroke:#b45309,stroke-width:2px

    A["2017 National Household Travel Survey"]:::data
    A --> B["Household records"]:::data
    A --> C["Vehicle records"]:::data
    A --> D["Trip records"]:::data

    subgraph P1["Phase 1 — Explore"]
        direction TB
        E["Define research questions"]:::phase
        F["Clean data and inspect attributes"]
        G["Descriptive statistics"]
        H["Five visualizations"]
        E --> F
        F --> G
        F --> H
    end

    B --> E
    C --> E
    D --> E

    subgraph P2["Phase 2 — Model"]
        direction TB
        P2Start["Prepare data for each analysis"]:::phase

        I["PCA — Joined trip and household data"]
        J["Standardize seven numeric variables"]
        K["Retain three components"]
        L["75.9% variance explained"]:::result
        P2Start --> I
        I --> J --> K --> L

        M["Classification — Household records"]
        N["Four ownership classes — 0, 1, 2, 3+"]
        O["Stratified 80/20 split — 25,060 test households"]
        P["Five-fold cross-validation on training data"]
        Q["Fit final decision tree and Categorical Naive Bayes"]
        R["Test accuracy — 68.28% and 67.28%"]:::result
        P2Start --> M
        M --> N --> O --> P --> Q --> R

        S["Clustering — Household records"]
        S1["Scale numeric and encode nominal predictors"]
        T["K-means with k = 3, 4, 5"]
        U["Compare SSE and inspect profiles"]
        V["Separate test evaluation — 61.46% mapped accuracy for k = 5"]:::result
        P2Start --> S
        S --> S1 --> T --> U --> V

        P2End["Compare findings and review objectives"]:::phase
        L --> P2End
        R --> P2End
        V --> P2End
    end

    G --> P2Start
    H --> P2Start

    subgraph P3["Phase 3 — Mine patterns"]
        direction TB
        P3Start["Define association and sequential questions"]:::phase

        W["Association — Household transactions"]
        W1["Clean and categorize attributes"]
        X["FP-Growth"]
        Y["Five frequent itemsets and their support"]
        Z["Four rules and five measures for each top-confidence rule"]:::result
        P3Start --> W
        W --> W1 --> X --> Y --> Z

        AA["Sequential — Person travel days"]
        AA1["Clean trip purposes and validate trip positions"]
        AB["Group by HOUSEID and PERSONID"]
        AC["Order by TDTRPNUM"]
        AD["PrefixSpan"]
        AE["Two frequent patterns and two sequential rules"]:::result
        P3Start --> AA
        AA --> AA1 --> AB --> AC --> AD --> AE
    end

    P2End --> P3Start

    Z --> AF["Review all questions and hypotheses"]:::phase
    AE --> AF
    AF --> AG["Supported, contradicted and untested findings"]
    AG --> AH["Final report, code and data"]:::result

    style P1 fill:#f1f5f9,color:#172033,stroke:#64748b,stroke-width:2px
    style P2 fill:#f1f5f9,color:#172033,stroke:#64748b,stroke-width:2px
    style P3 fill:#f1f5f9,color:#172033,stroke:#64748b,stroke-width:2px

    linkStyle default stroke:#64748b,stroke-width:2px
```
---

[↑ Return to Home](Home)