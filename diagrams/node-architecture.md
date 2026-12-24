# Ethereum Node Architecture — Overview Map

> **Start here.** This diagram represents the post-Merge Mainnet node model at the 24 December 2026 research snapshot: the Fusaka / PeerDAS architecture. It is a logical architecture map, not a chronological execution trace or a deployment prescription.

## Current Mainnet architecture

~~~mermaid
flowchart TB
  subgraph USERS["APPLICATIONS AND OPERATORS"]
    APP["Wallets, dApps, scripts<br/>developer tools"]
    OPS["Operators and monitoring"]
    VC["Optional Validator Client<br/>duties, key access, signing"]
  end

  subgraph NODE["ONE POST-MERGE NODE DEPLOYMENT"]
    subgraph EL["EXECUTION LAYER — EXECUTION CLIENT"]
      direction LR
      ERPC(["Execution JSON-RPC"])
      EPROC["Execution Client"]
      TXPOOL["Local transaction pool"]
      BUILD["Payload construction<br/>and transaction selection"]
      EVM["EVM and state transition"]
      ESTATE[("Execution world state")]
      EP2P["Execution P2P<br/>devp2p / ETH"]

      ERPC <--> EPROC
      EPROC --> TXPOOL
      TXPOOL --> BUILD
      BUILD --> EVM
      EVM --> ESTATE
    end

    subgraph CL["CONSENSUS LAYER — CONSENSUS CLIENT"]
      direction LR
      BAPI(["Beacon API"])
      CPROC["Consensus Client"]
      BEACON["Beacon Chain<br/>blocks and consensus state"]
      FC["Fork choice<br/>LMD-GHOST"]
      FFG["Casper FFG<br/>justification / finality"]
      DAS["PeerDAS<br/>custody, sampling,<br/>availability and recovery"]
      CP2P["Consensus P2P<br/>libp2p / gossip / Req-Resp"]

      BAPI <--> CPROC
      CPROC --> BEACON
      BEACON --> FC
      BEACON --> FFG
      FC --> BEACON
      FFG -.->|"justified checkpoint anchors fork choice"| FC
      CP2P -->|"Beacon objects"| BEACON
      CP2P -->|"Data-column sidecars"| DAS
      DAS -->|"availability observations"| FC
    end

    ENGINE(["Engine API<br/>private local EL–CL RPC<br/>JWT authentication"])
    EPROC <--> ENGINE
    CPROC <--> ENGINE
    VC <--> BAPI
  end

  subgraph EXECPEERS["EXECUTION PEERS"]
    EP1(("Execution peer"))
    EP2(("Execution peer"))
  end

  subgraph CONSPEERS["CONSENSUS PEERS AND COLUMN SUBNETS"]
    CP1(("Consensus peer"))
    CP2(("Consensus peer"))
    COLS(("PeerDAS column subnets<br/>0 ... 127"))
  end

  APP <--> ERPC
  OPS <--> BAPI
  EP2P <--> EP1
  EP2P <--> EP2
  CP2P <--> CP1
  CP2P <--> CP2
  COLS <--> CP2P
~~~

## Read the architecture in six parts

### 1. Application and operator entry points

Wallets and dApps normally use Execution JSON-RPC. Operators and validator software use the Beacon API for consensus data and supported operations. These APIs have different methods, authority, and trust boundaries.

A JSON response is a statement made by the endpoint. It is not automatically a cryptographic proof that the data is correct.

### 2. Execution Client

The EL:
- decodes and checks signed transactions;
- applies local txpool admission and replacement policy;
- exchanges execution transactions and chain data with execution peers;
- builds or validates execution payloads;
- executes transactions in block order and derives execution commitments;
- exposes Execution JSON-RPC.

The txpool is local node state. It is not a globally shared consensus mempool. Private order flow and external builders can supply transactions through other paths.

### 3. Consensus Client

The CL:
- synchronizes Beacon blocks and consensus state;
- validates consensus operations and validator messages;
- runs fork choice and tracks justified / finalized checkpoints;
- coordinates execution payload building and validation with the EL;
- participates in the consensus P2P network;
- processes PeerDAS data availability.

LMD-GHOST selects the current head. Casper FFG handles checkpoint justification and finality. They interact but are not the same algorithm.

### 4. PeerDAS and blob data availability

PeerDAS is active on Mainnet in the Fusaka / Fulu model. The consensus network distributes extended blob data as 128 columns. Nodes custody assigned columns, sample additional columns, validate the associated proofs, and can reconstruct missing data when enough columns are available.

PeerDAS answers a data-availability question. It does not execute transactions, replace EVM validation, or make an RPC provider trustworthy.

