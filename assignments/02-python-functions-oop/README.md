# Assignment DS-AG-002 — Python Functions and Object-Oriented Programming

📄 [assignment.pdf](assignment.pdf) · 10 questions · 200 marks

## Concept map

```mermaid
flowchart TD
    A[Functions & OOP] --> F[Functions]
    A --> O[Object-Oriented Programming]

    F --> F1["function vs method — method is bound to an object (Q1)"]
    F --> F2["parameters (definition) vs arguments (call) (Q2)"]
    F --> F3["return — sends a value back to the caller (Q3)"]
    F --> F4["lambda — one-line anonymous function (Q10)"]

    O --> O1["Class = blueprint · Object = instance (Q6)"]
    O --> P[Four pillars]
    P --> P1["Encapsulation — bundle data + hide internals"]
    P --> P2["Abstraction — show only what matters"]
    P --> P3["Inheritance — child reuses parent (Q9)"]
    P --> P4[Polymorphism — same call, different behaviour]
    P1 -.compared in Q7.- P2
```

## Class design — `Person` and inheritance (Q8, Q9)

```mermaid
classDiagram
    class Person {
        +str name
        +int age
        +__init__(name, age)
        +display()
    }
    class Student {
        +str course
        +display()
    }
    Person <|-- Student : inherits
```

## How a function call runs (Q2–Q4)

```mermaid
flowchart LR
    C[Caller passes arguments] --> B[Bind to parameters]
    B --> X[Run function body]
    X --> R{return?}
    R -->|value| V[Value goes back to caller]
    R -->|none| N[Returns None]
```
