# Learning Path: Ethereum Node Architecture

This path is dependency-aware. First build a correct mental model, then study the execution, consensus, networking, and implementation details. The [Architecture Overview Map](diagrams/node-architecture.md) is the visual index for the repository: read its numbered regions before diving into the detailed chapters.

## Stage 0 — Required foundations

**Learn first:** blocks, transactions, hashes, signatures, accounts, Merkle proofs, peer-to-peer networking, and the EVM at a high level.

**Outcome:** understand why a blockchain needs both state transition and agreement on ordering.

Recommended material: [What Is an Ethereum Node?](01-node-overview/what-is-an-ethereum-node.md), [Glossary](glossary.md), and the introductory sections of the Ethereum developer docs.

## Stage 1 — The post-Merge node model

Read:
1. [Architecture Overview Map](diagrams/node-architecture.md)
2. [Node Architecture](01-node-overview/node-architecture.md)
3. [Node Types](01-node-overview/node-types.md)

Understand:
- why an Ethereum node uses both an EL and a CL;
- why a validator client is optional and operationally distinct;
- why the Engine API, Execution JSON-RPC, and Beacon API are separate interfaces;
- why EL and CL have distinct peer networks;
- why execution validity and consensus validity are separate checks.

**Checkpoint:** redraw the architecture map from memory and label every process, peer network, API boundary, and trust boundary.

## Stage 2 — Execution internals

Read:
1. [Execution Layer Overview](02-execution-layer/execution-layer-overview.md)
2. [Execution Clients](02-execution-layer/execution-clients.md)
3. [Execution JSON-RPC](05-client-communication/execution-json-rpc.md)
4. [Transaction Lifecycle](02-execution-layer/transaction-lifecycle.md)
5. [Transaction Pool](02-execution-layer/txpool.md)
6. [EVM Overview](02-execution-layer/evm-overview.md)
7. [State and Storage](02-execution-layer/state-and-storage.md)
8. [State Transition](02-execution-layer/state-transition.md)

**Checkpoint:** explain how a signed transaction is admitted by one node, propagated, selected for a payload, executed in order, and reflected in the state root. Explain why txpool policy is not consensus.

## Stage 3 — Consensus internals

Read:
1. [Consensus Layer Overview](03-consensus-layer/consensus-layer-overview.md)
2. [Beacon Chain](03-consensus-layer/beacon-chain.md)
3. [Proof of Stake](03-consensus-layer/proof-of-stake.md)
4. [Attestations](03-consensus-layer/attestations.md)
5. [Fork Choice and Gasper](03-consensus-layer/fork-choice.md)
6. [Finality](03-consensus-layer/finality.md)
7. [Sync Committees](03-consensus-layer/sync-committees.md)
8. [Block Proposal](03-consensus-layer/block-proposal.md)
9. [Proposer-Builder Separation](03-consensus-layer/proposer-builder-separation.md)

**Checkpoint:** distinguish head selection from checkpoint finality. Explain what an attestation votes for and how validator messages contribute to the fork-choice and finality mechanisms.

## Stage 4 — Interfaces and cross-client workflows

Read:
1. [Engine API](05-client-communication/engine-api.md)
2. [Engine API Workflows](05-client-communication/engine-api-workflows.md)
3. [Execution–Consensus Communication](05-client-communication/execution-consensus-communication.md)
4. [Beacon API](05-client-communication/beacon-api.md)

**Checkpoint:** draw separate payload-building and payload-validation diagrams. Explain which interface a wallet, validator client, and consensus client use.

## Stage 5 — P2P networking

Read:
1. [Networking Overview](07-networking/overview.md)
2. [Execution Network](07-networking/execution-network.md)
3. [Consensus Network](07-networking/consensus-network.md)
4. [Discovery and Peer Management](07-networking/discovery-and-peer-management.md)

**Checkpoint:** describe the transport, discovery, gossip, and request/response layers without conflating EL and CL networks.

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

**Checkpoint:** be able to reason about weak-subjectivity checkpoints, slashing risks, JWT boundaries, RPC exposure, data retention, and client health.

## Focused learning tracks

The general stages above provide shared foundations. Choose a focused route based on the questions you want to answer. Both tracks begin with the [Architecture Overview Map](diagrams/node-architecture.md).

### Track A: Smart Contract Developer

**Goal:** understand the node infrastructure that applications depend on, especially transaction submission, execution, state, and confirmation assumptions.

