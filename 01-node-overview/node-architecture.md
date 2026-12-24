# Ethereum Node Architecture

## Start with the architecture map

Begin with the [Ethereum Node Architecture — Overview Map](../diagrams/node-architecture.md). It is the canonical high-level diagram for this repository and includes a numbered reading route, a visual legend, trust-boundary notes, and two focused learning paths.

Read the numbered regions as a **learning sequence**, not as a chronological runtime pipeline. The diagram intentionally separates the Execution Layer (EL), Consensus Layer (CL), Validator Client (VC), Engine API, and the two P2P networks.

## Purpose and prerequisites

This chapter establishes the component boundaries of a post-Merge Ethereum node. It is the conceptual reference for the detailed execution, consensus, networking, API, validator, and node-operation chapters.

**Prerequisites:** basic blockchain concepts, transactions, hashes, signatures, and peer-to-peer networking.

## Core components

A standard post-Merge node needs an Execution Client and a Consensus Client to follow Ethereum's chain:

1. **Execution Client (EL):** maintains execution-layer chain data and state, applies transaction and EVM rules, manages a local transaction pool, exchanges execution data with peers, exposes Execution JSON-RPC, and builds or validates execution payloads.
2. **Consensus Client (CL):** follows the Beacon Chain, processes consensus blocks and attestations, maintains consensus state, runs fork choice, tracks justified/finalized checkpoints, exposes the Beacon API, and coordinates execution through the Engine API.
3. **Validator Client (VC), optional:** used by operators who participate as validators. It manages validator duties and signing-key access and signs validator messages. It is not a third consensus layer, and a non-validator node does not need active validator keys.

The EL and CL are distinct protocol clients, not two independent application blockchains. A Beacon block carries an execution payload. The CL applies consensus rules and uses the EL to determine execution validity; the EL does not independently choose the canonical Beacon Chain head or finalize checkpoints.

## Interfaces and trust boundaries

| Interface | Provider | Main consumers | Purpose and trust boundary |
|---|---|---|---|
| Execution JSON-RPC | EL | Wallets, dApps, scripts, developer tools | Execution queries, simulation, and signed transaction submission. Treat responses as statements from the RPC provider unless independently verified. |
| Beacon API | CL | Operators, monitoring systems, validator software, supported applications | Consensus queries and supported validator-related operations. Restrict privileged endpoints and trusted callers. |
| Engine API | EL, consumed by the local CL | The paired local CL and EL | Authenticated inter-client coordination for fork-choice updates, payload construction, and payload validation. It is a privileged local RPC boundary, not a public dApp API or P2P protocol. |

The Engine API specification requires JWT authentication. Authentication does not replace network isolation: the Engine API should remain private and reachable only by the intended client pair.

## Distinct validity responsibilities

- **Execution validity:** the EL applies fork-specific transaction, EVM, state-transition, and execution-payload rules.
- **Consensus validity:** the CL applies Beacon block, attestation, state-transition, fork-choice, and finality rules.
- **Application observations:** an RPC provider may report inclusion, a current head, a safe head, or finality. These are not interchangeable guarantees.

A signed Beacon block is not automatically execution-valid. An execution-valid payload is not, by itself, enough to establish that its containing Beacon block is the canonical or finalized chain. The CL processes execution status together with consensus state; exact import and fork-choice behavior depends on the active fork and client state.

## Two separate P2P networks

The two clients participate in different peer networks:

- The **execution network** exchanges transactions and execution-chain data through the execution networking stack.
- The **consensus network** exchanges Beacon blocks, attestations, and other consensus objects through the consensus networking stack.

A machine can therefore maintain two independent peer sets. The Engine API connects the local EL and CL only; it does not gossip data between different Ethereum nodes.

## Implementation and deployment boundaries

Protocol specifications define required behavior; they do not prescribe one universal internal database, process layout, cache, thread model, or deployment topology. Physical storage, pruning, RPC exposure, and optional validator integration vary by client and configuration.

The VC is shown separately in the overview map to make its signing role and key boundary explicit. Some client distributions package validator software with the consensus client, while other deployments separate it. External builders, relays, remote signers, and monitoring agents are optional ecosystem or operational components, not mandatory parts of every node.

## Further reading

- [What Is an Ethereum Node?](what-is-an-ethereum-node.md)
- [Architecture Overview Map](../diagrams/node-architecture.md)
- [Execution Layer Overview](../02-execution-layer/execution-layer-overview.md)
- [Consensus Layer Overview](../03-consensus-layer/consensus-layer-overview.md)
- [Engine API](../05-client-communication/engine-api.md)
- [Networking Overview](../07-networking/overview.md)
- [Node Security](../06-node-operation/node-security.md)

## Primary sources

- [Ethereum.org — Node Architecture](https://ethereum.org/en/developers/docs/nodes-and-clients/node-architecture/)
- [Execution APIs — Engine API](https://github.com/ethereum/execution-apis/tree/main/src/engine)
- [Execution APIs — Engine API authentication](https://github.com/ethereum/execution-apis/blob/main/src/engine/common.md)
- [Consensus Specifications](https://github.com/ethereum/consensus-specs)
- [Ethereum Network Specifications](https://github.com/ethereum/network-specs)
