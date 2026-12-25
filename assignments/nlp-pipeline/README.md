# NLP Pipeline Assignment

📄 [questions.pdf](questions.pdf) · design questions for an end-to-end NLP project

## End-to-end NLP pipeline

```mermaid
flowchart LR
    A[1 · Data Acquisition<br/>where does the data come from?] --> B[2 · Text Preparation]
    B --> C[3 · Feature Engineering]
    C --> D[4 · Modelling]
    D --> E[5 · Deployment]
    E -->|monitoring + new data| A
```

## Stage by stage

```mermaid
flowchart TD
    A[Data Acquisition] --> A1[Internal DB · public datasets ·<br/>APIs / scraping · augmentation]

    B[Text Preparation] --> B1[Cleaning:<br/>HTML, emojis, spelling]
    B --> B2[Basic preprocessing:<br/>tokenize, lowercase, stop words, stemming/lemmatization]
    B --> B3[Advanced:<br/>POS tagging, NER, parsing — if needed]

    C[Feature Engineering] --> C1[Bag of words · TF-IDF · n-grams]
    C --> C2[Word2Vec / embeddings]

    D[Modelling] --> D1[Choose algorithm:<br/>Naive Bayes → ML → deep learning]
    D --> D2[Intrinsic metrics:<br/>accuracy, precision, recall, F1]
    D --> D3[Extrinsic metrics:<br/>business KPI, user feedback]

    E[Deployment] --> E1[Serve as API / microservice]
    E --> E2[Monitor drift and performance]
    E --> E3[Update strategy: scheduled retraining]
```
