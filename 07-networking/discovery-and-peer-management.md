# Peer Discovery and Peer Management

## Discovery versus an established peer connection

Discovery allows a node to learn about potential peers. A discovered node record does not mean a secure, healthy, or protocol-compatible peer connection has already been established.

The connection process includes transport setup, identity/capability negotiation, protocol compatibility, and subsequent message validation.

## ENR: Ethereum Node Record

An Ethereum Node Record (ENR) is a signed record that advertises a node's identity and connection-related metadata. Records can be updated as endpoints or capabilities change. The signature binds the record to its node identity; it does not certify honest behavior.

## Discovery protocols

The Ethereum execution and consensus stacks use discovery mechanisms documented in their respective specifications:
- devp2p discovery protocols, including Discovery v4 and Discovery v5;
- consensus-layer discv5 integrated with the libp2p networking stack.

The existence of a protocol in the wider ecosystem does not imply every client enables it in every configuration.

## Peer management

A client may manage peers using maximum and minimum peer counts; connection diversity and subnet considerations; peer scores and message-validation results; request timeouts and rate limits; message-size and queue limits; static/trusted peer configuration; and bans or temporary disconnections.

These mechanisms protect availability and reduce resource-exhaustion risks, but their values and policies may be implementation-specific.

## Security concepts

- **Eclipse risk:** an attacker attempts to surround a node with attacker-controlled peers, limiting its view of the network.
- **DoS/resource exhaustion:** malicious peers send excessive, expensive, malformed, or oversized requests/messages.
- **Peer identity versus reputation:** a valid cryptographic identity does not prove that a peer provides correct or timely data.
- **Diversity:** connections across independent operators and network paths can reduce correlated failure risk.

## Sources

- [devp2p Discovery v4](https://github.com/ethereum/devp2p/tree/master/discv4)
- [devp2p Discovery v5](https://github.com/ethereum/devp2p/tree/master/discv5)
- [Consensus P2P Interface](https://github.com/ethereum/consensus-specs/blob/master/specs/phase0/p2p-interface.md)
