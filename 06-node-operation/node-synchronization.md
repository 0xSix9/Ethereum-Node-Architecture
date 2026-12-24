# Node Synchronization

## Synchronization is layer-specific

A post-Merge node has two clients with different data and synchronization responsibilities:

- The **Execution Client** synchronizes execution blocks, transactions, and execution state.
- The **Consensus Client** synchronizes Beacon blocks and Beacon state and establishes a consensus view of the head and finalized checkpoints.

A node can be synchronized at one layer and still be unhealthy or behind at the other. Monitor both clients.

## Execution-layer synchronization

Execution clients support different synchronization strategies. Snapshot- or state-assisted approaches can obtain a recent state efficiently, while the client still verifies relevant chain data according to its synchronization design. A strategy name such as "snap sync" is client-specific and should not be generalized to all implementations.

Historical state retention is separate from the initial synchronization strategy. A full node may synchronize using a recent state snapshot and then prune historical state that it does not need.

## ETH and SNAP

The execution P2P network uses ETH for chain status, block data, and transaction exchange. The optional SNAP protocol is a companion used for bulk state snapshot transfer. SNAP responses must be verified against authenticated state roots; a peer is a source of data, not a trust anchor.

The SNAP specification is versioned. Its Amsterdam-specific v2 design adds BAL-based catch-up while the pivot advances and fork-aware recovery across a reorganization. Do not generalize this behavior to clients or networks that support only an earlier SNAP version.

See [Execution Network](../07-networking/execution-network.md) and [SNAP Protocol](../02-execution-layer/snap-protocol.md).

## Consensus-layer synchronization

Consensus clients download and verify Beacon Chain data and state. Some deployments use checkpoint sync to accelerate startup from a trusted recent checkpoint. This is an operational bootstrap choice and must be understood in the context of Ethereum's Proof of Stake weak-subjectivity model.

## Weak subjectivity

Proof of Stake permits long-range history concerns that differ from the assumptions of proof-of-work chain selection. A client that has been offline beyond the relevant weak-subjectivity period may need a recent trusted checkpoint to safely identify the canonical chain.

A checkpoint should come from a source and process appropriate to the security requirements of the deployment. Do not accept an arbitrary checkpoint merely because it makes synchronization faster.

## Paired-client health

Check:
- EL sync status, current execution head, and peer count;
- CL sync status, current head, finalized checkpoint, and peer count;
- Engine API connectivity and JWT authentication;
- whether the CL considers the EL payload status valid and sufficiently synchronized;
- disk capacity, database health, memory pressure, and clock synchronization.

## Common failure patterns

- **EL behind, CL healthy:** consensus messages may arrive but execution payload validation can remain pending.
- **CL behind, EL healthy:** execution data may be current while consensus head/finality is stale.
- **Engine API failure:** EL and CL cannot coordinate correctly even if each has peers.
- **Insufficient disk or I/O:** database stalls can cause both clients to fall behind.
- **Unsafe checkpoint bootstrap:** a fast sync can be operationally convenient but weakens security if the checkpoint is not trustworthy.

## Sources

- [Ethereum Nodes and Clients](https://ethereum.org/en/developers/docs/nodes-and-clients/)
- [Consensus Specifications](https://github.com/ethereum/consensus-specs)
- [Ethereum SNAP Protocol](https://github.com/ethereum/network-specs/blob/42ceb27d730e562009d3a18dd0737e334623f356/execution/snap.md)
- [Ethereum ETH Wire Protocol](https://github.com/ethereum/network-specs/blob/42ceb27d730e562009d3a18dd0737e334623f356/execution/eth.md)
- [Geth documentation](https://geth.ethereum.org/docs)
- [Lighthouse documentation](https://lighthouse-book.sigmaprime.io/)
