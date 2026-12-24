# Block Import and Chain Reorganization

This diagram connects EL and CL validation to fork choice. It is a conceptual Mainnet flow for the 24 December 2026 snapshot, not a client-specific call trace. Exact Engine API versions and payload fields are fork-dependent.

## 1. Import and validation

~~~mermaid
flowchart TD
  PEER["Consensus peer: signed Beacon block"] --> CL1["CL: locate parent and parent state"]
  CL1 --> CL2["CL: slot, ancestry and consensus checks"]
  CL2 --> DA["CL: PeerDAS data-availability checks"]
  DA -->|Unavailable / pending| WAIT["Queue or defer consideration"]
  DA -->|Available| BODY["CL: run Beacon state transition"]
  BODY --> NP["Engine API: engine_newPayloadVx"]
  NP --> EL1["EL: resolve execution parent and state"]
  EL1 --> EL2["EL: validate header and fork-specific fields"]
  EL2 --> EL3["EL: execute ordered transactions and system operations"]
  EL3 --> EL4["EL: recompute execution commitments"]
  EL4 --> STATUS{"Execution payload status"}
  STATUS -->|INVALID| BAD["Reject invalid payload branch"]
  STATUS -->|SYNCING| SYNC["Wait for required ancestry or state"]
  STATUS -->|ACCEPTED| PENDING["Known / preliminary acceptance; not fully validated"]
  STATUS -->|VALID| CL3["CL: complete block processing and store post-state"]
  CL3 --> FC["CL: update fork-choice store and compute head"]
  FC --> UPDATE["Engine API: forkchoiceUpdated(head, safe, finalized)"]
  UPDATE --> CANON["EL: follow the CL-selected execution head"]
  CANON --> RPC["Canonical execution state and RPC view"]
  FC --> FINAL["Casper FFG: checkpoint justification / finality"]
~~~

**Read carefully:** engine_newPayloadVx reports execution validation; it does not choose the Beacon head. engine_forkchoiceUpdatedVx communicates the CL-selected head and may also initiate payload construction. ACCEPTED is not equivalent to VALID. The response set for engine_forkchoiceUpdatedVx is narrower than the response set for engine_newPayloadVx.

## 2. A head reorganization

~~~mermaid
flowchart TB
  C["Common ancestor C"] --> A1["Old branch A1"]
  A1 --> A2["Old head A2"]
  C --> B1["Competing branch B1"]
  B1 --> B2["New head B2"]
  A2 -. "Previously selected" .-> OLD["CL previously selected A2"]
  B2 -. "Fork choice selects" .-> NEW["CL now selects B2"]
  NEW --> FCU["CL sends new execution head via Engine API"]
  FCU --> EL["EL changes canonical execution-chain view"]
  A1 -. "Non-canonical after reorg" .-> ORPHAN["Old-branch transactions / logs lose canonical inclusion"]
  ORPHAN --> REMOVE["Old logs: removed = true where subscription behavior is implemented"]
  B2 --> STATE["New-branch state and receipts become canonical"]
~~~

The old branch can be valid but non-canonical. The EL's internal rollback, cached-state selection, and re-execution strategy are implementation details; the externally important result is that canonical execution queries follow the head selected by the CL.

## 3. Independent questions

~~~mermaid
flowchart LR
  PAYLOAD["Execution payload"] --> EV["Execution validity"]
  BEACON["Beacon block"] --> CV["Consensus validity"]
  COLUMNS["Blob columns / sidecars"] --> DA["Data availability"]
  EV --> ELIGIBLE["Eligible candidate"]
  CV --> ELIGIBLE
  DA --> ELIGIBLE
  ELIGIBLE --> HEAD["Fork choice: canonical head"]
  HEAD --> FFG["Checkpoint finality"]
~~~

A block must satisfy the required validity and availability rules before it can be treated as a valid canonical candidate. Canonicality can still change before finality.

## Primary sources

- [Execution Specs — Osaka block transition](https://github.com/ethereum/execution-specs/blob/a7c0f8f66608c9c4d0f0a77a03abfdb3754adb58/src/ethereum/forks/osaka/fork.py)
- [Consensus Specs — Fulu block processing](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/fulu/beacon-chain.md)
- [Consensus Specs — Fulu fork choice](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/fulu/fork-choice.md)
- [Execution APIs — Engine API](https://github.com/ethereum/execution-apis/tree/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine)
- [Execution APIs — subscriptions](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/eth/subscribe.yaml)
