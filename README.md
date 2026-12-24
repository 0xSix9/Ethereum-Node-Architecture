# Ethereum Node Architecture

A structured, specification-oriented learning resource for understanding how an Ethereum node works—from the post-Merge two-client architecture to execution, consensus, networking, APIs, validator operations, and production infrastructure.

The goal is not to memorize client commands. It is to understand the protocol boundaries, data structures, state transitions, message flows, trust assumptions, and implementation choices that make an Ethereum node operate.

## Scope and learning philosophy

This repository studies Ethereum's Layer 1 node stack. It distinguishes:

- **Protocol rules**: behavior required by the execution or consensus specifications.
- **Client implementation details**: how a particular client realizes those rules.
- **Operational practices**: configuration, security, monitoring, and deployment choices.
- **Research and ecosystem components**: designs such as light clients and proposer-builder separation that may evolve independently of core consensus rules.

DeFi application design and smart-contract auditing are outside the repository's direct scope, although execution, state, and node-security topics provide useful foundations for both.

## Start here

1. [What Is an Ethereum Node?](01-node-overview/what-is-an-ethereum-node.md) — establish the difference between a node, client, and validator.
2. [Architecture Overview Map](diagrams/node-architecture.md) — **the visual starting point**: numbered reading order, API and P2P boundaries, legend, and two learning tracks.
3. [Node Architecture](01-node-overview/node-architecture.md) — read the written explanation of EL, CL, validator software, and their interfaces.
4. [Learning Path](learning-path.md) — choose the general dependency-aware route or a focused Smart Contract Developer / Smart Contract Security Researcher track.
5. [Execution Layer](02-execution-layer/execution-layer-overview.md) — transactions, EVM execution, state, and storage.
6. [Consensus Layer](03-consensus-layer/consensus-layer-overview.md) — Beacon Chain, Proof of Stake, fork choice, and finality.
7. [Networking](07-networking/overview.md) — the distinct execution and consensus P2P networks.
8. [Client Communication](05-client-communication/engine-api.md) — Engine API, Execution JSON-RPC, and Beacon API.
9. [Node Operations](06-node-operation/node-synchronization.md) — synchronization, data retention, security, and monitoring.

## Repository map

| Path | Purpose |
|---|---|
| `01-node-overview/` | Node fundamentals, architecture, and data/role categories |
| `02-execution-layer/` | Execution clients, transaction lifecycle, txpool, EVM, state, and state transition |
| `03-consensus-layer/` | Beacon Chain, validators, attestations, fork choice, finality, and sync committees |
| `04-validator-client/` | Validator lifecycle, signing responsibilities, and operations |
| `05-client-communication/` | Engine API, its workflows, JSON-RPC, and Beacon API |
| `06-node-operation/` | Synchronization, full/archive/light clients, security, and operations |
| `07-networking/` | Execution and consensus networking, discovery, gossip, and peer management |
| `diagrams/` | The canonical architecture map plus focused diagrams for protocol workflows |
| `references/` | Primary specifications, official documentation, and client implementations |

## The post-Merge mental model

An ordinary Ethereum node combines an **Execution Client (EL)** and a **Consensus Client (CL)**. The EL executes transactions and maintains execution state. The CL follows Proof of Stake consensus, processes Beacon Chain data, and determines the canonical head and finalized checkpoints. They coordinate through the **Engine API**.

A **Validator Client (VC)** is additional software used by operators who run validators. It manages validator signing duties; it is not a third consensus layer. Each client also participates in its own P2P network. The Engine API is local EL–CL coordination, not a peer-to-peer protocol.

## How to use this repository

Use the [Architecture Overview Map](diagrams/node-architecture.md) to identify the major components and boundaries. Then follow the [Learning Path](learning-path.md), inspect the cited specification sections, and compare the protocol description with at least one real client implementation. Use focused diagrams to understand detailed boundaries and message flows; do not treat a simplified diagram as a complete state machine.

For terminology, see the [Glossary](glossary.md). For the documentation and review standard, see [Contributing](CONTRIBUTING.md).

## Accuracy and versioning

Ethereum evolves through network upgrades. API methods, payload fields, consensus rules, networking parameters, and client behavior can change. Every protocol-level claim must be checked against the specification for the relevant fork. Client-specific statements must identify the client and, where practical, a release tag or commit.

The specifications repositories contain fork-specific documents. A link to a repository's `main` branch is useful for navigation but is not a permanent version pin. For reproducible research, record the exact commit, release, or fork document used.

**Research snapshot:** 24 December 2026. This date describes when this learning resource's current revision was assembled; it does not mean every page is guaranteed to reflect every active or upcoming network change.

## Primary sources

- [Ethereum Nodes and Clients](https://ethereum.org/en/developers/docs/nodes-and-clients/)
- [Ethereum Node Architecture](https://ethereum.org/en/developers/docs/nodes-and-clients/node-architecture/)
- [Execution Specifications](https://github.com/ethereum/execution-specs)
- [Consensus Specifications](https://github.com/ethereum/consensus-specs)
- [Execution APIs, including Engine API](https://github.com/ethereum/execution-apis)
- [Beacon APIs](https://github.com/ethereum/beacon-APIs)
- [Ethereum P2P Network Specifications](https://github.com/ethereum/network-specs)
- [Ethereum devp2p specifications](https://github.com/ethereum/devp2p)

See [Official Resources](references/official-resources.md) for a categorized directory.

## Contributing

Corrections and additions should include a source, explain whether a statement is a protocol requirement or an implementation choice, and update affected cross-links and diagrams. Follow the repository's [documentation standard](CONTRIBUTING.md).
