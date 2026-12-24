# Ethereum Node Architecture

## Purpose

This document establishes the component boundaries of a post-Merge Ethereum node. It is a map for the more detailed execution, consensus, networking, API, and operations chapters.

**Prerequisites:** basic blockchain concepts, transactions, and peer-to-peer networking.

## Core components

A standard Ethereum node combines two independently implemented clients:

1. **Execution Client (EL):** maintains the execution-layer chain data and state, validates and executes transactions, manages a local transaction pool, and exposes execution interfaces.
2. **Consensus Client (CL):** follows the Beacon Chain, processes consensus messages, runs fork choice, tracks justified/finalized checkpoints, and coordinates execution through the Engine API.
3. **Validator Client (VC), optional:** used by validator operators to obtain duties and sign validator messages. It is not required for a non-validator node.

This separation is architectural, not a division into two independent blockchains. The consensus layer determines which Beacon Chain block is the head; its execution payload is checked by the execution layer. The clients must agree on the execution validity of the payload before a node can safely treat the block as fully valid.

## Interfaces: three APIs with different trust boundaries

| Interface | Consumer | Main purpose | Typical exposure |
|---|---|---|---|
| Execution JSON-RPC | Wallets, dApps, developer tools | Query execution data and submit signed transactions | Controlled local or authenticated application access |
| Beacon API | Operators, validator clients, monitoring tools | Query consensus state and submit validator-related messages | Controlled local or authenticated access |
| Engine API | CL ↔ EL | Coordinate fork choice, payload construction, and payload validation | Private, authenticated inter-client interface |

The Engine API uses a separate namespace and authentication mechanism from ordinary execution JSON-RPC. It is not the API that wallets use to submit transactions.

## P2P boundaries

The two clients also join different peer networks:

- The **execution client** exchanges execution-layer data, including transactions and execution-chain synchronization data, using the execution networking stack.
- The **consensus client** exchanges Beacon Chain blocks, attestations, and other consensus messages using the consensus networking stack.

A machine may therefore have two independent peer sets. Do not draw one generic P2P network connected to the combined node. See [Networking Overview](../07-networking/overview.md).

## Architecture diagram

```mermaid
flowchart TB
  APP[Wallets / dApps / Operator tools]
  VC[Validator Client - optional]

  subgraph NODE[One Ethereum node deployment]
    subgraph EL[Execution client process]
      EVM[EVM execution]
      STATE[Execution state and database]
      TXPOOL[Local transaction pool]
      ELP2P[Execution P2P]
    end
    subgraph CL[Consensus client process]
      BEACON[Beacon Chain processing]
      FC[Fork choice and finality]
      CLP2P[Consensus P2P]
    end
    EL <-->|Engine API - authenticated local RPC| CL
    VC <-->|Beacon API / client-specific validator interface| CL
  end

  APP -->|Execution JSON-RPC| EL
  APP -->|Beacon API| CL
  ELP2P <-->|Execution peers| EN[Execution peer network]
  CLP2P <-->|Consensus peers| CN[Consensus peer network]
```

## What the diagram intentionally omits

A production deployment may include separate validator signers, remote signing services, MEV-Boost, relays, monitoring agents, multiple execution clients, or multiple consensus clients. Those are deployment choices, not all mandatory protocol components. The exact Engine API methods and payload fields depend on the active fork and specification version.

## Further reading

- [What Is an Ethereum Node?](what-is-an-ethereum-node.md)
- [Engine API](../05-client-communication/engine-api.md)
- [Networking Overview](../07-networking/overview.md)
- [Ethereum's official node architecture](https://ethereum.org/en/developers/docs/nodes-and-clients/node-architecture/)
