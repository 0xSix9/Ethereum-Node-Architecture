# PeerDAS and Blob Data Availability

## Purpose and scope

PeerDAS (Peer Data Availability Sampling) changes how Ethereum nodes distribute and check blob data. Instead of requiring every node to download every byte of every blob, the protocol extends blob data, distributes it as columns across consensus-network subnets, and lets nodes sample and custody assigned subsets.

PeerDAS is part of the Fusaka upgrade and is active on Ethereum Mainnet in this repository's 24 December 2026 research snapshot. See [Protocol and Fork Status](../protocol-status.md).

This chapter explains the data model and node responsibilities. It does not replace the Fulu consensus networking and data-availability specifications.

**Prerequisites:** blobs and EIP-4844, KZG commitments, Beacon blocks, consensus P2P, and basic erasure coding.

## 1. Data availability is not execution validity

These questions are different:

- **Data availability:** can the network provide the blob data needed by users to retrieve and reconstruct it?
- **Data integrity:** does a supplied cell match the cryptographic commitment?
- **Execution validity:** does the execution payload follow the execution rules and produce the committed execution result?
- **Consensus validity:** does the Beacon block satisfy the consensus state-transition and fork-choice rules?

A KZG proof authenticates a cell against the relevant commitment. A sample that verifies is not, by itself, proof that every other part of the blob is available. Data availability sampling derives probabilistic confidence from multiple samples and the protocol's erasure-coding and network assumptions.

A node must not treat an RPC response, a single valid cell, or a proposer signature as a substitute for the protocol's availability checks.

## 2. Why extend blobs?

With ordinary replication, every full node would need to receive all blob data. That becomes increasingly expensive as blob throughput grows.

PeerDAS uses a one-dimensional erasure-code extension. Conceptually, each blob is represented as a row of original data plus additional coded data. The extension creates redundancy: the original data can be reconstructed from a sufficient subset of the extended data.

The Fulu data-availability specification represents the extended data as cells arranged into a matrix. In the current specification, the matrix has 128 columns. A column contains one cell for each blob row in the block; a DataColumnSidecar carries the column and its associated commitments, proofs, and inclusion proof.

The 128 columns are not 128 independent blobs. They are coded slices of the extended data matrix.

## 3. Cells, columns, and KZG proofs

The main objects are:

| Object | Role |
|---|---|
| Blob | The original data object committed to by the execution payload / Beacon block context |
| Extended blob | Original blob data plus erasure-coded extension |
| Cell | A small authenticated piece of the extended blob |
| Column | Cells at the same column index across the block's blob rows |
| Data column sidecar | Network object carrying a column and the data needed to authenticate it |
| KZG commitment | Commitment to the polynomial representation of blob data |
| KZG proof | Cryptographic proof used to verify a cell against its commitment |
| Column subnet | Consensus P2P gossip topic associated with one column index |

The cell proof answers an integrity question: does this cell match the commitment? The sampling protocol answers an availability question: are enough independently selected parts obtainable to provide confidence that the full data can be reconstructed?

Do not conflate a KZG proof with a Merkle proof or with an execution state proof. They authenticate different structures.

## 4. Custody: which data a node keeps

A node's custody assignment is derived deterministically from its node identity and the protocol's custody parameters. Nodes advertise and serve the columns they are responsible for.

The Fulu specification defines minimum custody and sampling parameters. The user-facing requirements also depend on whether the node serves validators and on the validators' combined effective balance. At the Fusaka Mainnet configuration, a non-validator full node has a lower minimum custody obligation than a node serving validators; large validator deployments have proportionally higher requirements, with a supernode serving all columns at the upper threshold.

