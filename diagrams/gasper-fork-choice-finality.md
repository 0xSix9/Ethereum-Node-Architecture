# Gasper: Fork Choice and Finality

## Distinct mechanisms

```mermaid
flowchart TB
  V[Validator attestations] --> H[Head vote: beacon_block_root]
  V --> C[Checkpoint vote: source and target]
  H --> L[LMD-GHOST]
  L --> HEAD[Current canonical head]
  C --> F[Casper FFG]
  F --> J[Justified checkpoint]
  F --> FIN[Finalized checkpoint]
  J --> L
```

## Simplified LMD-GHOST intuition

```mermaid
flowchart TD
  G[Justified checkpoint] --> A[Branch A]
  G --> B[Branch B]
  A --> A1[Child A1]
  A --> A2[Child A2]
  B --> B1[Child B1]
  A1 --> W1[Latest-message balance weight]
  A2 --> W2[Latest-message balance weight]
  B1 --> W3[Latest-message balance weight]
```

The fork-choice algorithm recursively selects the heaviest eligible subtree based on validator latest messages. A real implementation must also apply the full fork-choice specification, including proposer boost, equivocation handling, timing, and validity constraints.

Casper FFG uses supermajority links between source and target checkpoints to justify and finalize checkpoints. The diagram is a conceptual separation of roles, not executable pseudocode.

**Sources:** [Gasper overview](https://ethereum.org/en/developers/docs/consensus-mechanisms/pos/gasper/) and [Consensus Fork Choice specification](https://github.com/ethereum/consensus-specs/tree/master/specs/phase0/fork-choice.md).
