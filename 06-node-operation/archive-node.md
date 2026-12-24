# Archive Node

## Definition

An archive node is configured to retain historical state information that a normal pruned node may discard. This allows applications to query account and contract state at older block heights.

Archive storage is not simply "all blocks forever." Historical block data, receipts, state versions, indexes, and traces are different datasets and may require different storage or indexing configuration.

## Why archive data is expensive

Each block changes the execution state. To answer arbitrary historical state queries efficiently, an archive-capable system must preserve the necessary historical state data or maintain a data structure from which it can be reconstructed. This increases disk and database I/O requirements.

## Use cases

- block explorers and analytics;
- historical DeFi and account-state research;
- forensic investigations;
- debugging contract behavior at past block heights;
- services that need historical `eth_call` or state queries.

## Archive mode is client-specific

Clients have different archive modes and database designs. Before selecting one, verify whether historical state is retained for every block or under a specific scheme, which RPC methods and historical queries are supported, whether traces or indexes require separate configuration, and the disk, memory, and I/O profile for the chosen release.

## Security and operations

Archive infrastructure often serves high-volume queries and should be isolated from validator-critical processes where practical. Apply RPC access controls, resource limits, backups, monitoring, and upgrade testing.

## References

- [Ethereum Nodes and Clients](https://ethereum.org/en/developers/docs/nodes-and-clients/)
- [Geth documentation](https://geth.ethereum.org/docs)
- [Erigon documentation](https://docs.erigon.tech/)
