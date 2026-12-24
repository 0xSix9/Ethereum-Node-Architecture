# Ethereum P2P Networking Overview

## Two peer networks

A post-Merge Ethereum node does not use one shared P2P protocol for everything. The Execution Client and Consensus Client each participate in a distinct peer network.

- The **execution network** propagates transactions and exchanges execution-chain data.
- The **consensus network** propagates Beacon blocks, attestations, and other consensus-layer messages.
- Since Fusaka, the consensus networking stack also distributes PeerDAS data-column sidecars across column subnets.

The Engine API connects the local EL and CL. It is not a P2P network and is not used to gossip data between different nodes.

## Why the separation exists

The two layers have different data models and networking requirements. Execution peers exchange transactions and execution-chain synchronization data. Consensus peers propagate consensus objects with slot-sensitive timing and protocol-defined gossip validation. PeerDAS adds a data-availability distribution path to the consensus network without turning the CL into the execution engine.

## Networking stack concepts

For either network, distinguish:
- **Transport:** how bytes are sent between connected peers.
- **Discovery:** how a node learns about potential peers.
- **Handshake and identity:** how peers identify capabilities and network context.
- **Gossip:** efficient dissemination of messages to subscribed peers.
- **Request/response:** retrieval of blocks, headers, state-related data, or other protocol objects.
- **Peer management:** scoring, rate limits, connection limits, and disconnection behavior.

## High-level comparison

| Concern | Execution network | Consensus network |
|---|---|---|
| Main stack | devp2p / RLPx / ETH protocol | libp2p |
| Discovery | Execution discovery protocols (client/config dependent) | discv5 integrated with libp2p |
| Message dissemination | ETH transaction and chain-data exchange | Gossipsub topics for consensus objects and PeerDAS data columns |
| Request/response | ETH protocol message families | Consensus Req/Resp protocols, including fork-specific object retrieval |
| Main data | Transactions and execution chain data | Beacon blocks, attestations, data-column sidecars, and other consensus objects |

Exact protocol versions and parameters evolve. Use the relevant network specification and client release documentation.

## PeerDAS and data-column subnets

In the Fusaka / Fulu design, extended blob data is divided into 128 columns. Each column index is associated with a consensus-network subnet. Nodes custody assigned columns, sample additional columns, validate the required proofs, and may reconstruct missing data when enough columns are available.

This is a consensus P2P data-availability mechanism. It does not replace execution transaction propagation, EVM execution, or the Engine API. See [PeerDAS and Data Availability](peer-das-and-data-availability.md) and the [PeerDAS flow diagrams](../diagrams/peer-das-data-availability.md).

## Fork-aware networking

Networking is fork-dependent. For example:
- Fusaka / Fulu PeerDAS is active on Mainnet in the 24 December 2026 snapshot.
- Gloas adds consensus P2P objects and request/response flows for execution payload bids, payload envelopes, and payload attestations. In this snapshot, those are Glamsterdam testnet / future-Mainnet rules.

Do not treat a topic name or message introduced by a future fork as a Mainnet requirement. See [Protocol and Fork Status](../protocol-status.md).

## Security implications

P2P networking is an attack surface. Implementations validate messages, limit sizes and queues, manage peer scores, and protect against resource exhaustion and malformed data. An RPC firewall does not replace P2P security controls.

For PeerDAS, peer diversity matters because sampling depends on obtaining data from an adequately diverse network view. For Gloas, builder bids, envelopes, and payload-attestation messages add fork-specific validation and timing concerns.

## Further reading

- [Execution Network](execution-network.md)
- [Consensus Network](consensus-network.md)
- [PeerDAS and Data Availability](peer-das-and-data-availability.md)
- [Discovery and Peer Management](discovery-and-peer-management.md)
- [P2P Topology Diagram](../diagrams/p2p-network-topology.md)
- [ePBS / Gloas Diagram](../diagrams/enshrined-pbs-gloas.md)

## Primary sources

- [Ethereum Network Specifications](https://github.com/ethereum/network-specs)
- [Ethereum devp2p](https://github.com/ethereum/devp2p)
- [Consensus P2P Interface](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/fulu/p2p-interface.md)
- [Gloas P2P Interface](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/gloas/p2p-interface.md)
- [Protocol and Fork Status](../protocol-status.md)
