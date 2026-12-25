# Assignment 16 — LLMs, LangChain, LlamaIndex, Vector Databases, ChromaDB, Prompt Engineering

📄 [answers.pdf](answers.pdf) · [questions.pdf](questions.pdf) · 10 questions · 200 marks

> Saved as `Assignment16.pdf`. The PW question sheet itself is headed **Assignment 15** (it shares that number with the Transformers assignment).

## Concept map

```mermaid
flowchart TD
    A[Building LLM Apps] --> LLM[Large Language Models]
    A --> VDB[Vector Databases]
    A --> FW[Frameworks]
    A --> PE[Prompt Engineering]

    LLM --> L1["Transformer trained on huge text (Q1)"]
    LLM --> L2["Training vs inference (Q2)"]

    VDB --> V1["Store embeddings, search by meaning (Q3)"]
    VDB --> V2["ChromaDB record = document + embedding + metadata + ID (Q9)"]
    VDB --> V3["Cosine similarity ranking (Q8)"]

    FW --> F1["LangChain — chains, agents, tools (Q4, Q10)"]
    FW --> F2["LlamaIndex — indexing + retrieval over your data"]

    PE --> P1["Role prompting (Q5)"]
    PE --> P2["Zero-shot vs few-shot (Q6)"]
```

## Training vs inference (Q2)

```mermaid
flowchart LR
    subgraph Training["Training — once, very expensive"]
        T1[Collect + clean text] --> T2[Tokenize]
        T2 --> T3[Predict next token]
        T3 --> T4[Measure loss]
        T4 --> T5[Backpropagation<br/>update weights]
        T5 --> T3
    end
    subgraph Inference["Inference — every request"]
        I1[User prompt] --> I2[Tokenize]
        I2 --> I3[Forward pass<br/>frozen weights]
        I3 --> I4[Sample next token]
        I4 -->|repeat| I3
        I4 --> I5[Response]
    end
    Training -->|trained weights| Inference
```

## PDF chatbot with LangChain (Q7)

```mermaid
flowchart LR
    PDF[(Company PDFs)] --> L[PyPDFLoader /<br/>DirectoryLoader]
    L --> S[RecursiveCharacterTextSplitter<br/>~1000 chars, 100–200 overlap]
    S --> E[Embeddings<br/>OpenAI / HuggingFace]
    E --> V[(Chroma / FAISS)]
    Q[/User question/] --> R[Retriever<br/>as_retriever, top-k]
    V --> R
    R --> P[Prompt template<br/>context + question]
    P --> G[LLM generates answer]
    G --> A[/Answer + sources/]
```

## Similarity search in a vector DB (Q8)

```mermaid
flowchart LR
    Q[Query] --> QE[Query embedding]
    QE --> C{Cosine similarity<br/>with each stored vector}
    C --> D1[Doc A score]
    C --> D2[Doc B score]
    C --> D3[Doc C score]
    D1 & D2 & D3 --> R[Rank highest first → return top-k]
```
