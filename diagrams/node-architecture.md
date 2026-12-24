# Ethereum Node Architecture — Overview Map

> **START HERE — Architecture Overview.** Read the numbered regions from **1 to 6**. The numbers are a learning route, not a chronological transaction or block-processing sequence.

This map describes the logical responsibilities and interfaces of a post-Merge Ethereum node. It is intentionally a high-level map; use the linked chapters and focused diagrams for protocol workflows and implementation details.

## Architecture overview

```mermaid
flowchart TB
  subgraph USERS["1 — APPLICATION AND OPERATOR ENTRY POINTS"]
    direction LR
    APP["Wallets, dApps, scripts<br/>and developer tools"]
    OPS["Node operators<br/>monitoring and admin tools"]
  end

  subgraph NODE["ONE POST-MERGE NODE DEPLOYMENT"]
    direction TB

    subgraph EL["2 — EXECUTION LAYER (EL) · EXECUTION CLIENT"]
      direction LR
      EL_RPC(["Execution JSON-RPC<br/>Application-facing RPC boundary"])
      EL_CLIENT["Execution Client process"]
      TXPOOL["Local transaction pool<br/>Admission and pending transactions"]
      BUILDER["Payload construction<br/>Local selection / builder strategy"]
      EVM["EVM execution<br/>Ordered transactions and state transition"]
      ESTATE[("Execution state<br/>State root and client-managed storage")]
      EL_P2P["Execution P2P stack<br/>Transactions and execution-chain data"]

      EL_RPC -->|"Signed transaction submission"| EL_CLIENT
      EL_CLIENT --> TXPOOL
      TXPOOL --> BUILDER
      BUILDER --> EVM
      EVM --> ESTATE
      EL_P2P -->|"Received peer transactions"| TXPOOL
      ENGINE -->|"Received payload for execution validation"| EVM
      ENGINE -.->|"Payload attributes for local construction"| BUILDER
      EVM -->|"Execution result for Engine API status handling"| ENGINE
    end

    subgraph CL["3 — CONSENSUS LAYER (CL) · CONSENSUS CLIENT"]
      direction LR
      CL_API(["Beacon API<br/>Consensus data and validator operations"])
      CL_CLIENT["Consensus Client process"]
      BEACON["Beacon Chain processing<br/>Blocks, execution payloads, attestations and state"]
      CSTATE[("Beacon state and fork-choice data<br/>Client-managed storage")]
      CONS_CHECKS["Consensus-side checks<br/>Beacon block and consensus rules"]
      LMD["LMD-GHOST<br/>Current head selection"]
      FFG["Casper FFG<br/>Justification and finality"]
      CL_P2P["Consensus P2P stack<br/>Beacon blocks and attestations"]
      PROPOSAL["Beacon block assembly<br/>includes execution payload"]

      CL_API <-->|"Consensus API requests / responses"| CL_CLIENT
      CL_CLIENT --> BEACON
      CL_CLIENT --> CL_P2P
      CL_P2P -->|"Incoming consensus objects"| BEACON
      BEACON --> CSTATE
      BEACON --> CONS_CHECKS
      CONS_CHECKS --> LMD
      CONS_CHECKS --> FFG
      CSTATE --> LMD
      CSTATE --> FFG
      FFG -.->|"Justified checkpoint anchors fork choice"| LMD
      CL_CLIENT --> PROPOSAL
      PROPOSAL --> CL_P2P
    end

    subgraph VALIDATOR["4 — OPTIONAL VALIDATOR SOFTWARE"]
      direction TB
      VC["Validator Client<br/>Duty handling, key access and signing"]
    end

    ENGINE(["5 — ENGINE API<br/>Private local EL–CL RPC<br/>JWT authentication"])
    EL_CLIENT <-->|"EL exposes / serves this interface"| ENGINE
    CL_CLIENT -.->|"engine_forkchoiceUpdatedVx and engine_getPayloadVx requests"| ENGINE
    CL_CLIENT -->|"engine_newPayloadVx: received payload to validate"| ENGINE
    ENGINE -->|"Payload status, payload ID or built-payload response"| CL_CLIENT
    CL_CLIENT -.->|"EL status is considered with consensus state"| LMD
  end

  subgraph PEERS["6 — TWO DISTINCT PEER-TO-PEER NETWORKS"]
    direction LR
    EXEC_PEERS(("Execution peers<br/>Other execution clients"))
    CONS_PEERS(("Consensus peers<br/>Other consensus clients"))
  end

  APP <-->|"Execution JSON-RPC requests / responses"| EL_RPC
  OPS <-->|"Beacon API queries / operator access"| CL_API
  VC <-->|"Duties, signing data and signed objects"| CL_API
  EL_P2P <-->|"Execution P2P exchange"| EXEC_PEERS
  CL_P2P <-->|"Consensus P2P exchange"| CONS_PEERS
```

