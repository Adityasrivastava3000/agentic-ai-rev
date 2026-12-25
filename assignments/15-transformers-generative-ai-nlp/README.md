# Assignment 15 — Transformers, Transfer Learning and Generative AI in NLP

📄 [questions.pdf](questions.pdf) · 10 questions · 200 marks

## Concept map

```mermaid
flowchart TD
    A[Transformers & GenAI for NLP] --> T[Transformer architecture]
    A --> MT[Machine Translation]
    A --> G[Generative AI applications]
    A --> R[Responsible AI]

    T --> T1["Self-attention vs sequential RNNs (Q1)"]
    T --> T2["Encoder understands · decoder generates (Q2)"]
    T --> T3["Transfer learning + fine-tuning (Q10)"]

    MT --> M1["SMT — phrase tables, statistics (Q3)"]
    MT --> M2["NMT — encoder-decoder + attention (Q7)"]

    G --> G1["Poetry, stories, music, creative writing (Q4)"]
    G --> G2["Multimodal: text · image · audio · video (Q5)"]
    G --> G3["Hyper-personalisation (Q6)"]
    G --> G4["RL from feedback shapes behaviour (Q8)"]

    R --> R1["Bias in candidate screening, human-in-the-loop (Q9)"]
```

## RNN vs Transformer (Q1)

```mermaid
flowchart LR
    subgraph RNN["RNN — one token at a time · slow, forgets long context"]
        r1[w1] --> r2[w2] --> r3[w3] --> r4[w4]
    end
    subgraph TF["Transformer — all tokens at once · parallel, long-range attention"]
        t1[w1] <--> t2[w2]
        t2 <--> t3[w3]
        t3 <--> t4[w4]
        t1 <--> t3
        t1 <--> t4
        t2 <--> t4
    end
```

## Encoder-decoder translation with attention (Q2, Q7)

```mermaid
flowchart LR
    S[/English sentence/] --> TOK[Tokenize + embed<br/>+ positional encoding]
    TOK --> ENC[Encoder stack<br/>self-attention + feed-forward]
    ENC --> CTX[Contextual representations]
    CTX --> ATT[Cross-attention:<br/>focus on relevant source words]
    DEC[Decoder stack<br/>masked self-attention] --> ATT
    ATT --> OUT[Predict next French token]
    OUT -->|feed back| DEC
    OUT --> FR[/French sentence/]
    FR --> EVAL[Evaluate: BLEU · chrF · COMET<br/>+ human review]
```

## Building a support chatbot with transfer learning (Q10)

```mermaid
flowchart LR
    PT[Pre-trained Transformer<br/>knows general language] --> FT[Fine-tune on small<br/>labelled support data]
    FT --> BOT[Support chatbot]
    BOT --> MON[Monitor + collect feedback]
    MON -->|retrain| FT
    FT -.challenges.-> C1[Overfitting on small data]
    FT -.challenges.-> C2[Catastrophic forgetting / compute cost]
```
