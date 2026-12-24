# Learning Path: Ethereum Node Architecture

This path is dependency-aware. First build a correct mental model, then study execution, consensus, networking, client interfaces, and implementation details. The [Architecture Overview Map](diagrams/node-architecture.md) is the visual index for this repository.

> **Fork context:** read [Protocol and Fork Status](protocol-status.md) before studying a fork-specific feature. The general path distinguishes current Mainnet behavior from Glamsterdam testnet / future-Mainnet rules.

## Stage 0 — Required foundations

**Learn first:** blocks, transactions, hashes, signatures, accounts, Merkle proofs, peer-to-peer networking, and the EVM at a high level.

**Outcome:** understand why a blockchain needs both state transition and agreement on ordering.

Recommended material: [What Is an Ethereum Node?](01-node-overview/what-is-an-ethereum-node.md), [Glossary](glossary.md), and the introductory sections of the Ethereum developer docs.

## Stage 1 — The post-Merge node model

Read:
1. [Architecture Overview Map](diagrams/node-architecture.md)
2. [Node Architecture](01-node-overview/node-architecture.md)
3. [Node Types](01-node-overview/node-types.md)
4. [Protocol and Fork Status](protocol-status.md)

Understand:
- why an Ethereum node uses both an EL and a CL;
- why a Validator Client is optional and operationally distinct;
- why the Engine API, Execution JSON-RPC, and Beacon API are separate interfaces;
- why EL and CL have distinct peer networks;
- why execution validity, consensus validity, and data availability are separate questions.

**Checkpoint:** redraw the architecture map from memory and label every process, peer network, API boundary, and trust boundary.

## Stage 2 — Execution internals

Read:
1. [Execution Layer Overview](02-execution-layer/execution-layer-overview.md)
2. [Execution Clients](02-execution-layer/execution-clients.md)
3. [SNAP Protocol](02-execution-layer/snap-protocol.md) — understand authenticated snapshot transfer, pivot state, range proofs, and fork-aware catch-up.
4. [Execution JSON-RPC](05-client-communication/execution-json-rpc.md)
5. [Transaction Lifecycle](02-execution-layer/transaction-lifecycle.md)
6. [Transaction Pool](02-execution-layer/txpool.md)
7. [EVM Overview](02-execution-layer/evm-overview.md)
8. [State and Storage](02-execution-layer/state-and-storage.md)
9. [State Transition](02-execution-layer/state-transition.md)
10. [Block Import and Validation](02-execution-layer/block-import.md) — connect parent-state resolution, execution commitments, CL block processing, Engine API status, and canonicalization.
11. [Block-Level Access Lists and Parallel Execution](02-execution-layer/block-access-lists-and-parallel-execution.md) — read as Amsterdam / Glamsterdam testnet design, not current Mainnet behavior.

**Checkpoint:** explain how a signed transaction is admitted by one node, propagated, selected for a payload, executed in order, and reflected in the state root. Explain why txpool policy is not consensus and why a parallel implementation must preserve ordered execution semantics. Also explain how a new EL client obtains and verifies a recent state snapshot without treating peers as trusted authorities.

## Stage 3 — Consensus internals

Read:
1. [Consensus Layer Overview](03-consensus-layer/consensus-layer-overview.md)
2. [Beacon Chain](03-consensus-layer/beacon-chain.md)
3. [Proof of Stake](03-consensus-layer/proof-of-stake.md)
4. [Attestations](03-consensus-layer/attestations.md)
5. [Fork Choice and Gasper](03-consensus-layer/fork-choice.md)
6. [Finality](03-consensus-layer/finality.md)
7. [Chain Reorganizations](03-consensus-layer/chain-reorganizations.md) — trace a head change across CL fork choice, Engine API, EL canonical state, receipts, and logs.
8. [Sync Committees](03-consensus-layer/sync-committees.md)
9. [Block Proposal](03-consensus-layer/block-proposal.md)
10. [External PBS and MEV-Boost](03-consensus-layer/proposer-builder-separation.md)
11. [Enshrined PBS / Gloas](03-consensus-layer/enshrined-proposer-builder-separation.md) — testnet / future-fork model.

**Checkpoint:** distinguish head selection from checkpoint finality. Explain what an ordinary attestation votes for, how PTC payload attestations differ, and how ePBS separates the bid from the later payload reveal.

