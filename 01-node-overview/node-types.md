# Ethereum Node Types and Operating Roles

The phrase *node type* is often used for two separate dimensions: **data availability/retention** and **operational role**. Keeping them separate avoids a common category error.

## 1. Data and verification models

### Full node

A full node independently verifies the chain from a trusted starting point and maintains the data needed to follow the current chain and answer supported queries. A node may use a snapshot- or checkpoint-assisted synchronization strategy and still perform substantial validation; the exact guarantees depend on the sync method and client.

"Full node" does not mean that every historical state version is retained forever. Clients may prune data that is no longer needed for normal operation.

### Archive node

An archive node retains historical state data so that applications can query state at old block heights. Archive capabilities and storage layouts vary by client and configuration. Do not assume that every archive mode stores identical indexes or supports every historical query in the same way.

An archive node is not simply a full node with a larger database: the relevant distinction is availability of historical state, not merely the size of the directory.

### Light client

A light client reduces resource requirements by verifying selected summaries and proofs rather than downloading, storing, and executing all network data. Ethereum's consensus light-client design uses sync-committee signatures and authenticated updates. Execution-layer light-client designs and implementations have a separate and evolving scope.

See [Light Clients](../06-node-operation/light-client.md).

## 2. Operational role

- **Non-validator node:** follows and verifies the chain, participates in P2P networking, and may serve RPC requests.
- **Validator deployment:** combines an EL, CL, and validator software holding or accessing validator signing keys.
- **RPC provider:** an operational service role. It may run full or archive infrastructure and may expose a remote API. An RPC endpoint is not itself a node type or a proof of trustlessness.

## These dimensions are independent

A validator deployment normally relies on full execution and consensus infrastructure, but "validator" is not a storage class. An archive node can be non-validating. A light client can access Ethereum without running a full node. A remote RPC provider may serve data from infrastructure that the application cannot inspect.

## Questions to ask when evaluating a node

1. Which data does it download and independently verify?
2. Which historical data and state versions does it retain?
3. Which trust anchors or weak-subjectivity checkpoints does its sync process use?
4. Does it run an EL, a CL, both, or a light-client combination?
5. Which APIs are exposed, and who can access them?

## References

- [Ethereum Nodes and Clients](https://ethereum.org/en/developers/docs/nodes-and-clients/)
- [Ethereum Light Clients](https://ethereum.org/en/developers/docs/nodes-and-clients/light-clients/)