Do not hard-code custody counts from an explainer into a client configuration. The active network preset, validator balance, node role, and client release determine the applicable requirement. Consult the current [PeerDAS roadmap](https://ethereum.org/roadmap/fusaka/peerdas/) and the pinned [Fulu data-availability specification](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/fulu/das-core.md).

Custody is persistent responsibility; sampling is a per-slot availability check. They are related but not interchangeable.

## 5. Sampling and reconstruction

A simplified node workflow is:

1. Derive the node's custody groups and corresponding columns.
2. Subscribe to the column subnets needed for custody and sampling.
3. Receive data-column sidecars from peers and validate their structure, headers, commitments, and proofs under the consensus networking rules.
4. Sample additional columns according to the active protocol configuration.
5. Request missing samples through the specified peer request/response path when appropriate.
6. Use successful samples as input to the protocol's data-availability decision.
7. When enough columns are available, reconstruct missing columns and cross-seed them to help repair gaps in the network.
8. Retain the columns required by the node's custody assignment for the prescribed retention period.

In the Fulu design, at least half of the extended data columns are sufficient for reconstruction. For the 128-column matrix, that threshold is 64 columns. This is a reconstruction threshold, not the ordinary per-slot sampling count.

A node does not need to download all 128 columns just to perform its normal sampling duty. A node that holds all columns can help reconstruct and redistribute data, but it has a correspondingly higher bandwidth and storage burden.

## 6. Where PeerDAS sits in node architecture

PeerDAS is primarily a Consensus Layer networking and data-availability mechanism:

- The CL participates in the consensus P2P network and column-subnet gossip.
- Beacon blocks carry the commitments and context needed to authenticate blob data.
- Data column sidecars are validated and processed under consensus networking rules.
- The EL remains responsible for transaction and execution-payload rules.
- The Engine API coordinates EL–CL execution work; it is not the column gossip network.

This boundary matters. PeerDAS does not move transaction execution into the Consensus Layer, and the EL/CL split does not disappear.

See [Consensus Network](consensus-network.md), [Execution–Consensus Communication](../05-client-communication/execution-consensus-communication.md), and the [architecture map](../diagrams/node-architecture.md).

## 7. Failure and security considerations

### Missing or delayed columns

A node may fail to receive a column because of peer churn, a network partition, an unavailable peer, or an implementation/operational fault. Request/response recovery and reconstruction help, but they depend on sufficient independent data being reachable before the relevant protocol deadlines.

### Eclipse and correlated-peer risk

Sampling is only useful when the node's peer view is sufficiently diverse. An attacker that controls or isolates a node's relevant peers can degrade its view of availability. Peer diversity, discovery health, request limits, and monitoring are therefore part of the availability story.

### Invalid sidecars and proofs

Nodes must reject or ignore data according to the exact gossip validation rules. A malformed sidecar, invalid inclusion proof, or invalid cell proof must not be treated as valid availability evidence.

### Resource exhaustion

Column gossip and reconstruction consume bandwidth, memory, CPU, and storage. Implementations need bounded queues, request limits, validation before expensive processing where required, and peer scoring. Do not assume that an RPC firewall protects the P2P data path.

### Custody is not a guarantee of honesty

A peer identity or custody advertisement does not prove that a peer will serve correct data. The node validates the cryptographic material and relies on the protocol's sampling and network assumptions, not on a peer's assertion.

## 8. What a node operator should monitor

- Consensus-client sync state and head/finality progression.
- Column-subnet peer connectivity and peer diversity.
- Missing or late sidecars and sampling failures.
- Custody storage, retention, and disk pressure.
- Bandwidth, request failures, reconstruction activity, and CPU load.
- Client versions and compatibility with the active fork.

The exact metrics and names are client-specific. Pin operational instructions to the client and release being deployed.

## Summary

PeerDAS distributes extended blob data as 128 columns over consensus-network subnets. Nodes custody assigned columns, sample additional columns to assess availability, verify cells against KZG commitments, and can reconstruct missing data when they obtain at least half of the columns. It changes the data-availability responsibilities of nodes; it does not replace execution validation, consensus validity, or the EL–CL Engine API boundary.

## Check your understanding

1. Why is a valid KZG cell proof not equivalent to proof that the entire blob is available?
2. What is the difference between custody and sampling?
3. Why does the node's peer set matter to availability sampling?
4. Why is the 64-of-128 reconstruction threshold not the same as the per-slot sampling target?
5. Which client and P2P network process data-column sidecars?

## Primary sources

- [EIP-7594 — PeerDAS](https://eips.ethereum.org/EIPS/eip-7594)
- [Fusaka Mainnet announcement](https://blog.ethereum.org/2025/11/06/fusaka-mainnet-announcement)
- [PeerDAS overview and node requirements](https://ethereum.org/roadmap/fusaka/peerdas/)
- [Consensus Specifications — Fulu data availability sampling core, pinned commit](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/fulu/das-core.md)
- [Consensus Specifications — Fulu P2P interface, pinned commit](https://github.com/ethereum/consensus-specs/tree/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/fulu)
