# Execution Snapshot Protocol (SNAP)

## Purpose and scope

The **SNAP protocol** is an optional execution-layer peer protocol for transferring authenticated snapshots of Ethereum execution state. It accelerates state acquisition for a new node. It does not replace the chain-maintenance role of the ETH protocol.

SNAP is a satellite protocol: peers use it alongside ETH. ETH supplies chain status, block progression, and the peer context needed to track a moving chain; SNAP supplies bulk state data. The receiver must still verify the downloaded data against authenticated execution commitments.

This chapter describes the protocol model and highlights the fork-specific SNAP v2 design. The upstream network specification was checked at commit [42ceb27](https://github.com/ethereum/network-specs/commit/42ceb27d730e562009d3a18dd0737e334623f356) (23 December 2026). Exact message versions and support must still be checked against the selected client release and network.

## Where SNAP fits in synchronization

A newly joining execution client needs both a trustworthy chain view and the account, storage, and code data needed to construct a usable local state database. Downloading every historical trie node through ordinary block synchronization can be expensive. SNAP allows peers to transfer ranges of account and storage data, plus contract bytecode, so the receiver can reconstruct state locally.

A peer is a data source, not an authority. Responses include Merkle proofs or other authenticated commitments. The receiver verifies those proofs against the state root committed by a block header it has independently accepted as part of its chain view.

## Relationship between ETH and SNAP

| Protocol | Main responsibility | What it does not do |
|---|---|---|
| ETH | Execution-chain status, block/transaction exchange, and chain progression | It is not a substitute for bulk state snapshot transfer |
| SNAP | Bulk account/storage/code retrieval and, in v2, fork-aware state catch-up | It does not independently maintain the canonical execution chain or propagate transactions |

The protocols are negotiated separately over the execution P2P transport. SNAP is not a new version of ETH and is not a standalone chain-synchronization protocol.

## Snapshot synchronization concepts

### Pivot block

A snapshot sync selects a recent **pivot block** and uses its state root as the initial commitment for bulk state retrieval. The pivot is an operational synchronization target, not a consensus checkpoint and not a replacement for Proof of Stake finality.

Because the chain continues advancing while data is downloaded, a client may need to move its target forward and reconcile state changes that occurred after the original pivot.

### Range retrieval

The protocol retrieves contiguous ranges ordered by hashed trie keys:
- account ranges from the world-state trie;
- storage ranges from individual accounts' storage tries;
- contract bytecode by code hash.

Responses include boundary proofs so the receiver can verify that the returned range belongs to the requested trie and has not silently skipped data. A response is not trusted merely because it came from a connected peer.

### Local reconstruction

The receiver verifies the data and reconstructs the relevant trie structures locally. The final reconstructed root must match the expected state root. A mismatch means the downloaded state is incomplete, inconsistent, incorrectly applied, or otherwise invalid; it must not be accepted as the target state.

## SNAP v1 and SNAP v2

The network specification distinguishes protocol versions. Do not assume every client or network supports the newest version.

- **SNAP v1** provides account-range, storage-range, and bytecode retrieval for snapshot synchronization.
- **SNAP v2** is specified for the Amsterdam execution fork and adds Block Access List (BAL) retrieval. It changes the catch-up model by allowing a syncing client to apply authenticated block-level state changes while the pivot advances.

The repository's protocol snapshot distinguishes Osaka Mainnet behavior from Amsterdam testnet/future-Mainnet behavior. Therefore, SNAP v2 and its BAL-dependent synchronization path must be read as fork-specific; do not project it onto a Mainnet client that has not activated the relevant execution fork.

## SNAP v2: catch-up with Block Access Lists

A moving pivot creates a consistency problem. If a client downloads different parts of state at different moments, the assembled result may combine values from more than one block state.

The v2 design addresses this by combining snapshot retrieval with the sequence of **Block Access Lists** after the pivot:
1. Select an initial pivot block and obtain its state snapshot through account, storage, and bytecode range requests.
2. Follow chain progression through the ETH protocol.
3. Retrieve BALs for blocks after the pivot, identified by block hash.
4. Verify each BAL against the block_access_list_hash committed in the corresponding execution header.
5. Apply state changes in strict block order and against the correct ancestry.
6. If the pivot moves again, continue catching up with the additional BALs.
7. Reconstruct and verify the final state root against the target header.

A BAL is not an arbitrary peer-supplied patch. Its commitment must match the block header, and application order matters. Applying a BAL from the wrong fork or out of order can produce an incorrect state.

### Reorganization across the pivot

If the canonical chain reorganizes across the current pivot, some snapshot data may describe a branch that is no longer canonical. The v2 recovery design uses block-hash-addressed BALs from both the orphaned and replacement branches to identify which state entries need to be fetched again and which changes must be applied on the new branch.

This recovery depends on peers retaining the required non-canonical BAL data. If the necessary orphaned-branch data is unavailable, the syncing client may have to discard the partial snapshot and restart from a new pivot. This is a protocol and retention constraint, not a guarantee that every client can recover from every deep reorganization.

## Security and trust model

| Risk | Why it matters | Required verification / response |
|---|---|---|
| Omitted or skipped range entries | A peer could return an incomplete state range | Verify boundary proofs and range continuity |
| Fabricated account or storage values | State could be corrupted | Verify Merkle proofs against the requested state root |
| Wrong bytecode | Contract execution would use incorrect code | Verify code hashes against account commitments |
| Wrong-fork or out-of-order BAL | State catch-up would diverge | Match BAL hash to the block header and apply in ancestry order |
| Stale or unavailable snapshot data | Sync may stall or fail | Select a supported recent pivot and handle empty/unavailable responses |
| Reorg beyond retained recovery data | Partial state may no longer be repairable | Restart from a fresh pivot when required data cannot be obtained |

A valid proof authenticates data relative to a root; it does not prove that the root itself is canonical. Canonical-chain selection and execution-header validation remain separate responsibilities.

## Operational observations

When diagnosing snapshot synchronization, distinguish:
- peer discovery and connection failures;
- failure to negotiate the required ETH or SNAP capability;
- peers that do not serve the requested state root;
- invalid range proofs or code-hash mismatches;
- pivot advancement and catch-up lag;
- missing BALs or reorganization recovery failure;
- local database, disk, memory, or I/O bottlenecks.

Do not infer that a node is fully synchronized merely because bulk state download has completed. Verify the execution client's own sync status and the paired consensus client's head, finalized checkpoint, and Engine API health.

## Related chapters

- [Execution Network](../07-networking/execution-network.md) — transport, ETH, and SNAP peer protocols.
- [Node Synchronization](../06-node-operation/node-synchronization.md) — EL/CL synchronization and weak subjectivity.
- [State and Storage](state-and-storage.md) — execution state and trie commitments.
- [Block Import and Validation](block-import.md) — execution payload and block validation.
- [Chain Reorganizations](../03-consensus-layer/chain-reorganizations.md) — canonical-head changes and reorg effects.
- [Block-Level Access Lists and Parallel Execution](block-access-lists-and-parallel-execution.md) — fork-specific BAL semantics.

## Primary sources

- [Ethereum SNAP protocol specification](https://github.com/ethereum/network-specs/blob/42ceb27d730e562009d3a18dd0737e334623f356/execution/snap.md)
- [Ethereum ETH wire protocol](https://github.com/ethereum/network-specs/blob/42ceb27d730e562009d3a18dd0737e334623f356/execution/eth.md)
- [EIP-7928 — Block-Level Access Lists](https://eips.ethereum.org/EIPS/eip-7928)
- [EIP-8189 — SNAP v2](https://eips.ethereum.org/EIPS/eip-8189)
- [Execution Specifications](https://github.com/ethereum/execution-specs)
- [Geth snap-sync documentation](https://geth.ethereum.org/docs/fundamentals/sync-modes)
