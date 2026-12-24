# Beacon Block Proposal

## Purpose

A block proposal is the process by which a validator selected for a slot publishes a signed Beacon block. The proposed block contains consensus data and an execution-related commitment or payload, depending on the active fork.

**Prerequisites:** Beacon Chain state, validator duties, [Engine API](../05-client-communication/engine-api.md), [Attestations](attestations.md), and the distinction between execution and consensus validity.

## Fork-aware proposal models

The block-proposal workflow is fork-dependent. Do not combine the pre-Gloas payload-in-block workflow and the Gloas bid / reveal workflow into one timeless sequence.

- **Current Mainnet model in the 24 December 2026 snapshot:** the Beacon block carries its execution payload. The CL coordinates local payload construction with the EL or uses an optional external builder workflow.
- **Gloas / ePBS model:** the Beacon block carries a signed execution payload bid. The corresponding execution payload envelope is revealed later under protocol-defined rules. This is live on Sepolia and Hoodi, not Mainnet at this snapshot.

See [Protocol and Fork Status](../protocol-status.md) and [Enshrined PBS](enshrined-proposer-builder-separation.md).

## Local payload-building path (pre-Gloas model)

At a high level, a validator's local node performs the following work:

1. The Consensus Client tracks the current state and proposer schedule.
2. The Validator Client obtains the proposal duty and signing data.
3. The Consensus Client coordinates execution payload construction with the Execution Client.
4. The Execution Client builds a candidate payload from its available transactions and the supplied payload attributes.
5. The Consensus Client assembles the Beacon block around the execution payload and relevant consensus operations.
6. The Validator Client signs the block-related object using the validator key or configured remote signer.
7. The Consensus Client publishes the signed Beacon block to consensus peers.

This is a conceptual sequence. Exact message exchange depends on the Engine API version and client architecture.

## Engine API payload construction

The CL provides fork-choice state and, when building a new payload, payload attributes through engine_forkchoiceUpdated. The EL may return a payload identifier. The CL later calls engine_getPayload with that identifier to retrieve the payload. See [Engine API Workflows](../05-client-communication/engine-api-workflows.md).

## Optional external proposer-builder separation

A validator may use external block-building infrastructure such as MEV-Boost. In that model, an external builder constructs a candidate execution payload and a relay mediates bids and payload delivery. MEV-Boost is middleware in the client ecosystem; it is not required by the base consensus protocol.

The external builder workflow changes who constructs the execution payload, but the resulting Beacon block still has to satisfy consensus rules and its execution payload must be valid. Builders and relays introduce additional trust, availability, censorship, and operational considerations.

For the roles and blinded-block workflow, see [Proposer-Builder Separation](proposer-builder-separation.md).

## Gloas / ePBS proposal path (testnet / future fork)

Under the Gloas design, the proposer selects a protocol-defined signed execution payload bid (or uses the self-build path), includes that bid in the Beacon block, and signs the block. The builder then reveals the corresponding execution payload envelope and associated data-column sidecars. PTC members assess timeliness and data availability, and Gloas fork choice tracks payload status.

This is not the same signing order as the external MEV-Boost blinded-block path. The exact bid validation, envelope matching, PTC deadlines, and parent-payload processing rules are specified by Gloas.

See [Enshrined PBS](enshrined-proposer-builder-separation.md) and the [Gloas sequence diagram](../diagrams/enshrined-pbs-gloas.md).

## What peers verify

Receiving peers process the block under consensus rules and validate the execution payload according to the active fork's EL–CL workflow. A correctly signed proposer message alone does not make an invalid execution payload valid or prove that associated data is available.

## Sources

- [Consensus Specifications](https://github.com/ethereum/consensus-specs)
- [Engine API Workflows](../05-client-communication/engine-api-workflows.md)
- [EIP-7732 — ePBS](https://eips.ethereum.org/EIPS/eip-7732)
- [Gloas Beacon Chain specification](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/gloas/beacon-chain.md)
- [Gloas Fork Choice specification](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/gloas/fork-choice.md)
- [Protocol and Fork Status](../protocol-status.md)
