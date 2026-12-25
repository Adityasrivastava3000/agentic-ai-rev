# agentic-ai-rev

My PW Skills Data Science & Agentic AI assignments, one folder each, with flowcharts and concept maps for revision. The diagrams are written in Mermaid, so GitHub draws them right on each assignment's page.

## Learning path

```mermaid
flowchart LR
    subgraph Python
        A1[01 · Python fundamentals]
        A2[02 · Functions & OOP]
    end
    subgraph ML["Machine Learning"]
        A9[09 · SVM · Naive Bayes ·<br/>Decision Tree · Bagging]
        A11[11 · Boosting · PCA ·<br/>UMAP · KNN]
    end
    subgraph NLP["NLP & GenAI"]
        NP[NLP pipeline]
        A15[15 · Transformers &<br/>Generative AI]
    end
    subgraph LLM["LLM apps & Agentic AI"]
        A16[16 · LLMs · LangChain ·<br/>Vector DBs]
        A17[17 · RAG &<br/>Fine-tuning]
    end
    A1 --> A2 --> A9 --> A11 --> NP --> A15 --> A16 --> A17
```

## Assignments

| # | Topic | Files | Diagrams |
|---|---|---|---|
| 01 | Python Fundamentals & Data Structures (DS-AG-001) | [assignment](assignments/01-python-fundamentals/assignment.pdf) | [view](assignments/01-python-fundamentals/) |
| 02 | Python Functions & OOP (DS-AG-002) | [assignment](assignments/02-python-functions-oop/assignment.pdf) | [view](assignments/02-python-functions-oop/) |
| 09 | SVM, Naive Bayes, Decision Tree, Bagging | [questions](assignments/09-svm-naive-bayes-decision-tree/questions.pdf) · [answers](assignments/09-svm-naive-bayes-decision-tree/answers.pdf) | [view](assignments/09-svm-naive-bayes-decision-tree/) |
| 11 | Boosting, PCA, UMAP, KNN | [questions](assignments/11-boosting-pca-umap-knn/questions.pdf) · [answers](assignments/11-boosting-pca-umap-knn/answers.docx) | [view](assignments/11-boosting-pca-umap-knn/) |
| 15 | Transformers, Transfer Learning & Generative AI in NLP | [questions](assignments/15-transformers-generative-ai-nlp/questions.pdf) | [view](assignments/15-transformers-generative-ai-nlp/) |
| 16 | LLMs, LangChain, LlamaIndex, Vector DBs, Prompt Engineering | [questions](assignments/16-llms-langchain-vector-databases/questions.pdf) · [answers](assignments/16-llms-langchain-vector-databases/answers.pdf) | [view](assignments/16-llms-langchain-vector-databases/) |
| 17 | RAG & Fine-tuning | [questions](assignments/17-rag-and-fine-tuning/questions.pdf) · [answers v1](assignments/17-rag-and-fine-tuning/answers-v1.pdf) · [answers v2](assignments/17-rag-and-fine-tuning/answers-v2.pdf) | [view](assignments/17-rag-and-fine-tuning/) |
| — | NLP Pipeline design | [questions](assignments/nlp-pipeline/questions.pdf) | [view](assignments/nlp-pipeline/) |
