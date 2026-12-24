# Consensus-Layer P2P Network

## Purpose

The consensus networking stack allows Consensus Clients to exchange Beacon Chain blocks, attestations, and other consensus messages. It is independent of the execution client's devp2p/ETH network.

## libp2p

Ethereum consensus clients use a libp2p-based networking stack. The consensus P2P specification defines the interoperability profile, network interactions, and message encoding for the relevant protocol version.

The stack includes discovery, peer connections, gossip dissemination, and request/response protocols. The application layer defines how Beacon objects are encoded, validated, and handled.

## Gossipsub

Gossipsub is used to disseminate consensus objects to peers subscribed to relevant topics. Topics separate message classes such as Beacon blocks, aggregate attestations, and other consensus objects.

A node does not simply forward arbitrary messages. It checks topic/fork context, encoding, size limits, signatures, and application-specific validity rules. Peer scoring and validation outcomes help protect the network from malformed or spam messages.

## Request/response

Gossip efficiently announces messages, but peers also need request/response mechanisms to retrieve data such as blocks and related protocol objects during synchronization or recovery. The consensus P2P specification defines these interaction domains separately.

## Discovery v5

Consensus clients use discv5 for peer discovery, with ENR records and peer-routing mechanisms integrated into the client networking stack. Discovery identifies potential peers; it does not guarantee the peer is useful or honest.

## Encoding

Consensus networking specifications define serialization and compression conventions for gossip and request/response messages. For example, SSZ serialization and Snappy compression are used in specified contexts. These are interoperability rules and should not be guessed from a client implementation.

## Security considerations

Consensus clients validate messages and apply peer scoring, rate limits, size limits, and queue bounds. Networking parameters can evolve; cite a specific fork/specification when documenting a constant or topic name.

## Sources

- [Consensus P2P Interface](https://github.com/ethereum/consensus-specs/blob/master/specs/phase0/p2p-interface.md)
- [Consensus Specifications](https://github.com/ethereum/consensus-specs)
- [Ethereum Node Architecture](https://ethereum.org/en/developers/docs/nodes-and-clients/node-architecture/)
