# Block Proposal

In Proof of Stake, a validator is selected as the proposer for each slot according to the protocol rules.

## Conceptual Flow

1. The Consensus Client follows the consensus state and identifies the proposer duty.
2. The Validator Client receives the relevant duty and signs the required message.
3. The proposer includes consensus data and an appropriate Execution Payload in the block.
4. The block is broadcast through the consensus network.
5. Other nodes validate it against both consensus and execution rules.

```mermaid
flowchart TD
  S[Slot begins] --> C[Consensus Client identifies proposer]
  C --> V[Validator Client signs proposal]
  V --> E[Execution payload prepared via EL]
  E --> B[Beacon block assembled]
  B --> N[Broadcast and validation]
```

## Scope of This Diagram

This diagram shows the basic flow. Payload selection, builders, and proposer-builder separation can make the actual process more complex.