## Legend and trust boundaries

| Visual convention | Meaning |
|---|---|
| Rectangle | Software process, protocol function, or logical component |
| Rounded rectangle | API or interface boundary |
| Cylinder | Persistent or logically stored state; physical storage is client-specific |
| Ellipse | A group of external peers |
| Solid arrow (`-->`) | Data or protocol object transfer |
| Dashed arrow (`-.->`) | Coordination or control request |
| Double-headed arrow (`<-->`) | Bidirectional exchange, such as requests/responses or peer communication |

The outer **node deployment** boundary groups the local EL, CL, optional validator software, and their local interface. The peer groups are outside that boundary. Treat data received from RPC callers and P2P peers as untrusted until the relevant checks have been applied.

The three API boundaries have different authority and exposure:

- **Execution JSON-RPC:** application-facing access to execution queries and transaction submission. Its enabled methods and network exposure depend on client configuration.
- **Beacon API:** consensus data and operator/validator operations. Restrict privileged validator-related endpoints to trusted callers.
- **Engine API:** a privileged interface between the local EL and CL. The Engine API specification requires JWT authentication; keep this interface private and do not expose it as a public application API.

The dashed Engine API edge represents coordination requests. The solid edges represent the execution payload sent for validation and the payload/status information returned. They are separate calls within different workflows, not one universal sequence.

## How to read this diagram

Follow the numbered regions in order. This is a learning sequence that introduces the boundaries before the detailed workflows; it does **not** claim that Ethereum processes every transaction or block in this order.

### 1. Start with the callers and API boundaries

A wallet or dApp normally interacts with an Execution Client through Execution JSON-RPC. A signed transaction may be submitted through a method such as `eth_sendRawTransaction`; read methods query the execution view served by that node.

Operators and validator software use the Beacon API for consensus data and supported validator operations. Do not treat Beacon API and Execution JSON-RPC as interchangeable APIs.

An RPC response is the node's response, not automatically a cryptographic proof of correctness. See [Execution JSON-RPC](../05-client-communication/execution-json-rpc.md) and [Beacon API](../05-client-communication/beacon-api.md).

### 2. Follow execution responsibilities

The Execution Client applies transaction decoding and admission checks, maintains its **local** transaction pool, and exchanges execution data with execution peers. A transaction accepted by one node's txpool is not thereby globally accepted, included in a block, or finalized.

For a locally built payload, the client or configured builder strategy selects candidate transactions and executes them in order in the EVM. The resulting execution state and commitments are checked against the applicable execution rules. The physical database, caches, indexes, and pruning strategy are implementation-specific; the state commitment is protocol-visible.

The public txpool path is not the only possible source of block transactions. Private order flow and external builders can follow different paths. See [Transaction Lifecycle](../02-execution-layer/transaction-lifecycle.md), [Transaction Pool](../02-execution-layer/txpool.md), [EVM Overview](../02-execution-layer/evm-overview.md), and [State and Storage](../02-execution-layer/state-and-storage.md).

### 3. Follow consensus responsibilities

The Consensus Client receives Beacon blocks and attestations from consensus peers, processes consensus state, applies consensus-side checks, and runs fork choice and finality logic.

Keep these mechanisms distinct:

- **LMD-GHOST** selects the current Beacon Chain head from eligible branches using validator messages and protocol-defined weights.
- **Casper FFG** updates justified and finalized checkpoints using checkpoint votes and supermajority-link conditions.

They interact, but they are not a single sequential algorithm. A Beacon block contains an execution payload, but consensus validity does not replace execution-payload validation. See [Consensus Layer Overview](../03-consensus-layer/consensus-layer-overview.md), [Fork Choice and Gasper](../03-consensus-layer/fork-choice.md), and [Finality](../03-consensus-layer/finality.md).

### 4. Add validator software only when studying staking

A Validator Client is optional for a node that only follows the chain or serves data. Validator software manages validator duties and signing; the Consensus Client maintains consensus state, processes blocks and attestations, and runs fork choice.

