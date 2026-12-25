# Assignment 11 — Boosting, PCA, UMAP and KNN

📄 [questions.pdf](questions.pdf) · [answers.docx](answers.docx) · 10 questions · 200 marks

## Concept map

```mermaid
flowchart TD
    A[Assignment 11] --> B[Boosting]
    A --> DR[Dimensionality Reduction]
    A --> K[KNN]

    B --> B1["Sequential weak learners, each fixes previous errors (Q1)"]
    B --> B2["vs Bagging: parallel, independent, reduces variance"]
    B --> B3[AdaBoost · Gradient Boosting · XGBoost · LightGBM]

    DR --> D1["Why: curse of dimensionality, noise, speed, visualisation (Q2)"]
    DR --> PCA["PCA — linear, keep directions of max variance (Q3)"]
    DR --> UMAP["UMAP — non-linear, preserves local + global structure (Q4)"]

    K --> K1["Lazy learner — no training, all work at prediction (Q5)"]
    K --> K2["Distance-based → feature scaling is essential (Q6)"]
    K --> K3["Choose K by train vs test accuracy (Q8)"]
```

## Bagging vs boosting (Q1)

```mermaid
flowchart LR
    subgraph Bagging["Bagging — parallel"]
        D1[(Data)] --> S1[Bootstrap 1] --> M1[Model 1]
        D1 --> S2[Bootstrap 2] --> M2[Model 2]
        D1 --> S3[Bootstrap 3] --> M3[Model 3]
        M1 & M2 & M3 --> V1[Equal vote / average]
    end
    subgraph Boosting["Boosting — sequential"]
        D2[(Data)] --> W1[Weak model 1]
        W1 -->|upweight errors| W2[Weak model 2]
        W2 -->|upweight errors| W3[Weak model 3]
        W1 & W2 & W3 --> V2[Weighted vote]
    end
```

## PCA workflow — breast cancer dataset (Q7)

```mermaid
flowchart LR
    L[Load dataset<br/>30 features] --> S[StandardScaler]
    S --> P[Fit PCA]
    P --> EV[Explained variance ratio]
    EV --> R[Keep top components<br/>e.g. 2 for plotting]
    R --> C[Train classifier]
    C --> CMP[Compare accuracy:<br/>original vs reduced]
```

## Picking K in KNN (Q8)

```mermaid
flowchart TD
    T[Scale features] --> LOOP[For K = 1 … 20]
    LOOP --> TR[Train accuracy]
    LOOP --> TE[Test accuracy]
    TR & TE --> PLOT[Plot both curves]
    PLOT --> Q{Where is test accuracy highest<br/>and the gap smallest?}
    Q --> KOPT[Optimal K]
    Q -.small K.-> OV[Overfitting]
    Q -.large K.-> UN[Underfitting]
```

## Choosing a model for the scenario (Q9, Q10)

```mermaid
flowchart TD
    S{Scenario} -->|Fintech: 500 features,<br/>2M rows, imbalanced| F
    S -->|Cancer: 30 features,<br/>explainability matters| C

    F --> F1[PCA ✅ cut features + noise]
    F --> F2[KNN ❌ too slow at 2M rows]
    F --> F3[XGBoost / LightGBM ✅<br/>scale_pos_weight for imbalance]
    F --> F4[Lower cost: feature selection,<br/>hist method, sampling, GPU]

    C --> C1[PCA ❌ hides meaningful features]
    C --> C2[Boosting ✅ + SHAP for explanations]
    C --> C3[KNN ⚠️ works but sensitive to scale/outliers]
```
