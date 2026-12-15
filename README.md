```mermaid
%%{init: {'theme':'base','themeVariables':{'lineColor':'#007DFE','primaryTextColor':'#1A1A1A','fontFamily':'Arial'}}}%%
flowchart TD
    M["<b>M = (Q, Σ, δ, q0, F)</b><br/>ATM Finite State Machine"]

    Q["<b>Q: set of states</b><br/>P0, P1, P2, L, M, W, C, END"]
    S["<b>Σ: input alphabet</b><br/>correct, wrong, check, cashout,<br/>exit, confirm_ok, confirm_over, done"]
    D["<b>δ: Q × Σ → Q</b><br/>transition function"]
    Q0["<b>q0: start state</b><br/>P0"]
    F["<b>F: final states</b><br/>{ END }"]

    M --> Q
    M --> S
    M --> D
    M --> Q0
    M --> F

    style M fill:#007DFE,color:#ffffff,stroke:#0057B8,stroke-width:2px
    style Q fill:#E3F2FD,stroke:#007DFE
    style S fill:#E3F2FD,stroke:#007DFE
    style D fill:#E3F2FD,stroke:#007DFE
    style Q0 fill:#E3F2FD,stroke:#007DFE
    style F fill:#E3F2FD,stroke:#007DFE
```

```mermaid
%%{init: {'theme':'base','themeVariables':{'lineColor':'#007DFE','primaryTextColor':'#1A1A1A','fontFamily':'Arial'}}}%%
stateDiagram-v2
    direction LR
    [*] --> P0: q0

    P0 --> P1: δ(P0, wrong) = P1
    P1 --> P2: δ(P1, wrong) = P2
    P2 --> L: δ(P2, wrong) = L

    P0 --> M: δ(P0, correct) = M
    P1 --> M: δ(P1, correct) = M
    P2 --> M: δ(P2, correct) = M

    M --> M: δ(M, check) = M
    M --> W: δ(M, cashout) = W
    M --> END: δ(M, exit) = END

    W --> C: δ(W, confirm_ok) = C
    W --> M: δ(W, confirm_over) = M
    C --> M: δ(C, done) = M

    END --> [*]

    classDef start fill:#007DFE,color:#ffffff,stroke:#0057B8,stroke-width:2px
    classDef wrong fill:#E53935,color:#ffffff,stroke:#B71C1C,stroke-width:2px
    classDef last fill:#FFC107,color:#1A1A1A,stroke:#B38600,stroke-width:2px
    classDef locked fill:#9E9E9E,color:#ffffff,stroke:#616161,stroke-width:2px
    classDef menu fill:#007DFE,color:#ffffff,stroke:#0057B8,stroke-width:2px
    classDef cash fill:#E3F2FD,color:#1A1A1A,stroke:#007DFE,stroke-width:2px
    classDef done fill:#2E7D32,color:#ffffff,stroke:#1B5E20,stroke-width:2px
    classDef endst fill:#212121,color:#ffffff,stroke:#000000,stroke-width:2px

    class P0 start
    class P1 wrong
    class P2 last
    class L locked
    class M menu
    class W cash
    class C done
    class END endst
```
