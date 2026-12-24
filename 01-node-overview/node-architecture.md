# Ethereum Node Architecture

## Overview

Since The Merge, a typical Ethereum node consists of two core clients:

1. **Execution Client (EL):** Executes transactions and maintains the Execution State.
2. **Consensus Client (CL):** Follows the Beacon Chain and applies Proof of Stake consensus rules.

These clients communicate through the **Engine API**. When validators are operated, a **Validator Client** is also connected to the Consensus Client.

```mermaid
flowchart TB
  APP[Wallets / dApps / Operators]
  RPC[Execution JSON-RPC]
  subgraph NODE[Ethereum Node]
    subgraph EL[Execution Layer]
      EC[Execution Client]
      EVM[EVM + Execution State]
      EC --- EVM
    end
    subgraph CL[Consensus Layer]
      CC[Consensus Client]
      BC[Beacon Chain + Fork Choice]
      CC --- BC
    end
    VC[Validator Client]
    EC <-->|Engine API| CC
    VC <-->|Validator Duties / Beacon API| CC
  end
  APP --> RPC --> EC
```

## Component Responsibilities

| Component | Responsibility |
|---|---|
| Execution Client | Receives transactions, executes the EVM, and builds or validates execution payloads |
| Consensus Client | Synchronizes the Beacon Chain and handles fork choice, attestations, and finality |
| Validator Client | Manages validator keys and signs messages required for validator duties |

The Validator Client is not a third protocol layer equivalent to the EL and CL. It is supporting software used by validator operators.

## Do Not Confuse Layers with Interfaces

- **Engine API:** Internal communication between the EL and CL.
- **Execution JSON-RPC:** Application interface to an Execution Client.
- **Beacon API:** Interface to a Consensus Client and tools such as Validator Clients.

## Note

This is a conceptual diagram. It does not show every deployment option, P2P connection, builder component, or optional service.
