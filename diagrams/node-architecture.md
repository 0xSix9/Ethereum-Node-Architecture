# Node Architecture Diagram

```mermaid
flowchart TB
  D[Wallets / dApps] --> J[Execution JSON-RPC]
  J --> EL[Execution Client]
  EL <-->|Engine API| CL[Consensus Client]
  CL <-->|Beacon API / duties| VC[Optional Validator Client]
  EL --- EVM[EVM + Execution State]
  CL --- BC[Beacon Chain + Fork Choice]
  VC --> K[Validator Keys / Signer]
```

Validator Client برای نودهای غیر-Validator الزامی نیست. دیاگرام، معماری مفهومی را نشان می‌دهد.