The validator key is a separate high-value trust boundary. The Validator Client may be packaged with, or separated from, the consensus client depending on the implementation. The diagram shows it separately to make its role and key boundary visible, not to prescribe a deployment topology. See [Validator Client Overview](../04-validator-client/validator-overview.md) and [Validator Operations](../04-validator-client/validator-operations.md).

### 5. Understand the Engine API as the local EL–CL bridge

The Engine API is used by the local Consensus Client to coordinate the Execution Client. It is neither the wallet-facing JSON-RPC API nor a P2P protocol.

There are two important workflows:

1. **Payload construction:** the CL sends fork-choice state and payload attributes with `engine_forkchoiceUpdatedVx`. If a build is initiated, the EL returns a payload ID. The CL later calls `engine_getPayloadVx` to retrieve the built payload.
2. **Payload validation:** after receiving a Beacon block, the CL submits its execution payload with `engine_newPayloadVx`. The EL executes and validates it against the relevant execution state, then returns a payload status. The CL processes that status within its consensus and fork-choice logic.

Do not turn these into one fixed `newPayload → forkchoiceUpdated → getPayload` pipeline. Exact method versions, payload fields, ordering constraints, and status handling depend on the active fork and client capabilities. Read [Engine API](../05-client-communication/engine-api.md), [Engine API Workflows](../05-client-communication/engine-api-workflows.md), and [Execution–Consensus Communication](../05-client-communication/execution-consensus-communication.md).

### 6. Finish with the two separate P2P networks

The Execution Client communicates with execution peers using the execution networking stack. The Consensus Client communicates with consensus peers using the consensus networking stack. They exchange different object types and have different protocols.

The Engine API is only the local EL–CL connection. It does not connect one node's EL to another node's CL. See [Networking Overview](../07-networking/overview.md), [Execution Network](../07-networking/execution-network.md), and [Consensus Network](../07-networking/consensus-network.md).

## What this map intentionally omits

This is a logical overview, not a complete state machine, deployment diagram, or specification of every client process.

- It omits client-specific database engines, caches, worker threads, ports, and process layouts.
- It does not depict every Engine API call or every fork-dependent payload field.
- It does not expand the detailed block-import, payload-building, or validator signing workflows.
- It omits optional external builders, relays, MEV-Boost, remote signers, and monitoring agents. See [Block Proposal](../03-consensus-layer/block-proposal.md) and [Proposer-Builder Separation](../03-consensus-layer/proposer-builder-separation.md) for those topics.
- It does not imply that a transaction accepted by a txpool will propagate, be included, execute successfully, or become finalized.

Use the focused diagrams for detail: [Transaction Flow](transaction-flow.md), [Engine API Workflows](engine-api-workflows.md), [Block Production Flow](block-production-flow.md), [Gasper: Fork Choice and Finality](gasper-fork-choice-finality.md), and [P2P Network Topology](p2p-network-topology.md).

## Choose a learning path

The repository provides two focused routes through existing documentation:

- [Track A — Smart Contract Developer](../learning-path.md#track-a-smart-contract-developer): understand how applications submit transactions, how the EVM changes execution state, and how consensus, reorganization, and finality affect application assumptions.
- [Track B — Smart Contract Security Researcher](../learning-path.md#track-b-smart-contract-security-researcher): understand node/API trust boundaries, txpool and ordering assumptions, execution and consensus validation, P2P surfaces, validator key boundaries, and infrastructure failure modes.

These tracks provide architectural foundations. They are not substitutes for a dedicated smart-contract auditing methodology or hands-on protocol attack labs.

## Primary sources

- [Ethereum.org — Node Architecture](https://ethereum.org/en/developers/docs/nodes-and-clients/node-architecture/)
- [Ethereum Execution APIs — Engine API](https://github.com/ethereum/execution-apis/tree/main/src/engine)
- [Ethereum Execution APIs — Engine API common definitions and authentication](https://github.com/ethereum/execution-apis/blob/main/src/engine/common.md)
- [Ethereum Consensus Specifications — Fork Choice](https://github.com/ethereum/consensus-specs/blob/master/specs/phase0/fork-choice.md)
- [Ethereum Consensus Specifications — P2P interface](https://github.com/ethereum/consensus-specs/blob/master/specs/phase0/p2p-interface.md)
- [Ethereum Network Specifications — ETH wire protocol](https://github.com/ethereum/network-specs/blob/master/execution/eth.md)

**Source review date:** 24 December 2026. Fork-specific rules and client behavior must still be checked against the active specifications and the exact client releases being studied.
