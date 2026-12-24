# Node Architecture Diagram

```mermaid
flowchart TB
  D[Wallets / dApps] --> J[Execution JSON-RPC]
  J --> EL[Execution Client]
  EL <-->|Engine API| CL[Consensus Client]
  CL <-->|Beacon API / Duties| VC[Optional Validator Client]
  EL --- EVM[EVM + Execution State]
  CL --- BC[Beacon Chain + Fork Choice]
  VC --> K[Validator Keys / Signer]
```

A Validator Client is not required for non-validator nodes. This diagram presents a conceptual view of the architecture.
