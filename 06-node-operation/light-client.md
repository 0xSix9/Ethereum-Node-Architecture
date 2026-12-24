# Ethereum Light Clients

## Why light clients exist

A full node independently downloads and validates substantially more data, but it requires meaningful CPU, memory, bandwidth, and storage. A light client reduces those requirements by verifying selected commitments and proofs and requesting the data it needs from providers or peers.

The phrase *light client* is not one universal implementation model. The consensus and execution layers have different data structures, protocols, and security requirements.

## 1. Consensus light clients

Ethereum's Beacon Chain is designed to support light-client verification. The consensus light-client protocol uses sync committees and authenticated updates to let a resource-constrained client track recent consensus headers without downloading and validating every Beacon block.

At a high level, a light client:

1. Starts from a trusted bootstrap point or checkpoint.
2. Verifies a sync-committee signature over a relevant beacon header.
3. Verifies the proof that the current or next sync committee is authenticated by the relevant Beacon state.
4. Processes optimistic and finality updates according to the light-client specification.
5. Advances its trusted view as valid updates arrive.

A sync committee is not a replacement for the entire validator set. It is a protocol-defined committee used to provide compact signatures for light-client updates. The light client must still enforce fork-version, signature-period, proof, and trust-anchor rules from the correct specification.

## 2. Execution light clients

There is no single universal execution-light-client specification that covers every design. The term can refer to different approaches, including:

- an execution client mode that downloads less data and verifies selected headers;
- a compact client that delegates data retrieval to an RPC provider;
- a client that verifies account or storage proofs against an authenticated execution state root;
- a combined execution/consensus light client that authenticates execution commitments using consensus proofs.

These designs have different trust, availability, privacy, and implementation assumptions. A remote RPC response is not trustless merely because it is returned by a JSON-RPC method.

## 3. Connecting consensus and execution proofs

An account/storage proof is useful only when the state root against which it is checked is itself authenticated. A design that combines a consensus light client with execution proofs must correctly link the execution payload commitment to the consensus-authenticated Beacon data, then verify the MPT proof against the authenticated execution state root.

This is an important architectural boundary: **proof verification has two separate questions**—is the root authenticated, and does the supplied value prove membership under that root?

## 4. Trust assumptions and weak subjectivity

A light client does not automatically remove every trust assumption. The bootstrap checkpoint, update availability, honest-majority assumptions for the relevant sync committee, provider behavior, and implementation correctness all matter.

Ethereum Proof of Stake also has weak-subjectivity considerations. A client that has been offline for a long period may need a sufficiently recent trusted checkpoint to avoid accepting a long-range history that is not safe to distinguish using only local information. See [Node Synchronization](node-synchronization.md).

## 5. Ecosystem status

The light-client ecosystem evolves. Ethereum.org tracks consensus, execution, and combined light-client projects and notes their development status. Do not treat a historical status statement as permanent. Before describing a client as production-ready, check its current release, security review, supported forks, and operational documentation.

## 6. Light client versus RPC client

A browser wallet that sends requests to a hosted RPC endpoint is not necessarily running a light client. It may simply be trusting the provider to return correct data. A genuine light client verifies the relevant consensus data and cryptographic proofs according to its design.

## Sources

- [Ethereum Light Clients](https://ethereum.org/en/developers/docs/nodes-and-clients/light-clients/)
- [Consensus Specifications — Altair Light Client Sync Protocol](https://github.com/ethereum/consensus-specs/blob/master/specs/altair/light-client/sync-protocol.md)
- [Consensus Specifications](https://github.com/ethereum/consensus-specs)
- [Ethereum JSON-RPC: eth_getProof](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_getproof)
