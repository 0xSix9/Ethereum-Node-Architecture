# Block Production Flow

```mermaid
flowchart TD
  A[Slot begins] --> B[Consensus Client tracks proposer]
  B --> C[Validator Client signs proposal]
  C --> D[Execution Client prepares payload]
  D --> E[Consensus block assembled]
  E --> F[Block broadcast]
  F --> G[Peers validate consensus and execution]
  G --> H[Attestations and fork choice]
  H --> I[Checkpoint finality over time]
```

نمودار مفهومی است و تمام مراحل builderها، relayها و جزئیات نسخه‌های پروتکل را نمایش نمی‌دهد.