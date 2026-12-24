# Learning Path: Ethereum Node Architecture

This path is dependency-aware. The order is designed to build a correct mental model before introducing protocol internals and client implementation details.

## Stage 0 — Required foundations

**Learn first:** blocks, transactions, hashes, signatures, accounts, Merkle proofs, peer-to-peer networking, and the EVM at a high level.

**Outcome:** understand why a blockchain needs both state transition and agreement on ordering.

Recommended material: [What Is an Ethereum Node?](01-node-overview/what-is-an-ethereum-node.md), [Glossary](glossary.md), and the introductory sections of the Ethereum developer docs.

## Stage 1 — The post-Merge node model

Read:
1. [Node Architecture](01-node-overview/node-architecture.md)
2. [Node Types](01-node-overview/node-types.md)

Understand:
- why an Ethereum node uses both an EL and a CL;
- why a validator client is optional and operationally distinct;
- why the Engine API, Execution JSON-RPC, and Beacon API are separate interfaces;
- why EL and CL have distinct peer networks.

**Checkpoint:** draw the node architecture from memory and label every process, peer network, and API boundary.

## Stage 2 — Execution internals

Read:
1. [Execution Layer Overview](02-execution-layer/execution-layer-overview.md)
2. [Execution Clients](02-execution-layer/execution-clients.md)
3. [Transaction Lifecycle](02-execution-layer/transaction-lifecycle.md)
4. [Transaction Pool](02-execution-layer/txpool.md)
5. [EVM Overview](02-execution-layer/evm-overview.md)
6. [State and Storage](02-execution-layer/state-and-storage.md)
7. [State Transition](02-execution-layer/state-transition.md)

**Checkpoint:** explain how a signed transaction is admitted by one node, propagated, selected for a payload, executed in order, and reflected in the state root. Explain why txpool policy is not consensus.

## Stage 3 — Consensus internals

Read:
1. [Consensus Layer Overview](03-consensus-layer/consensus-layer-overview.md)
2. [Beacon Chain](03-consensus-layer/beacon-chain.md)
3. [Proof of Stake](03-consensus-layer/proof-of-stake.md)
4. [Attestations](03-consensus-layer/attestations.md)
5. [Fork Choice and Gasper](03-consensus-layer/fork-choice.md)
6. [Finality](03-consensus-layer/finality.md)
7. [Sync Committees](03-consensus-layer/sync-committees.md)
8. [Block Proposal](03-consensus-layer/block-proposal.md)
9. [Proposer-Builder Separation](03-consensus-layer/proposer-builder-separation.md)

**Checkpoint:** distinguish head selection from checkpoint finality. Explain what an attestation votes for and how the same message contributes to two different consensus mechanisms.

## Stage 4 — Interfaces and cross-client workflows

Read:
1. [Engine API](05-client-communication/engine-api.md)
2. [Engine API Workflows](05-client-communication/engine-api-workflows.md)
3. [Execution JSON-RPC](05-client-communication/execution-json-rpc.md)
4. [Beacon API](05-client-communication/beacon-api.md)

**Checkpoint:** draw separate payload-building and payload-validation diagrams. Explain which interface a wallet, validator client, and consensus client use.

## Stage 5 — P2P networking

Read:
1. [Networking Overview](07-networking/overview.md)
2. [Execution Network](07-networking/execution-network.md)
3. [Consensus Network](07-networking/consensus-network.md)
4. [Discovery and Peer Management](07-networking/discovery-and-peer-management.md)

**Checkpoint:** describe the transport, discovery, gossip, and request/response layers without conflating EL and CL networks.

## Stage 6 — Validator and node operations

Read:
1. [Validator Overview](04-validator-client/validator-overview.md)
2. [Validator Lifecycle](04-validator-client/validator-lifecycle.md)
3. [Validator Operations](04-validator-client/validator-operations.md)
4. [Node Synchronization](06-node-operation/node-synchronization.md)
5. [Full Node](06-node-operation/full-node.md)
6. [Archive Node](06-node-operation/archive-node.md)
7. [Light Client](06-node-operation/light-client.md)
8. [Node Security](06-node-operation/node-security.md)
9. [Monitoring and Operations](06-node-operation/monitoring-and-operations.md)

**Checkpoint:** be able to reason about weak-subjectivity checkpoints, slashing risks, JWT boundaries, RPC exposure, data retention, and client health.

## Stage 7 — Real implementation study

Choose one EL and one CL, then compare their implementation with the normative specifications.

Suggested starting points:
- EL: [Geth](https://github.com/ethereum/go-ethereum) or [Reth](https://github.com/paradigmxyz/reth)
- CL: [Lighthouse](https://github.com/sigp/lighthouse) or [Prysm](https://github.com/OffchainLabs/prysm)

For each implementation study:
1. Pin the exact release tag or commit.
2. Locate the relevant API handler, state transition, networking, or fork-choice component.
3. Trace a real call or message from input to state change.
4. Compare behavior to the fork-specific specification.
5. Record where the implementation adds caching, concurrency, persistence, or operational policy.

**Final project:** trace one transaction from JSON-RPC submission through local pool admission, peer propagation, payload construction, EVM execution, Beacon block proposal, fork choice, and finality. Document every cross-client boundary and the evidence for each step.
