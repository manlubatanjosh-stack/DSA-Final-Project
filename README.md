## ATM Finite State Machine

```mermaid
stateDiagram-v2
    direction LR
    [*] --> P0

    P0 --> P1: Wrong PIN
    P1 --> P2: Wrong PIN
    P2 --> L: Wrong PIN

    P0 --> M: Correct PIN
    P1 --> M: Correct PIN
    P2 --> M: Correct PIN

    M --> M: Check Balance
    M --> W: Cash Out
    M --> [*]: Exit

    W --> C: Confirm (amount <= balance)
    W --> M: Confirm (amount > balance)
    C --> M: Done

    L --> [*]
```

```mermaid
stateDiagram-v2
    P0: P0 - Enter MPIN
    P1: P1 - Wrong PIN, 2 tries left
    P2: P2 - Last try, 1 try left
    L: L - Account locked
    M: M - Home menu
    W: W - Cash out
    C: C - Transaction complete
```


| Current state | Input | Next state | Output |
|---|---|---|---|
| P0 | Correct PIN | M | Welcome, balance shown |
| P0 | Wrong PIN | P1 | Wrong PIN, 2 tries left |
| P1 | Correct PIN | M | Welcome, balance shown |
| P1 | Wrong PIN | P2 | 1 try left |
| P2 | Correct PIN | M | Welcome, balance shown |
| P2 | Wrong PIN | L | Account Locked |
| M | Check Balance | M | Balance shown |
| M | Cash Out | W | Enter amount screen |
| M | Exit | End | Session ends |
| W | Confirm, amount <= balance | C | Cash Out Successful, new balance |
| W | Confirm, amount > balance | M | Insufficient balance |
| C | Done | M | Welcome, balance shown |