## Stage 4 — Interfaces and cross-client workflows

Read:
1. [Engine API](05-client-communication/engine-api.md)
2. [Engine API Workflows](05-client-communication/engine-api-workflows.md)
3. [Execution–Consensus Communication](05-client-communication/execution-consensus-communication.md)
4. [Beacon API](05-client-communication/beacon-api.md)

**Checkpoint:** draw separate payload-building and payload-validation diagrams. Explain which interface a wallet, Validator Client, and Consensus Client use. For Gloas, distinguish consensus bid / envelope networking from the local Engine API.

## Stage 5 — P2P networking and data availability

Read:
1. [Networking Overview](07-networking/overview.md)
2. [Execution Network](07-networking/execution-network.md)
3. [Consensus Network](07-networking/consensus-network.md)
4. [PeerDAS and Data Availability](07-networking/peer-das-and-data-availability.md)
5. [Discovery and Peer Management](07-networking/discovery-and-peer-management.md)

**Checkpoint:** describe transport, discovery, gossip, and request/response without conflating EL and CL networks. Explain the difference between custody, sampling, KZG cell verification, and reconstruction.

## Stage 6 — Validator and node operations

Read:
1. [Validator Overview](04-validator-client/validator-overview.md)
2. [Validator Lifecycle](04-validator-client/validator-lifecycle.md)
3. [Validator Operations](04-validator-client/validator-operations.md)
4. [Node Synchronization](06-node-operation/node-synchronization.md)
5. [Full Node](06-node-operation/full-node.md)
6. [Archive Node](06-node-operation/archive-node.md)
7. [Light Client](06-node-operation/light-client.md)
8. [Node Security](06-node-operation/node-security.md)
9. [Monitoring and Operations](06-node-operation/monitoring-and-operations.md)

**Checkpoint:** reason about weak-subjectivity checkpoints, slashing risks, JWT boundaries, RPC exposure, data retention, PeerDAS availability monitoring, and client health.

## Focused learning tracks

The general stages provide shared foundations. Choose a focused route based on the questions you want to answer. Both tracks begin with the [Architecture Overview Map](diagrams/node-architecture.md).

### Track A: Smart Contract Developer

**Goal:** understand the node infrastructure that applications depend on, especially transaction submission, execution, state, and confirmation assumptions.

1. [Architecture Overview Map](diagrams/node-architecture.md) — identify the major boundaries.
2. [What Is an Ethereum Node?](01-node-overview/what-is-an-ethereum-node.md) — distinguish a node, a client, and a validator.
3. [Node Architecture](01-node-overview/node-architecture.md) — understand EL, CL, APIs, and P2P boundaries.
4. [Execution JSON-RPC](05-client-communication/execution-json-rpc.md) — learn how wallets and dApps query a node and submit signed transactions.
5. [Transaction Lifecycle](02-execution-layer/transaction-lifecycle.md) — trace a transaction from submission through inclusion and execution.
6. [Transaction Pool](02-execution-layer/txpool.md) — understand local admission, propagation, replacement, and why a txpool is not global.
7. [EVM Overview](02-execution-layer/evm-overview.md), [State Transition](02-execution-layer/state-transition.md), and [Block Import and Validation](02-execution-layer/block-import.md) — connect ordered execution, block commitments, and execution validity.
8. [State and Storage](02-execution-layer/state-and-storage.md) — understand state roots, account/storage commitments, and proofs.
9. [Engine API Workflows](05-client-communication/engine-api-workflows.md) — distinguish payload construction from payload validation.
10. [Beacon Chain](03-consensus-layer/beacon-chain.md) and [Block Proposal](03-consensus-layer/block-proposal.md) — understand how execution payload data becomes part of a Beacon proposal under the relevant fork.
11. [Fork Choice and Finality](03-consensus-layer/fork-choice.md), [Finality](03-consensus-layer/finality.md), and [Chain Reorganizations](03-consensus-layer/chain-reorganizations.md) — reason about canonical head, head changes, and finalized checkpoints.
12. [PeerDAS](07-networking/peer-das-and-data-availability.md) — understand why blob-data availability is distinct from execution success.
13. [Protocol Status](protocol-status.md) — identify which assumptions differ between Mainnet and upcoming forks.

**Checkpoint project:** trace one signed transaction from JSON-RPC submission to receipt, then explain what additional consensus evidence is needed before treating its containing block as finalized. For a blob transaction, identify the data-availability path separately from execution.

