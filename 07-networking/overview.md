# Ethereum P2P Networking Overview

## Two peer networks

A post-Merge Ethereum node does not use one shared P2P protocol for everything. The Execution Client and Consensus Client each participate in a distinct peer network.

- The **execution network** propagates transactions and exchanges execution-chain data.
- The **consensus network** propagates Beacon blocks, attestations, and other consensus-layer messages.

The Engine API connects the local EL and CL. It is not a P2P network and is not used to gossip data between different nodes.

## Why the separation exists

The two layers have different data models and networking requirements. Execution peers exchange transactions and execution-chain synchronization data. Consensus peers propagate consensus objects with slot-sensitive timing and protocol-defined gossip validation.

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
| Message dissemination | ETH transaction and chain-data exchange | Gossipsub topics for consensus objects |
| Request/response | ETH protocol message families | Consensus Req/Resp protocols |
| Main data | Transactions and execution chain data | Beacon blocks, attestations, and consensus objects |

Exact protocol versions and parameters evolve. Use the relevant network specification and client release documentation.

## Security implications

P2P networking is an attack surface. Implementations validate messages, limit sizes and queues, manage peer scores, and protect against resource exhaustion and malformed data. An RPC firewall does not replace P2P security controls.

## Further reading

- [Execution Network](execution-network.md)
- [Consensus Network](consensus-network.md)
- [Discovery and Peer Management](discovery-and-peer-management.md)
- [P2P Topology Diagram](../diagrams/p2p-network-topology.md)

## Primary sources

- [Ethereum Network Specifications](https://github.com/ethereum/network-specs)
- [Ethereum devp2p](https://github.com/ethereum/devp2p)
- [Consensus P2P Interface](https://github.com/ethereum/consensus-specs/blob/master/specs/phase0/p2p-interface.md)
