# Assignment 17 — RAG and Fine-Tuning

📄 [questions.pdf](questions.pdf) · answers: [answers-v1.pdf](answers-v1.pdf) · [answers-v2.pdf](answers-v2.pdf) · 10 questions · 200 marks

## Concept map

```mermaid
flowchart TD
    A[Adapting LLMs to your data] --> RAG[RAG — give the model knowledge]
    A --> FT[Fine-tuning — change the model's behaviour]

    RAG --> R1["Why: stale knowledge, hallucination, private data (Q1)"]
    RAG --> R2["Pipeline: index → retrieve → augment → generate (Q2)"]
    RAG --> R3["Hybrid search = BM25 keywords + semantic vectors (Q3)"]

    FT --> F1["LoRA — train small low-rank matrices, freeze base (Q4)"]
    FT --> F2["Domain-adaptive training on in-domain text (Q5)"]
    FT --> F3["RLHF reward model scores answers (Q6)"]
```

## The RAG pipeline (Q2)

```mermaid
flowchart LR
    subgraph Indexing["Stage 1 — indexing (once)"]
        D[(PDFs, manuals, pages)] --> C[Chunk<br/>few hundred words + overlap]
        C --> E[Embedding model]
        E --> V[(Vector DB<br/>FAISS · Chroma · Pinecone)]
    end
    subgraph Query["Stage 2 — every question"]
        Q[/User question/] --> QE[Embed question<br/>same model]
        QE --> S[Similarity search<br/>top 3–5 chunks]
        V --> S
        S --> P[Prompt = question + chunks<br/>'answer only from context']
        P --> L[LLM writes answer]
        L --> A[/Answer + source/]
    end
```

## Hybrid search (Q3)

```mermaid
flowchart LR
    Q[Query] --> K[Keyword search<br/>BM25]
    Q --> S[Semantic search<br/>embeddings]
    K --> F[Fuse scores<br/>e.g. reciprocal rank fusion]
    S --> F
    F --> R[Rerank → final top-k]
```

## Debugging a wrong RAG answer — "60% vs 75% attendance" (Q7)

```mermaid
flowchart TD
    W[Bot says 60%, handbook says 75%] --> X{Retriever returns<br/>irrelevant chunks}
    X --> C1[Rule split across chunks]
    X --> C2[Other '60%' rule looks similar]
    X --> C3[Old handbook version indexed]
    X --> C4[Wording mismatch:<br/>'final exam' vs 'end semester']
    X --> C5[Bad PDF/table extraction]
    C1 & C2 & C3 & C4 & C5 --> FIX[Fixes]
    FIX --> F1[Section-aware chunks + heading + 10–20% overlap]
    FIX --> F2[Hybrid search + reranker]
    FIX --> F3[Metadata filters: version, source]
    FIX --> F4[Better / domain embeddings]
    F1 & F2 & F3 & F4 --> T[Test: labelled question set,<br/>recall@k · MRR before vs after]
```

## RAG or fine-tuning? (Q8, Q9)

```mermaid
flowchart TD
    N{What does the requirement need?} -->|Latest / changing facts| RAG[RAG]
    N -->|Consistent tone & style| FT[Fine-tuning]
    N -->|Domain terminology| FT
    N -->|Both| BOTH[Fine-tune for tone + RAG for facts ✅]
    FT -.->|Retrain on every product change = slow & costly| RAG
```

## Domain-adapting an LLM for legal text (Q10)

```mermaid
flowchart LR
    U[(50k unlabeled<br/>legal documents)] --> DAPT[Continued pre-training<br/>learn legal vocabulary]
    DAPT --> SFT[Supervised fine-tuning]
    QA[(5k legal Q&A pairs)] --> SFT
    SFT --> PEFT{Full FT or PEFT?}
    PEFT -->|cheaper, less forgetting| LORA[LoRA / QLoRA ✅]
    LORA --> EV[Evaluate: held-out Q&A,<br/>expert review, compare with base model]
```
