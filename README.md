# Ethereum Node Architecture

A specification-oriented field guide to how an Ethereum node works: its execution and consensus clients, validator software, APIs, peer networks, data availability, state transition, and operational trust boundaries.

This repository teaches the architecture behind the software—not just how to start a client. It connects protocol rules to the data structures, message flows, state machines, and implementation choices that determine what a node can verify, execute, store, and expose.

> **Research snapshot: 24 December 2026.** Mainnet and testnet capabilities are deliberately distinguished. See [Protocol and Fork Status](protocol-status.md) before treating a fork-specific feature or API version as active on a particular network.

## What you will learn

- How the post-Merge Execution Layer (EL) and Consensus Layer (CL) cooperate while retaining separate responsibilities and P2P networks.
- How a signed transaction moves through RPC admission, a local transaction pool, propagation, payload construction, EVM execution, receipts, fork choice, and finality.
- How EL block import, CL block processing, Engine API payload status, canonical-head changes, and reorganization affect application state and logs.
- How the EVM, account model, storage tries, proofs, and execution state transition fit together.
- How Beacon Chain state, attestations, LMD-GHOST, Casper FFG, validator duties, and block proposals operate.
- How execution JSON-RPC, the Beacon API, and the Engine API differ in authority, purpose, and trust.
- How execution and consensus networking, PeerDAS, blob data availability, and peer management work.
- How external builder infrastructure differs from protocol-level enshrined proposer-builder separation (ePBS).
- How to reason about RPC trust, client diversity, validator-key custody, synchronization, reorgs, availability failures, and node operations.

## Start here

1. **[Architecture Overview Map](diagrams/node-architecture.md)** — the canonical logical map of the post-Merge node, interfaces, trust boundaries, and learning tracks.
2. **[What Is an Ethereum Node?](01-node-overview/what-is-an-ethereum-node.md)** — distinguish a node, a client, and a validator.
3. **[Learning Path](learning-path.md)** — follow the dependency-aware route or choose the Smart Contract Developer / Security Researcher track.
4. **[Protocol and Fork Status](protocol-status.md)** — identify which rules are active on Mainnet, live on testnets, or still under development.
5. **[Glossary](glossary.md)** — use the shared terminology while reading.

## Repository map

| Area | What it covers |
|---|---|
| [01 — Node Overview](01-node-overview/) | Node/client roles, the post-Merge architecture, and node operating models |
| [02 — Execution Layer](02-execution-layer/) | Execution clients, transaction lifecycle, txpool, EVM, state, storage, SNAP synchronization, block import, and execution validation |
| [03 — Consensus Layer](03-consensus-layer/) | Beacon Chain, Proof of Stake, attestations, fork choice, reorganization, finality, block proposals, PBS, and ePBS |
| [04 — Validator Client](04-validator-client/) | Validator duties, signing, lifecycle, key custody, and operations |
| [05 — Client Communication](05-client-communication/) | Execution JSON-RPC, Beacon API, Engine API, and cross-client workflows |
| [06 — Node Operation](06-node-operation/) | Synchronization, full/archive/light clients, security, monitoring, and recovery |
| [07 — Networking](07-networking/) | Execution P2P, consensus P2P, discovery, peer management, PeerDAS, and data availability |
| [diagrams/](diagrams/) | Editable Mermaid architecture and protocol-flow diagrams |
| [references/](references/) | Official specifications, EIPs, client documentation, and primary resources |

## The architecture in one view

A normal post-Merge full node pairs an **Execution Client** with a **Consensus Client**. The EL validates and executes transactions, maintains execution state, and exposes execution RPC. The CL follows Proof of Stake consensus, processes Beacon Chain data, runs fork choice, and tracks justification and finality. They coordinate through the authenticated local **Engine API**.

A **Validator Client** is additional software used by operators who participate in staking. It manages validator duties and signing access; it is not a third consensus layer. The EL and CL also participate in different peer networks. The Engine API is not a P2P protocol.

