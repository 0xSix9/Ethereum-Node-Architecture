# Transaction Flow Diagram

```mermaid
sequenceDiagram
  participant W as Wallet
  participant E as Execution Client
  participant C as Consensus Client
  W->>E: eth_sendRawTransaction
  E->>E: Validate and add to txpool
  E-->>W: Transaction hash
  C->>E: Request execution payload
  E->>E: Select and execute transactions
  E-->>C: Execution payload
  C->>C: Include in consensus block
```

This diagram is simplified. Transaction gossip, transaction selection, and builder-related mechanisms involve additional details.