1. [Architecture Overview Map](diagrams/node-architecture.md) — inspect the numbered regions and identify the major boundaries.
2. [What Is an Ethereum Node?](01-node-overview/what-is-an-ethereum-node.md) — distinguish a node, a client, and a validator.
3. [Node Architecture](01-node-overview/node-architecture.md) — understand EL, CL, APIs, and P2P boundaries.
3. [Execution JSON-RPC](05-client-communication/execution-json-rpc.md) — learn how wallets and dApps query a node and submit signed transactions.
4. [Transaction Lifecycle](02-execution-layer/transaction-lifecycle.md) — trace a transaction from submission through inclusion and execution.
5. [Transaction Pool](02-execution-layer/txpool.md) — understand local admission, propagation, replacement, and why a txpool is not global.
6. [EVM Overview](02-execution-layer/evm-overview.md) and [State Transition](02-execution-layer/state-transition.md) — connect ordered execution to protocol state changes.
7. [State and Storage](02-execution-layer/state-and-storage.md) — understand state roots, account/storage commitments, and proofs.
8. [Engine API Workflows](05-client-communication/engine-api-workflows.md) — distinguish payload construction from payload validation.
9. [Beacon Chain](03-consensus-layer/beacon-chain.md) and [Block Proposal](03-consensus-layer/block-proposal.md) — understand how an execution payload is included in a Beacon block.
10. [Fork Choice and Gasper](03-consensus-layer/fork-choice.md) and [Finality](03-consensus-layer/finality.md) — reason about canonical head, reorganization, and finalized checkpoints.
11. [Networking Overview](07-networking/overview.md) — understand why EL and CL use separate peer networks.

**Checkpoint project:** trace one signed transaction from JSON-RPC submission to receipt, then explain what additional consensus evidence is needed before treating its containing block as finalized.

### Track B: Smart Contract Security Researcher

**Goal:** understand node, API, protocol, and infrastructure trust assumptions that can affect the data and execution environment observed by smart contracts and DeFi applications.

1. [Architecture Overview Map](diagrams/node-architecture.md) and [Node Architecture](01-node-overview/node-architecture.md) — identify all processes, APIs, peer networks, and trust boundaries.
2. [Node Security](06-node-operation/node-security.md) — map RPC exposure, Engine API authentication, validator-key custody, host security, and operational controls.
3. [Execution JSON-RPC](05-client-communication/execution-json-rpc.md) and [Beacon API](05-client-communication/beacon-api.md) — distinguish provider responses from independently verified data and identify privileged endpoints.
4. [Engine API](05-client-communication/engine-api.md) and [Execution–Consensus Communication](05-client-communication/execution-consensus-communication.md) — understand the local EL–CL trust boundary and execution-status handling.
5. [Transaction Pool](02-execution-layer/txpool.md), [Transaction Lifecycle](02-execution-layer/transaction-lifecycle.md), and [Block Proposal](03-consensus-layer/block-proposal.md) — study local admission policy, propagation, replacement, transaction ordering, and private order flow.
6. [Proposer-Builder Separation](03-consensus-layer/proposer-builder-separation.md) — study external builder and relay dependencies, payload delivery, censorship, and availability assumptions.
7. [Execution Clients](02-execution-layer/execution-clients.md), [State Transition](02-execution-layer/state-transition.md), and [State and Storage](02-execution-layer/state-and-storage.md) — compare deterministic protocol rules with client-specific implementations and storage assumptions.
8. [Fork Choice and Gasper](03-consensus-layer/fork-choice.md), [Finality](03-consensus-layer/finality.md), and [Attestations](03-consensus-layer/attestations.md) — reason about head selection, reorganization, finality, and validator-message assumptions.
9. [Execution Network](07-networking/execution-network.md) and [Consensus Network](07-networking/consensus-network.md) — study peer discovery, message validation, gossip, peer scoring, and resource-exhaustion surfaces.
10. [Validator Overview](04-validator-client/validator-overview.md), [Validator Lifecycle](04-validator-client/validator-lifecycle.md), and [Validator Operations](04-validator-client/validator-operations.md) — understand signing authority, slashing risks, and key-management boundaries.
11. [Node Synchronization](06-node-operation/node-synchronization.md), [Light Client](06-node-operation/light-client.md), and [Monitoring and Operations](06-node-operation/monitoring-and-operations.md) — study synchronization assumptions, proof verification, observability, and operational failure modes.

**Checkpoint project:** choose one trust boundary (RPC, Engine API, P2P, or validator signing). Document the asset, caller, assumptions, validation point, failure mode, and potential application-level consequence, with primary-source and client-version references.

**Coverage note:** these chapters establish architectural and security foundations. They do not yet constitute a complete attack catalogue, a formal threat model for every client, or a set of hands-on exploit labs. Treat those as separate future work rather than assuming the current documentation covers them.

## Stage 7 — Real implementation study

Choose one EL and one CL, then compare their implementation with the normative specifications.

Suggested starting points:
- EL: [Geth](https://github.com/ethereum/go-ethereum) or [Reth](https://github.com/paradigmxyz/reth)
- CL: [Lighthouse](https://github.com/sigp/lighthouse) or [Prysm](https://github.com/OffchainLabs/prysm)

For each implementation study:
1. Pin the exact release tag or commit.
2. Locate the relevant API handler, state transition, networking, or fork-choice component.
3. Trace a real call or message from input to state change.
4. Compare behavior to the fork-specific specification.
5. Record where the implementation adds caching, concurrency, persistence, or operational policy.

**Final project:** trace one transaction from JSON-RPC submission through local pool admission, peer propagation, payload construction, EVM execution, Beacon block proposal, fork choice, and finality. Document every cross-client boundary and the evidence for each step.
