# Transaction Flow

The diagram shows the common public-transaction path for the current Mainnet payload model in the 24 December 2026 snapshot. Private order flow and externally built payloads can bypass a node's public txpool, and local txpool admission is implementation-specific. Gloas / ePBS changes the proposal and payload-reveal path; see [Enshrined PBS](../03-consensus-layer/enshrined-proposer-builder-separation.md) and [Protocol and Fork Status](../protocol-status.md).

```mermaid
flowchart TD
  W[Wallet constructs and signs] --> RPC[Execution JSON-RPC]
  RPC --> V[EL decodes and validates]
  V -->|Reject| X[Not admitted]
  V -->|Accept by local policy| TP[Local transaction pool]
  TP <--> P2P[Execution peers - best-effort propagation]
  TP --> BUILD[Payload construction]
  BUILD --> EXEC[Ordered EVM execution]
  EXEC --> PAYLOAD[Execution payload commitments]
  PAYLOAD --> CL[CL includes payload in Beacon block]
  CL --> VALIDATE[Peers validate consensus and execution]
  VALIDATE --> FC[Fork choice]
  FC --> FINAL[Checkpoint finality over time]
```

## Key distinctions

- A local txpool is not a globally shared canonical mempool.
- RPC acceptance does not guarantee propagation or inclusion.
- Inclusion does not guarantee that the EVM call succeeded; inspect the receipt.
- A block's current canonical status is a consensus fork-choice result.
- Finality is a later checkpoint-level consensus result.

**Sources:** [Execution APIs](https://github.com/ethereum/execution-apis), [Execution Specs](https://github.com/ethereum/execution-specs), and [Ethereum ETH wire protocol](https://github.com/ethereum/network-specs/blob/master/execution/eth.md).