The architecture must also account for data availability. Since Fusaka, PeerDAS distributes extended blob data across column subnets so nodes can custody and sample assigned subsets rather than every node downloading every column. See [PeerDAS and Data Availability](07-networking/peer-das-and-data-availability.md).

## Two audiences, one protocol foundation

### Smart Contract Developer

Focus on the infrastructure your application depends on: RPC semantics, transaction admission and inclusion, EVM execution, state and storage, receipts, reorgs, data availability, and finality. The goal is to understand what a wallet, dApp, indexer, or contract can safely assume—and what it cannot.

Start with [Track A](learning-path.md#track-a-smart-contract-developer).

### Smart Contract Security Researcher

Study the boundaries where data, authority, or execution assumptions can fail: untrusted RPC responses, txpool policy, transaction ordering, builders and relays, EL–CL coordination, fork choice, P2P validation, PeerDAS sampling, validator signing, client diversity, and operational failure.

Start with [Track B](learning-path.md#track-b-smart-contract-security-researcher).

These tracks provide node-architecture foundations. They are not a substitute for a full smart-contract auditing methodology, a client implementation review, or hands-on exploit research.

## Diagrams and visual learning

The repository uses **editable Mermaid diagrams** stored beside the relevant explanations. The most useful entry points are:

- [Node architecture](diagrams/node-architecture.md)
- [Transaction flow](diagrams/transaction-flow.md)
- [Block import and chain reorganization](diagrams/block-import-and-reorganization.md)
- [SNAP protocol](02-execution-layer/snap-protocol.md)
- [Engine API workflows](diagrams/engine-api-workflows.md)
- [Block production](diagrams/block-production-flow.md)
- [PeerDAS data availability](diagrams/peer-das-data-availability.md)
- [Enshrined PBS / Gloas](diagrams/enshrined-pbs-gloas.md)
- [Block access lists and parallel execution](diagrams/block-access-lists-and-parallel-execution.md)
- [Gasper fork choice and finality](diagrams/gasper-fork-choice-finality.md)
- [P2P topology](diagrams/p2p-network-topology.md)

Protocol diagrams are schematic. They explain boundaries and flow; they do not replace the fork-specific state machine or wire specification. No decorative stock images are used where an exact protocol diagram is more useful.

## Accuracy, fork status, and implementation scope

Ethereum changes through network upgrades. An explanation that is correct for one fork may be wrong for another. Read [Protocol and Fork Status](protocol-status.md) before using fork-sensitive material.

Every technical explanation should distinguish:

1. **Protocol rule** — behavior required by the active or explicitly named fork specification.
2. **Client implementation** — a design choice or behavior of a named client and version.
3. **Operational configuration** — settings and practices chosen by node operators.
4. **Research or ecosystem design** — optional systems, proposals, and infrastructure that may evolve independently from the base protocol.

A method listed in a future-fork specification is not evidence that it is enabled on Mainnet. Similarly, a testnet activation is not a Mainnet activation. API capabilities and client support must be checked for the actual network, fork, and paired client releases.

## Hands-on learning

The current repository is primarily a technical documentation project. It includes conceptual flows and implementation-study guidance, but does **not yet claim to provide a complete, reproducible lab suite**. The next stage is to add version-pinned labs using a disposable local setup or the appropriate Ethereum testnet, with real requests, observed responses, verification steps, and cleanup instructions.

Never expose validator private keys, JWT secrets, or privileged Engine API endpoints in public examples. Do not run experimental procedures against validator-critical infrastructure.

## Sources and contribution standard

Use the specification that is authoritative for the claim:

- [Execution Specifications](https://github.com/ethereum/execution-specs)
- [Consensus Specifications](https://github.com/ethereum/consensus-specs)
- [Execution APIs / Engine API](https://github.com/ethereum/execution-apis)
- [Beacon APIs](https://github.com/ethereum/beacon-APIs)
- [Ethereum P2P Network Specifications](https://github.com/ethereum/network-specs)
- [Ethereum EIPs](https://eips.ethereum.org/)

See [Official Resources](references/official-resources.md) for a categorized source directory and [Contributing](CONTRIBUTING.md) for the documentation and review standard.
