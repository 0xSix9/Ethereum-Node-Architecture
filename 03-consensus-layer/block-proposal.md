# Beacon Block Proposal

## Purpose

A block proposal is the process by which a validator selected for a slot publishes a signed Beacon block. The proposed block contains consensus data and an execution payload, which must satisfy the relevant consensus and execution rules.

**Prerequisites:** Beacon Chain state, validator duties, [Engine API](../05-client-communication/engine-api.md), and [Attestations](attestations.md).

## Local block-building path

At a high level, a validator's local node performs the following work:

1. The Consensus Client tracks the current state and proposer schedule.
2. The Validator Client obtains the proposal duty and signing data.
3. The Consensus Client coordinates execution payload construction with the Execution Client.
4. The Execution Client builds a candidate payload from its available transactions and the supplied payload attributes.
5. The Consensus Client assembles the Beacon block around the execution payload and relevant consensus operations.
6. The Validator Client signs the block-related object using the validator key or configured remote signer.
7. The Consensus Client publishes the signed Beacon block to consensus peers.

This is a conceptual sequence. The exact message exchange depends on the Engine API version and client architecture. In particular, payload construction is not the same Engine API workflow as validating a payload received from another node.

## Engine API payload construction

The CL provides fork-choice state and, when building a new payload, payload attributes through `engine_forkchoiceUpdated`. The EL may return a payload identifier. The CL later calls `engine_getPayload` with that identifier to retrieve the payload. See [Engine API Workflows](../05-client-communication/engine-api-workflows.md).

## Optional proposer-builder separation

A validator may use external block-building infrastructure such as MEV-Boost. In that model, an external builder constructs a candidate execution payload and a relay mediates bids and payload delivery. MEV-Boost is middleware in the client ecosystem; it is not required by the base consensus protocol.

The proposer-builder workflow changes who constructs the execution payload, but the resulting Beacon block still has to satisfy the consensus rules and its execution payload must be valid. External builders and relays introduce additional trust, availability, censorship, and operational considerations.

For the roles and blinded-block workflow, see [Proposer-Builder Separation](proposer-builder-separation.md).

## What peers verify

Receiving peers process the block under consensus rules and validate the execution payload through their EL. A correctly signed proposer message alone does not make an invalid execution payload valid.

## Diagram

```mermaid
flowchart TD
  A[Slot and proposer duty known] --> B[CL prepares proposal context]
  B --> C{External builder configured?}
  C -->|No| D[CL requests local EL payload]
  C -->|Yes| E[Builder / relay workflow]
  D --> F[Execution payload available]
  E --> F
  F --> G[Beacon block assembled]
  G --> H[Validator key signs proposal]
  H --> I[CL publishes signed Beacon block]
  I --> J[Peers validate consensus and execution]
```

## Further reading

- [Engine API Workflows](../05-client-communication/engine-api-workflows.md)
- [Proposer-Builder Separation](proposer-builder-separation.md)
- [MEV-Boost](https://github.com/flashbots/mev-boost)
- [Consensus Specifications](https://github.com/ethereum/consensus-specs)
