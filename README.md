```mermaid
stateDiagram-v2
    direction LR
    [*] --> P0
    P0 --> P1: wrong
    P1 --> P2: wrong
    P2 --> L: wrong
    P0 --> M: correct
    P1 --> M: correct
    P2 --> M: correct
    L --> L: locked (final)
```

```mermaid
stateDiagram-v2
    direction LR
    [*] --> M
    M --> M: Check Balance
    M --> W: Cash Out
    M --> [*]: Exit
```

```mermaid
stateDiagram-v2
    direction LR
    W --> C: Confirm, amount within balance
    W --> M: Confirm, amount over balance (Insufficient balance)
    C --> M: Done
```

```mermaid
stateDiagram-v2
    direction LR
    [*] --> P0

    P0 --> P1: wrong
    P1 --> P2: wrong
    P2 --> L: wrong

    P0 --> M: correct
    P1 --> M: correct
    P2 --> M: correct

    M --> M: Check Balance
    M --> W: Cash Out
    M --> [*]: Exit

    W --> C: Confirm, amount within balance
    W --> M: Confirm, amount over balance (Insufficient balance)
    C --> M: Done
```

```mermaid
flowchart LR
    P0["P0"] --> S01["01 Enter MPIN"]
    P1["P1"] --> S02["02 Wrong PIN"]
    P2["P2"] --> S03["03 Last Try"]
    L["L"] --> S04["04 Locked"]
    M["M"] --> S05["05 Home Menu"]
    M --> S06["06 Balance"]
    W["W"] --> S07["07 Cash Out"]
    M --> S08["08 Insufficient"]
    C["C"] --> S09["09 Success"]
```
