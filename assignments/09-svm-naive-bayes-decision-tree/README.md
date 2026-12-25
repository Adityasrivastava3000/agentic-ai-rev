# Assignment 9 — SVM, Naive Bayes, Decision Tree, Bagging

📄 [answers.pdf](answers.pdf) · [questions.pdf](questions.pdf) · 10 questions · 200 marks

## Concept map

```mermaid
flowchart TD
    A[Classical ML Classifiers] --> SVM
    A --> NB[Naive Bayes]
    A --> DT[Decision Tree]
    A --> BG[Bagging]

    SVM --> S1["Hyperplane — decision boundary (Q1)"]
    SVM --> S2["Support vectors — points closest to the boundary"]
    SVM --> S3["Maximum margin — wider gap, better generalization"]
    SVM --> S4["Kernels — linear · polynomial · RBF for non-linear data (Q2)"]

    NB --> N1["Bayes: P(A|B) = P(B|A)·P(A) / P(B) (Q3)"]
    NB --> N2["Assumes features are independent"]
    NB --> N3["Gaussian NB on Iris (Q6)"]

    DT --> D1["Split on Gini / entropy · information gain"]
    DT --> D2["Overfits easily → prune (Q10)"]

    BG --> B1["Bootstrap samples → many trees → vote"]
    BG --> B2["Reduces variance, e.g. Random Forest"]
```

## Choosing an algorithm — telecom churn (Q7)

```mermaid
flowchart TD
    D[Churn dataset:<br/>charges, tenure, contract,<br/>internet type, payment] --> Q{Mixed numeric +<br/>categorical features?<br/>Need explainability?}
    Q -->|Yes| DT[Decision Tree ✅]
    Q -->|Text-like / independent features| NB[Naive Bayes]
    Q -->|Scaled numeric, clear margin| SVM[SVM]
    DT --> P[Preprocess:<br/>handle missing values,<br/>encode categories,<br/>train/test split]
    P --> E[Evaluate:<br/>confusion matrix · precision ·<br/>recall · F1 · ROC-AUC]
```

## Diagnosing and fixing overfitting (Q10)

```mermaid
flowchart LR
    M[Train 99.8% · Test 68%] --> O{Big train–test gap?}
    O -->|Yes| OF[Overfitting]
    OF --> F1[Limit max_depth]
    OF --> F2[Raise min_samples_split]
    OF --> F3[Raise min_samples_leaf]
    OF --> F4[Cost-complexity pruning]
    OF --> F5[Bagging / Random Forest]
    OF --> F6[Cross-validation · more data]
    F1 & F2 & F3 & F4 & F5 & F6 --> G[Better test accuracy]
```
