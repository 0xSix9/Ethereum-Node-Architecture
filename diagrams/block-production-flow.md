# Block Production Flow

This diagram separates local payload construction from the optional external builder path in the pre-Gloas Mainnet model. The paths do not have identical signing order. Gloas / ePBS adds a distinct protocol-level bid / reveal / PTC path; see [Enshrined PBS — Gloas](enshrined-pbs-gloas.md). It is not the current Mainnet proposal model in the 24 December 2026 snapshot.

```mermaid
flowchart TD
  A[CL tracks Beacon state and proposer duty] --> B{Payload source}
  B -->|Local EL| C[CL calls forkchoiceUpdated with payload attributes]
  C --> D[EL builds candidate payload]
  D --> E[CL calls getPayload with payload ID]
  E --> F[CL assembles full Beacon block]
  F --> G[VC signs proposal]
  B -->|External builder via MEV-Boost| H[Builder submits bid to relay]
  H --> I[MEV-Boost returns blinded block header]
  I --> J[VC signs blinded Beacon block]
  J --> K[Signed blinded block submitted to relay]
  K --> L[Relay returns full execution payload]
  L --> M[Client reconstructs signed full Beacon block]
  G --> N[CL publishes signed Beacon block]
  M --> N
  N --> O[Peers validate consensus and execution]
  O --> P[Attestations update fork choice]
  P --> Q[Checkpoint justification and finality]
```

## Important caveats

- The local path uses the Engine API payload-building workflow.
- MEV-Boost is optional middleware. Its builder/relay API flow is separate from local Engine API payload construction.
- In the builder path, the proposer signs a blinded block before the relay returns the full payload; the signed full block is reconstructed from that payload and the signed blinded block.
- A proposer signature does not make an invalid execution payload valid.
- Fork choice and finality are separate stages.

**Sources:** [Engine API](https://github.com/ethereum/execution-apis/tree/main/src/engine), [Flashbots MEV-Boost](https://github.com/flashbots/mev-boost), and [Consensus Specifications](https://github.com/ethereum/consensus-specs).