See [PeerDAS and Data Availability](../07-networking/peer-das-and-data-availability.md) and the [PeerDAS diagrams](peer-das-data-availability.md).

### 5. Engine API: the local EL–CL bridge

The Engine API is a privileged, authenticated interface between the local Execution Client and Consensus Client. Its key method families have different semantics:

- payload construction: fork-choice update with payload attributes, followed by payload retrieval;
- payload validation: submit a received execution payload and process the returned status.

Do not confuse Engine API with Execution JSON-RPC, Beacon API, or either P2P network. Keep it private and authenticated.

### 6. Validator Client

A Validator Client is optional for a node that only follows the chain or serves data. It manages validator signing duties and accesses validator keys or a configured remote signer. The CL maintains consensus state and determines duties; the VC should not be described as a separate consensus layer.

## Fork overlays: do not mix Mainnet and future-fork models

The diagram above shows the current Mainnet baseline in this repository snapshot. Glamsterdam combines Amsterdam on the EL and Gloas on the CL. It is live on Sepolia and Hoodi, but not Mainnet at the snapshot date.

Gloas changes the block / payload workflow:
- a Beacon block contains a signed execution payload bid;
- the builder reveals a matching execution payload envelope later;
- a Payload Timeliness Committee assesses reveal timing and data availability;
- Gloas fork choice tracks payload status and related observations.

See [Enshrined PBS](../03-consensus-layer/enshrined-proposer-builder-separation.md) and the [Gloas sequence diagram](enshrined-pbs-gloas.md). Do not graft that workflow into the current Mainnet diagram without its fork label.

See [Protocol and Fork Status](../protocol-status.md) for network status and source snapshots.

## Interfaces and trust boundaries

| Interface | Provider | Main consumers | Purpose and trust boundary |
|---|---|---|---|
| Execution JSON-RPC | EL | Wallets, dApps, scripts, tools | Execution queries, simulation, and signed transaction submission. Treat responses as provider claims unless independently verified. |
| Beacon API | CL | Operators, validator software, monitoring, supported applications | Consensus queries and supported validator-related operations. Restrict privileged endpoints. |
| Engine API | EL / CL pair | The paired local clients | Authenticated inter-client coordination for fork choice, payload construction, and validation. It is not a public application API. |
| Execution P2P | EL | Other execution clients | Transactions and execution-chain data. Peer messages require protocol validation. |
| Consensus P2P | CL | Other consensus clients | Beacon objects, attestations, and PeerDAS data-column sidecars. Peer messages require fork-aware validation. |

## What this map intentionally omits

- Client-specific databases, caches, threads, ports, and process layouts.
- Every fork-specific Engine API method and payload field.
- The detailed state machines for block import, payload construction, and validator signing.
- External builders, relays, MEV-Boost, remote signers, and monitoring agents.
- The Gloas ePBS model from the current Mainnet baseline diagram; it has a dedicated fork-specific diagram.

Use the focused diagrams:
- [Transaction Flow](transaction-flow.md)
- [Block Import and Chain Reorganization](block-import-and-reorganization.md)
- [Engine API Workflows](engine-api-workflows.md)
- [Block Production Flow](block-production-flow.md)
- [PeerDAS Data Availability](peer-das-data-availability.md)
- [Enshrined PBS / Gloas](enshrined-pbs-gloas.md)
- [Block Access Lists and Parallel Execution](block-access-lists-and-parallel-execution.md)
- [Gasper Fork Choice and Finality](gasper-fork-choice-finality.md)
- [P2P Network Topology](p2p-network-topology.md)

## Choose a learning path

- [Track A — Smart Contract Developer](../learning-path.md#track-a-smart-contract-developer)
- [Track B — Smart Contract Security Researcher](../learning-path.md#track-b-smart-contract-security-researcher)

These are architecture learning tracks, not complete auditing methodologies or hands-on attack labs.

## Primary sources

- [Ethereum.org — Node Architecture](https://ethereum.org/en/developers/docs/nodes-and-clients/node-architecture/)
- [Execution APIs — Engine API](https://github.com/ethereum/execution-apis/tree/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine)
- [Consensus Specifications — Fulu](https://github.com/ethereum/consensus-specs/tree/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/fulu)
- [Consensus Specifications — Gloas](https://github.com/ethereum/consensus-specs/tree/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/gloas)
- [Execution Specifications](https://github.com/ethereum/execution-specs)
- [Ethereum Network Specifications](https://github.com/ethereum/network-specs)

**Source review date:** 24 December 2026. Fork-specific rules and client behavior must still be checked against the active specifications and exact client releases.
