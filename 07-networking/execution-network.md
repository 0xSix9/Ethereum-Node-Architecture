# Execution-Layer P2P Network

## Purpose

The execution networking stack allows Execution Clients to exchange transactions and execution-chain data with other execution peers. It is separate from the consensus-layer networking stack.

## devp2p and RLPx

Ethereum's execution P2P stack is built around the devp2p family of protocols. RLPx provides an encrypted transport for peer connections and negotiated protocol capabilities. The `eth` subprotocol carries execution-layer blockchain information, including transaction exchange and chain synchronization messages.

Do not conflate the RLPx transport with the ETH wire protocol: RLPx carries protocol messages; ETH defines execution-specific message semantics.

## Discovery

Execution clients use discovery mechanisms to find peers. Ethereum's devp2p ecosystem includes discovery protocols such as discv4 and discv5. The exact enabled versions and configuration depend on the client. Nodes may also connect to configured static or trusted peers.

An Ethereum Node Record (ENR) is a signed record that advertises node identity and connection metadata. Treat advertised records as peer-discovery information, not as proof that a peer is honest.

## ETH protocol

Once connected and negotiated, peers can exchange status information, chain synchronization data, and transactions. Protocol message identifiers and message contents are versioned; current implementations should use the active network specification rather than hard-coded historical versions.

Transaction propagation is best-effort. Each peer applies its own validation and txpool policies and may decline to retain a transaction.

## SNAP: state snapshot transfer

The SNAP subprotocol is an optional companion to ETH, not a replacement for it. It supports bulk retrieval of account ranges, storage ranges, and contract bytecode for snapshot synchronization. Responses are authenticated against execution state commitments.

The protocol is versioned. SNAP v2 adds Block Access List retrieval and BAL-based catch-up for the Amsterdam execution fork. Do not assume those messages are available on a network that has not activated that fork.

See [SNAP Protocol](../02-execution-layer/snap-protocol.md) for pivot selection, range proofs, BAL application, and reorganization recovery.

## Security and resilience

Execution clients must defend against malformed messages, oversized payloads, peer misbehavior, resource exhaustion, and connection abuse. Peer scoring, request limits, timeouts, and queue bounds are implementation and protocol-version concerns.

## Sources

- [Ethereum ETH Wire Protocol](https://github.com/ethereum/network-specs/blob/42ceb27d730e562009d3a18dd0737e334623f356/execution/eth.md)
- [Ethereum SNAP Protocol](https://github.com/ethereum/network-specs/blob/42ceb27d730e562009d3a18dd0737e334623f356/execution/snap.md)
- [RLPx Transport Specification](https://github.com/ethereum/devp2p/blob/master/rlpx.md)
- [Ethereum devp2p](https://github.com/ethereum/devp2p)
