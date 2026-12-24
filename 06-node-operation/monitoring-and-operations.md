# Node Monitoring and Operations

## Monitor both clients

A post-Merge node is healthy only when its Execution Client and Consensus Client are both operating correctly and communicating through the Engine API. A green process status alone is not evidence that the node is synchronized.

## Core signals

### Execution Client
- synchronization state and current execution block;
- peer count and peer connectivity;
- transaction-pool size and admission/eviction behavior;
- Engine API request latency and payload-validation statuses;
- database size, disk free space, I/O latency, and compaction activity;
- RPC latency, error rates, and request volume.

### Consensus Client
- syncing status and current head slot;
- finalized and justified checkpoints;
- peer count and consensus message participation;
- missed proposal/attestation indicators for validators;
- Engine API connectivity and execution payload status;
- Beacon database size and disk I/O.

### Consensus data availability (Fusaka / PeerDAS)
- column-subnet connectivity and peer diversity;
- missing / delayed data-column sidecars and sampling failures;
- custody storage and retention health;
- reconstruction activity, bandwidth, disk, and CPU pressure.

The metric names are client-specific. A node that is otherwise synchronized can still have a degraded data-availability view if its column peers or sidecar retrieval are unhealthy.

### Validator Client and signer
- validator duties received and completed;
- attestation inclusion and proposal success;
- signer availability and latency;
- slashing-protection database health;
- unexpected duplicate instances or key-loading failures.

## Logs, metrics, and alerts

Use each client's documented metrics and logging interfaces. Metric names differ across implementations and releases; dashboards should be versioned with the client configuration they monitor.

Useful alerts include EL or CL remaining unsynchronized beyond an expected period, finalized checkpoint progression stopping, EL–CL Engine API errors or authentication failures increasing, peer count dropping unexpectedly, disk free space or I/O latency crossing an operational threshold, validator duties being missed, and signer service becoming unavailable or receiving suspicious requests.

Avoid alerting only on absolute block height. Slot timing, missed slots, reorgs, and client sync behavior require context.

## Upgrades

Network upgrades require compatible EL and CL versions. Follow both clients' release notes and fork compatibility instructions. Upgrade sequencing and restart requirements are client-specific. For validators, plan upgrades with enough time to preserve duties while avoiding concurrent signing instances.

## Backups and recovery

Back up configuration, JWT secrets, validator keys according to their security model, slashing-protection data, and any other state required for recovery. Do not assume that copying a live database directory is a consistent backup. Follow client procedures and test restoration.

## Incident response priorities

1. Preserve validator signing safety.
2. Determine whether EL, CL, Engine API, networking, or host resources are the root cause.
3. Avoid speculative restarts that could corrupt state or duplicate signers.
4. Capture relevant logs, client versions, metrics, and recent configuration changes.
5. Follow client-specific recovery guidance and verify head/finality after recovery.

## References

- [Geth documentation](https://geth.ethereum.org/docs)
- [Lighthouse Book](https://lighthouse-book.sigmaprime.io/)
- [Prysm Documentation](https://docs.prylabs.network/)
