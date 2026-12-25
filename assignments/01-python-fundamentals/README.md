# Assignment DS-AG-001 — Python Fundamentals and Data Structures

📄 [assignment.pdf](assignment.pdf) · 10 questions · 200 marks

## Concept map

```mermaid
flowchart TD
    A[Python Fundamentals] --> B[Data Types]
    A --> C[Operators]
    A --> D[Control Flow]
    A --> E[Type Conversion]

    B --> B1{Mutable?}
    B1 -->|Yes| M[list · dict · set]
    B1 -->|No| IM[tuple · str · int · float]
    M --> L["list — ordered, duplicates OK (Q2)"]
    M --> DI["dict — key → value hash table (Q5, Q6)"]
    M --> S["set — unique, fast membership (Q9)"]
    IM --> T["tuple — changing an item raises TypeError (Q2)"]

    C --> C1["and · or · not (Q3)"]

    D --> D1["for — iterate a known sequence (Q7)"]
    D --> D2["while — repeat until a condition fails (Q7, Q8)"]
    D --> D3["if / elif / else (Q10)"]

    E --> E1["input() → int() / float() / bool() (Q4)"]
```

## Program flow — factorial with a while loop (Q8)

```mermaid
flowchart LR
    S([Start]) --> I[/Read n/]
    I --> V{n < 0?}
    V -->|Yes| ERR[/Print 'not defined'/] --> E([End])
    V -->|No| INIT[fact = 1, i = 1]
    INIT --> W{i <= n?}
    W -->|Yes| MUL[fact = fact × i<br/>i = i + 1] --> W
    W -->|No| OUT[/Print fact/] --> E
```

## Program flow — positive, negative or zero (Q10)

```mermaid
flowchart LR
    S([Start]) --> I[/Read number/]
    I --> P{num > 0?}
    P -->|Yes| POS[/Positive/]
    P -->|No| Z{num == 0?}
    Z -->|Yes| ZERO[/Zero/]
    Z -->|No| NEG[/Negative/]
```
