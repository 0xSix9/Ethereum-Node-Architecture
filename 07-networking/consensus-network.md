# Consensus-Layer P2P Network

## Purpose

The consensus networking stack allows Consensus Clients to exchange Beacon Chain blocks, attestations, and other consensus messages. Since Fusaka, it also distributes PeerDAS data-column sidecars. It is independent of the Execution Client's devp2p / ETH network.

## libp2p

Ethereum consensus clients use a libp2p-based networking stack. The consensus P2P specification defines the interoperability profile, network interactions, and message encoding for the relevant protocol version.

The stack includes discovery, peer connections, gossip dissemination, and request/response protocols. The application layer defines how Beacon objects are encoded, validated, and handled.

## Gossipsub

Gossipsub is used to disseminate consensus objects to peers subscribed to relevant topics. Topics separate message classes such as Beacon blocks, aggregate attestations, and other consensus objects.

A node does not simply forward arbitrary messages. It checks topic/fork context, encoding, size limits, signatures, and application-specific validity rules. Peer scoring and validation outcomes help protect the network from malformed or spam messages.

## PeerDAS data-column subnets

Fusaka / Fulu adds 128 column subnets for PeerDAS. Extended blob data is encoded into cells and columns; each column index is gossiped on its corresponding subnet. Nodes derive custody assignments, subscribe to relevant subnets, sample additional columns, and validate data-column sidecars and cell proofs under the active rules.

The protocol uses custody and sampling for different purposes:
- **Custody** is the node's assigned responsibility to retain and serve a subset of columns.
- **Sampling** is the per-slot process of obtaining selected columns to assess data availability.
- **Reconstruction** allows recovery of missing data when at least half of the extended columns are available.

The 128-column count and 64-column reconstruction threshold are Fulu specification values. Custody obligations depend on network preset, node role, and validator balance. See [PeerDAS and Data Availability](peer-das-and-data-availability.md) and [the diagrams](../diagrams/peer-das-data-availability.md).

## Gloas consensus networking (testnet / future fork)

Gloas adds consensus P2P objects and retrieval paths for the ePBS workflow, including:
- execution payload bids;
- execution payload envelopes;
- payload-attestation messages;
- data-column sidecars in the Gloas-specific context;
- request/response methods for retrieving execution payload envelopes by range or Beacon block root.

These are not generic Mainnet topics in the 24 December 2026 snapshot. They belong to the Glamsterdam testnet / future-Mainnet specification. See [ePBS](../03-consensus-layer/enshrined-proposer-builder-separation.md), [Gloas P2P interface](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/gloas/p2p-interface.md), and [Protocol and Fork Status](../protocol-status.md).

## Request/response

Gossip efficiently announces messages, but peers also need request/response mechanisms to retrieve data such as blocks and related protocol objects during synchronization or recovery. The consensus P2P specification defines these interaction domains separately.

The exact message families, protocol IDs, request limits, and response rules are fork-specific. Do not infer availability from a gossip topic alone.

## Discovery v5

Consensus clients use discv5 for peer discovery, with ENR records and peer-routing mechanisms integrated into the client networking stack. Discovery identifies potential peers; it does not guarantee the peer is useful or honest.

## Encoding

Consensus networking specifications define serialization and compression conventions for gossip and request/response messages. For example, SSZ serialization and Snappy compression are used in specified contexts. These are interoperability rules and should not be guessed from a client implementation.

## Security considerations

Consensus clients validate messages and apply peer scoring, rate limits, size limits, and queue bounds. Networking parameters can evolve; cite a specific fork/specification when documenting a constant or topic name.

PeerDAS introduces additional availability dependencies on peer diversity, column delivery, proof validation, custody, and reconstruction. Gloas adds bid / envelope timing and PTC message validation on testnets. Neither feature removes the need to validate untrusted network inputs.

## Sources

- [Consensus Specifications — Fulu P2P Interface](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/fulu/p2p-interface.md)
- [Consensus Specifications — Fulu Data Availability](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/fulu/das-core.md)
- [Consensus Specifications — Gloas P2P Interface](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/gloas/p2p-interface.md)
- [Consensus Specifications](https://github.com/ethereum/consensus-specs)
- [Protocol and Fork Status](../protocol-status.md)