### Track B: Smart Contract Security Researcher

**Goal:** understand node, API, protocol, and infrastructure trust assumptions that can affect data and execution observed by smart contracts and DeFi applications.

1. [Architecture Overview Map](diagrams/node-architecture.md) and [Node Architecture](01-node-overview/node-architecture.md) — identify all processes, APIs, peer networks, and trust boundaries.
2. [Node Security](06-node-operation/node-security.md) — map RPC exposure, Engine API authentication, validator-key custody, host security, and operational controls.
3. [Execution JSON-RPC](05-client-communication/execution-json-rpc.md) and [Beacon API](05-client-communication/beacon-api.md) — distinguish provider responses from independently verified data and identify privileged endpoints.
4. [Engine API](05-client-communication/engine-api.md) and [Execution–Consensus Communication](05-client-communication/execution-consensus-communication.md) — understand the local EL–CL trust boundary and execution-status handling.
5. [Transaction Pool](02-execution-layer/txpool.md), [Transaction Lifecycle](02-execution-layer/transaction-lifecycle.md), and [Block Proposal](03-consensus-layer/block-proposal.md) — study local admission policy, propagation, replacement, ordering, and private order flow.
6. [External PBS](03-consensus-layer/proposer-builder-separation.md) and [ePBS](03-consensus-layer/enshrined-proposer-builder-separation.md) — compare relay trust with protocol-level bid, reveal, timeliness, and payment rules.
7. [PeerDAS and Data Availability](07-networking/peer-das-and-data-availability.md) — study sampling assumptions, peer diversity, sidecar validation, and availability failures.
8. [Execution Clients](02-execution-layer/execution-clients.md), [State Transition](02-execution-layer/state-transition.md), [Block Import](02-execution-layer/block-import.md), [State and Storage](02-execution-layer/state-and-storage.md), and [Block Access Lists](02-execution-layer/block-access-lists-and-parallel-execution.md) — compare deterministic rules with client-specific implementation and dependency handling.
9. [Fork Choice](03-consensus-layer/fork-choice.md), [Chain Reorganizations](03-consensus-layer/chain-reorganizations.md), [Finality](03-consensus-layer/finality.md), and [Attestations](03-consensus-layer/attestations.md) — reason about head selection, reorganization, finality, and PTC assumptions.
10. [Execution Network](07-networking/execution-network.md) and [Consensus Network](07-networking/consensus-network.md) — study discovery, message validation, gossip, peer scoring, and resource-exhaustion surfaces.
11. [Validator Operations](04-validator-client/validator-operations.md), [Node Synchronization](06-node-operation/node-synchronization.md), [Light Client](06-node-operation/light-client.md), and [Monitoring](06-node-operation/monitoring-and-operations.md) — study signing authority, weak subjectivity, proof authentication, and operational failure modes.

**Checkpoint project:** choose one trust boundary (RPC, Engine API, P2P, PeerDAS, builder / relay, or validator signing). Document the asset, caller, assumptions, validation point, failure mode, and potential application-level consequence, with primary-source and client-version references.

**Coverage note:** these chapters establish architectural and security foundations. They are not a complete attack catalogue, formal threat model for every client, or a set of exploit labs. Treat those as separate work rather than assuming the current documentation covers them.

## Stage 7 — Real implementation study

Choose one EL and one CL, then compare their implementation with the normative specifications.

Suggested starting points:
- EL: [Geth](https://github.com/ethereum/go-ethereum) or [Reth](https://github.com/paradigmxyz/reth)
- CL: [Lighthouse](https://github.com/sigp/lighthouse) or [Prysm](https://github.com/OffchainLabs/prysm)

For each implementation study:
1. Pin the exact release tag or commit.
2. Locate the relevant API handler, state transition, networking, fork-choice, PeerDAS, or payload-processing component.
3. Trace a real call or message from input to state change.
4. Compare behavior to the fork-specific specification.
5. Record where the implementation adds caching, concurrency, persistence, or operational policy.

**Final project:** trace one transaction from JSON-RPC submission through local pool admission, peer propagation, payload construction, EVM execution, Beacon proposal, fork choice, and finality. Then trace a blob transaction's data-availability path and compare the Mainnet payload model with the Gloas testnet bid / reveal model. Document each cross-client boundary and the evidence for each step.
