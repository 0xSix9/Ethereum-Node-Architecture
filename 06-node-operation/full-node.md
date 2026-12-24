# Full Node

## Definition

A full node downloads and validates blockchain data according to its synchronization strategy and maintains the current state needed to follow the chain and serve supported queries.

In a post-Merge deployment, full-node operation involves both an Execution Client and a Consensus Client. Running only an EL does not provide the complete post-Merge Proof of Stake node.

## Validation and synchronization

A full node verifies data rather than blindly trusting an external RPC response. The exact starting point and synchronization method depend on the client and configuration. A snapshot-assisted sync can accelerate setup; it does not mean that every historical state version will be retained forever.

## Data retention

Full nodes commonly prune historical data that is not needed for their configured workload. Historical block bodies, receipts, state trie nodes, indexes, and consensus data have different retention behavior.

Do not define a full node by a single fixed retention window. Consult the selected client's current documentation and command-line options.

## Typical uses

- running a self-operated RPC endpoint;
- independently following and validating the chain;
- broadcasting transactions through one's own node;
- supporting validators when paired with a VC;
- verifying data without relying entirely on a third-party provider.

## Limitations

A pruned full node may not answer arbitrary historical-state queries. Applications that require old account or contract state may need an archive-capable service or a separate indexing system.

## References

- [Ethereum Nodes and Clients](https://ethereum.org/en/developers/docs/nodes-and-clients/)
- [Geth documentation](https://geth.ethereum.org/docs)
