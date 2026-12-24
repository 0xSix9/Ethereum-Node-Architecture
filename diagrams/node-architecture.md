# Ethereum Node Architecture Diagram

This diagram separates the two protocol clients, their P2P networks, their public/application APIs, and their local Engine API connection.

```mermaid
flowchart TB
  APP[Wallets / dApps / Operator tooling]
  subgraph NODE[One node deployment]
    subgraph EL[Execution Client]
      EVM[EVM and state transition]
      DB[Execution database and local txpool]
      EP2P[Execution P2P stack]
    end
    subgraph CL[Consensus Client]
      BC[Beacon Chain processing]
      FC[Fork choice and finality]
      CP2P[Consensus P2P stack]
    end
    VC[Optional Validator Client]
    EL <-->|Engine API - JWT-authenticated local RPC| CL
    VC <-->|Beacon API / validator duties| CL
  end
  APP -->|Execution JSON-RPC| EL
  APP -->|Beacon API| CL
  EP2P <-->|Execution peers| EN[Execution peer network]
  CP2P <-->|Consensus peers| CN[Consensus peer network]
```

## Reading the diagram

- JSON-RPC is the application-facing execution interface.
- Beacon API exposes consensus data and validator-related functionality.
- Engine API connects the local EL and CL; it is not a P2P interface.
- The EL and CL connect to distinct peer populations and networking protocols.
- Validator software is optional for a non-validator node.

**Sources:** [Ethereum Node Architecture](https://ethereum.org/en/developers/docs/nodes-and-clients/node-architecture/), [Execution P2P specifications](https://github.com/ethereum/network-specs), and [Consensus P2P specifications](https://github.com/ethereum/consensus-specs/tree/master/specs/phase0/p2p-interface.md).
