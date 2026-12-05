## Project Workflow

```mermaid
flowchart TD
    A["2017 National Household Travel Survey"] --> B["Household records"]
    A --> C["Vehicle records"]
    A --> D["Trip records"]

    B --> E["Phase 1 — Data exploration"]
    C --> E
    D --> E

    E --> F["Define research questions"]
    E --> G["Clean data and inspect attributes"]
    G --> H["Descriptive statistics and five visualizations"]

    F --> I["Phase 2 — Classification and clustering"]
    H --> I

    I --> J["PCA — Joined trip and household data"]
    I --> K["Classification — Household vehicle ownership"]
    I --> L["Clustering — Household profiles"]

    J --> M["Standardize six numeric variables"]
    M --> N["Retain three principal components"]
    N --> O["76.66% explained variance"]

    K --> P["Clean records and create four ownership classes"]
    P --> Q["Stratified 80/20 training and test split"]
    Q --> R["Five-fold cross-validation on training data"]
    R --> S["Train final decision tree and Categorical Naive Bayes"]
    S --> T["Evaluate on held-out test households"]
    T --> U["Accuracy, confusion matrices and ROC curves"]

    L --> V["Standardize numeric and encode nominal predictors"]
    V --> W["Run k-means with 3, 4 and 5 clusters"]
    W --> X["Compare SSE and inspect cluster profiles"]
    X --> Y["Compare training-fitted clustering with classifiers on test data"]

    O --> Z["Phase 3 — Association and sequential mining"]
    U --> Z
    Y --> Z

    Z --> AA["Association — Household transactions"]
    AA --> AB["Clean and categorize household attributes"]
    AB --> AC["FP-Growth — Five frequent itemsets"]
    AC --> AD["Support and four selected association rules"]
    AD --> AE["Confidence and five interest measures"]

    Z --> AF["Sequential — Person travel-day sequences"]
    AF --> AG["Clean trip purposes and validate trip positions"]
    AG --> AH["Group by HOUSEID and PERSONID"]
    AH --> AI["Order trips by TDTRPNUM"]
    AI --> AJ["PrefixSpan — Two frequent ordered patterns"]
    AJ --> AK["Pattern support and two sequential rules"]

    AE --> AL["Review all research questions and hypotheses"]
    AK --> AL
    AL --> AM["Report supported, contradicted and untested findings"]
    AM --> AN["Final reports, code, data and project documentation"]
```