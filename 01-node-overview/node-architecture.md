# Ethereum Node Architecture

## Start with the architecture map

Begin with the [Ethereum Node Architecture — Overview Map](../diagrams/node-architecture.md). It is the canonical high-level diagram for this repository and includes the main client boundaries, APIs, peer networks, PeerDAS, and fork-specific learning paths.

Read the map as a logical architecture, not as a chronological runtime pipeline. It intentionally separates the Execution Layer (EL), Consensus Layer (CL), Validator Client (VC), Engine API, and the two P2P networks.

## Purpose and prerequisites

This chapter establishes the component boundaries of a post-Merge Ethereum node. It is the conceptual reference for the detailed execution, consensus, networking, API, validator, and node-operation chapters.

**Prerequisites:** basic blockchain concepts, transactions, hashes, signatures, and peer-to-peer networking.

## Core components

A standard post-Merge node needs an Execution Client and a Consensus Client to follow Ethereum's chain:

1. **Execution Client (EL):** maintains execution-layer chain data and state, applies transaction and EVM rules, manages a local transaction pool, exchanges execution data with peers, exposes Execution JSON-RPC, and builds or validates execution payloads.
2. **Consensus Client (CL):** follows the Beacon Chain, processes consensus blocks and attestations, maintains consensus state, runs fork choice, tracks justified/finalized checkpoints, handles consensus networking and data availability, and coordinates execution through the Engine API.
3. **Validator Client (VC), optional:** used by operators who participate as validators. It manages validator duties and signing-key access and signs validator messages. It is not a third consensus layer, and a non-validator node does not need active validator keys.

The EL and CL are distinct protocol clients, not two independent application blockchains. A Beacon block carries execution-related data according to the active fork. The CL applies consensus rules and uses the EL to determine execution validity; the EL does not independently choose the canonical Beacon Chain head or finalize checkpoints.

## Interfaces and trust boundaries

| Interface | Provider | Main consumers | Purpose and trust boundary |
|---|---|---|---|
| Execution JSON-RPC | EL | Wallets, dApps, scripts, developer tools | Execution queries, simulation, and signed transaction submission. Treat responses as statements from the RPC provider unless independently verified. |
| Beacon API | CL | Operators, monitoring systems, validator software, supported applications | Consensus queries and supported validator-related operations. Restrict privileged endpoints and trusted callers. |
| Engine API | EL, consumed by the local CL | The paired local CL and EL | Authenticated inter-client coordination for fork-choice updates, payload construction, and payload validation. It is a privileged local RPC boundary, not a public dApp API or P2P protocol. |

The Engine API uses JWT authentication. Authentication does not replace network isolation: the Engine API should remain private and reachable only by the intended client pair.

## Distinct validity and availability responsibilities

- **Execution validity:** the EL applies fork-specific transaction, EVM, state-transition, and execution-payload rules.
- **Consensus validity:** the CL applies Beacon block, attestation, state-transition, fork-choice, and finality rules.
- **Data availability:** the consensus networking stack applies the active fork's rules for obtaining and authenticating required blob data. Since Fusaka, PeerDAS provides custody, sampling, and reconstruction.
- **Application observations:** an RPC provider may report inclusion, a current head, a safe head, or finality. These are not interchangeable guarantees.

A signed Beacon block is not automatically execution-valid. An execution-valid payload is not, by itself, enough to establish that its containing Beacon block is the canonical or finalized chain. Data availability is another distinct question: a commitment or one valid sample is not proof that all blob data can be reconstructed.

## Two separate P2P networks

The two clients participate in different peer networks:

- The **execution network** exchanges transactions and execution-chain data through the execution networking stack.
- The **consensus network** exchanges Beacon blocks, attestations, and other consensus objects through the consensus networking stack. Since Fusaka, it also gossips PeerDAS data-column sidecars on column subnets.

A machine can therefore maintain two independent peer sets. The Engine API connects the local EL and CL only; it does not gossip data between different Ethereum nodes.

See [Networking Overview](../07-networking/overview.md), [Consensus Network](../07-networking/consensus-network.md), and [PeerDAS and Data Availability](../07-networking/peer-das-and-data-availability.md).

## Fork-aware architecture

The post-Merge EL / CL split remains the core model, but block and payload workflows evolve across network upgrades.

- The current Mainnet model at the 24 December 2026 snapshot includes Fusaka / PeerDAS.
- Glamsterdam combines Amsterdam on the EL and Gloas on the CL. It is active on Sepolia and Hoodi but not Mainnet at the snapshot date.
- Gloas introduces ePBS: a Beacon block commits to a builder's payload bid, and the payload envelope is revealed later. The PTC and Gloas fork-choice rules handle payload timeliness / availability information.

Do not treat the Gloas workflow as current Mainnet behavior. See [Protocol and Fork Status](../protocol-status.md), [Enshrined PBS](../03-consensus-layer/enshrined-proposer-builder-separation.md), and the [ePBS diagram](../diagrams/enshrined-pbs-gloas.md).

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
- [PeerDAS](../07-networking/peer-das-and-data-availability.md)
- [Node Security](../06-node-operation/node-security.md)

## Primary sources

- [Ethereum.org — Node Architecture](https://ethereum.org/en/developers/docs/nodes-and-clients/node-architecture/)
- [Execution APIs — Engine API](https://github.com/ethereum/execution-apis/tree/main/src/engine)
- [Consensus Specifications](https://github.com/ethereum/consensus-specs)
- [Ethereum Network Specifications](https://github.com/ethereum/network-specs)
- [Protocol and Fork Status](../protocol-status.md)
