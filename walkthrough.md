# Application Walkthrough: Agentic SQL Flow

This document outlines the logic flow of the `M2_UGL_2.py` script, which implements a reflective agentic workflow to generate and verify SQL queries.

## Flowchart

```mermaid
graph TD
    Start((Start)) --> Schema[Get Database Schema]
    
    subgraph "Phase 1: Initial Attempt"
    Schema --> Gene[Generate SQL V1]
    Gene --"LLM"--> SQL1[SQL Query V1]
    SQL1 --> Exec1[Execute SQL V1]
    Exec1 --"SQLite"--> Res1[Result V1 (DataFrame)]
    end

    subgraph "Phase 2: Reflection & Refinement"
    Res1 --> Refine[Refine SQL w/ Feedback]
    SQL1 --> Refine
    Schema --> Refine
    Refine --"LLM analyzes V1 + Result"--> SQL2[SQL Query V2]
    end

    subgraph "Phase 3: Final Execution"
    SQL2 --> Exec2[Execute SQL V2]
    Exec2 --"SQLite"--> Res2[Final Result (DataFrame)]
    end

    Res2 --> End((End))

    style Start fill:#f9f,stroke:#333
    style End fill:#f9f,stroke:#333
    style Gene fill:#bbf,stroke:#333
    style Refine fill:#bbf,stroke:#333
```

## Key Components

1.  **Generate SQL (V1)**: The LLM drafts a query based solely on the schema and question.
2.  **Execute V1**: The app runs the draft query. Often, this reveals logical errors (like negative sales numbers) that are hard to spot in text alone.
3.  **Reflection (V2)**: The LLM looks at the *actual output* of V1. If the numbers look wrong (e.g., negative totals) or the query failed, it corrects the SQL.
4.  **Execute V2**: The corrected query is run to produce the final answer.
