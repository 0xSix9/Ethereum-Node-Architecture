# Ethereum Node Architecture

A technical learning resource covering Ethereum node architecture, execution and consensus clients, validator software, client communication, and node operations.

## Scope

- Execution Layer (EL) and Execution Clients
- Consensus Layer (CL) and Consensus Clients
- Validator Client and validator operations
- Engine API, Execution JSON-RPC, and Beacon API
- Node synchronization and node data models
- Architecture, transaction-flow, and block-production diagrams

This repository focuses on Ethereum node infrastructure. DeFi, smart contract development, and smart contract auditing are intentionally outside its scope.

## Architecture at a Glance

```mermaid
flowchart TB
  APP[Wallets / dApps] --> RPC[Execution JSON-RPC]
  subgraph NODE[Ethereum Node]
    EL[Execution Client]
    CL[Consensus Client]
    VC[Optional Validator Client]
    EL <-->|Engine API| CL
    VC <-->|Beacon API / validator duties| CL
  end
  RPC --> EL
```

After The Merge, the Execution Layer and Consensus Layer are the two core parts of an Ethereum node. A Validator Client is an additional component required only when operating validators.

## Repository Structure

| Directory | Topics |
|---|---|
| `01-node-overview` | Node fundamentals, overall architecture, and node types |
| `02-execution-layer` | Execution clients, transaction lifecycle, EVM, state, and storage |
| `03-consensus-layer` | Beacon Chain, Proof of Stake, block proposals, attestations, and finality |
| `04-validator-client` | Validator responsibilities, lifecycle, and operations |
| `05-client-communication` | Engine API, Execution JSON-RPC, and Beacon API |
| `06-node-operation` | Synchronization, Full Nodes, Archive Nodes, and Light Clients |
| `diagrams` | Architecture and data-flow diagrams |
| `references` | Official specifications, documentation, and client repositories |

## Suggested Learning Path

1. [What Is an Ethereum Node?](01-node-overview/what-is-an-ethereum-node.md)
2. [Node Architecture](01-node-overview/node-architecture.md)
3. [Execution Layer](02-execution-layer/execution-layer-overview.md)
4. [Consensus Layer](03-consensus-layer/consensus-layer-overview.md)
5. [Validator Client](04-validator-client/validator-overview.md)
6. [Engine API](05-client-communication/engine-api.md)
7. [Node Synchronization](06-node-operation/node-synchronization.md)

## Key Terminology

- **Execution Layer:** Executes transactions and computes changes to the Execution State.
- **Consensus Layer:** Follows the Beacon Chain and applies Ethereum's consensus rules.
- **Validator Client:** Manages validator keys and validator duties.
- **Engine API:** The internal interface between the Execution and Consensus Clients.
- **Execution JSON-RPC:** The API exposed by an Execution Client to applications.
- **Beacon API:** The HTTP API exposed by a Consensus Client.

## Accuracy and Versioning

The material is intended to explain the architecture at a conceptual level. Exact API behavior, synchronization procedures, block-production details, and client capabilities may change with software releases and active network forks. For implementation-level details, always consult the relevant official specification and the documentation for the client version you are running.

## Official References

- [Ethereum Nodes and Clients](https://ethereum.org/en/developers/docs/nodes-and-clients/)
- [Execution Specs](https://github.com/ethereum/execution-specs)
- [Consensus Specs](https://github.com/ethereum/consensus-specs)
- [Execution APIs](https://github.com/ethereum/execution-apis)
- [Beacon APIs](https://github.com/ethereum/beacon-APIs)

## Contributing

Use GitHub Issues to suggest topics, report errors, or propose improvements. Please include links to the relevant specification or official documentation when making protocol-level claims.
