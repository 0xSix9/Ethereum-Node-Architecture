# Execution Block Import and Validation

> **Network scope:** Post-Merge Mainnet model at the repository snapshot dated 24 December 2026: Osaka execution rules with Fulu consensus rules. Payload fields and Engine API method versions are fork-dependent. See [Protocol and Fork Status](../protocol-status.md).

## Why block import needs its own model

A block received by a node is not automatically execution-valid, consensus-valid, the canonical head, or finalized. These are distinct milestones handled by different components.

Here, **import** means validating a candidate block or payload and making its data/state available to the relevant chain data structures. It does not mean that the candidate immediately becomes canonical.

| Milestone | What it establishes | Primary owner |
|---|---|---|
| Received / known | The node has the block data and some ancestry information | Networking and client storage |
| Execution-valid | The payload follows EL rules and produces the committed execution result | Execution Client |
| Consensus-valid | The signed Beacon block passes CL block and state-transition rules | Consensus Client |
| Data-available | Required blob data can be retrieved and verified | Consensus Client / PeerDAS |
| Canonical head | Fork choice currently selects this branch | Consensus Client, communicated to EL |
| Finalized | The containing checkpoint satisfies Casper FFG finality conditions | Consensus Client |

A payload may be execution-valid while its Beacon block is not consensus-valid. A valid block may remain on a non-canonical branch. Finality is a later checkpoint-level property.

## 1. Execution-layer import

The EL evaluates a candidate execution block against the state of its **own parent branch**, not simply against whichever block is currently the local head.

A simplified import pipeline is:

1. **Resolve ancestry and parent state.** Find the parent referenced by the candidate's parent hash. If the parent or required state is missing, full validation may have to wait for synchronization.
2. **Validate the header and fork-specific fields.** Check the parent relationship, block number, timestamp, gas constraints, block hash, and fields/commitments required by the active fork.
3. **Process the body.** Decode and validate transactions, execute them in committed order, and apply fork-defined system operations, withdrawals, and execution requests in their specified order.
4. **Recompute execution commitments.** Derive the state root, transactions root, receipts root, logs bloom, gas usage, and other fork-specific commitments.
5. **Compare commitments.** If derived values do not match the candidate's committed values, the payload is invalid.
6. **Make branch data available.** Valid data can be retained for a branch that is not canonical. Head selection is a separate operation.

This is a protocol-level model, not a claim that all clients share the same database writes, state caches, rollback journal, or validation schedule.

### Reference implementation

The pinned Osaka Execution Specs implementation validates the header against its parent, applies the body, derives a block diff, recomputes commitments, compares them with the header, and only then applies the changes to chain state. Its body routine processes fork-defined system operations, ordered transactions, withdrawals, and requests.

See [Osaka state transition](https://github.com/ethereum/execution-specs/blob/a7c0f8f66608c9c4d0f0a77a03abfdb3754adb58/src/ethereum/forks/osaka/fork.py#L198-L260) and [block body processing](https://github.com/ethereum/execution-specs/blob/a7c0f8f66608c9c4d0f0a77a03abfdb3754adb58/src/ethereum/forks/osaka/fork.py#L729-L870).

Execution validity alone does not establish Beacon consensus validity, blob-data availability, canonicality, or finality.

## 2. Consensus-layer block processing

The CL validates a different object: the signed Beacon block and its transition against Beacon Chain state.

In the Fulu reference flow, block handling conceptually:

1. Ignores a block already known to the fork-choice store.
2. Requires its parent block and parent post-state to be known.
3. Checks that the block is not from a future slot and is later than the finalized checkpoint boundary.
4. Checks that the candidate descends from the currently finalized checkpoint.
5. Checks required blob-data availability under Fulu PeerDAS rules. A block whose required data is unavailable may be deferred for later consideration.
6. Runs the Beacon state transition and validates the resulting state.
7. Adds the block and post-state to the fork-choice store and updates timeliness, proposer boost, and checkpoint-related information.

The Fulu state transition also checks the execution payload's relationship to the previous execution payload header, fork-defined fields such as timestamp and randomness, blob commitment limits and versioned hashes, and invokes the execution engine to verify and notify the new payload.

Primary references: [Fulu Beacon block processing](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/fulu/beacon-chain.md#block-processing) and [Fulu fork-choice block handling](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/fulu/fork-choice.md#modified-on_block).

The pseudocode is normative protocol guidance, not a promise that each client runs every internal operation synchronously or in an identical order.

## 3. Engine API: payload validation is not fork choice

In the current Mainnet payload model, when the CL processes a Beacon block containing an execution payload, it asks the EL to validate that payload using the fork-appropriate **engine_newPayloadVx** method.

### Status returned by engine_newPayload

| Status | Meaning |
|---|---|
| **VALID** | Required execution validation has succeeded. |
| **INVALID** | The payload or a relevant ancestor is invalid under execution rules. |
| **SYNCING** | Required ancestry, state, or other data is not available to complete validation yet. |
| **ACCEPTED** | Preliminary checks passed, but full validation has not completed. It is not equivalent to VALID. |

The exact response contract is method-version-specific. **latestValidHash** identifies the latest known valid block in the payload's branch; it does not establish canonicality. The Paris V1 status model additionally defines **INVALID_BLOCK_HASH** for a block-hash validation failure. Consult the response definition inherited or changed by the exact method version rather than assuming one universal enum.

See [Engine API payload validation](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/paris.md#payload-validation).

### engine_forkchoiceUpdated is a separate operation

When the CL's fork-choice view changes, it communicates the execution-chain view with **engine_forkchoiceUpdatedVx**. Its state carries:

- **headBlockHash:** execution block corresponding to the CL-selected head;
- **safeBlockHash:** a block considered safe under specified synchrony and honesty assumptions, required to be equal to or an ancestor of the head;
- **finalizedBlockHash:** execution block corresponding to the latest finalized checkpoint.

For this method, payload-status responses are restricted to **VALID**, **INVALID**, or **SYNCING**. Do not copy the broader newPayload response set onto forkchoiceUpdated.

The CL must preserve the order of corresponding fork-choice updates, and the EL must process received forkchoiceUpdated calls in receive order. The Engine API defines **-38006 (Too deep reorg)** when the requested reorganization exceeds a client-specific depth limit. That limit is an implementation constraint, not a universal protocol limit.

References: [ForkchoiceStateV1 and Engine API routines](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/paris.md) and [Engine API message ordering](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/common.md#message-ordering).

## 4. Five independent questions

| Question | What answers it? | What it does not answer |
|---|---|---|
| Is the execution payload valid? | EL execution validation | Beacon consensus, availability, canonicality, finality |
| Is the Beacon block valid? | CL block/state-transition validation, including the execution-engine result | Whether it is the selected head |
| Is blob data available? | PeerDAS availability checks and retrieval rules | EVM execution success or finality |
| Is it canonical now? | CL fork choice, relayed to EL | Whether it will remain canonical |
| Is it finalized? | Casper FFG checkpoint finality | Whether every RPC provider is independently trustworthy |

## 5. Failure interpretation

| Observation | Likely interpretation | Investigate |
|---|---|---|
| EL reports **INVALID** | Payload or ancestor failed execution validation | Parent payload, fork fields, transaction validity, commitments, client divergence |
| EL reports **SYNCING** | EL cannot yet complete validation | Missing parent/state, sync progress, peer data, database health |
| EL reports **ACCEPTED** | Full validation has not completed | Whether it is a side branch and whether validation later completes |
| CL does not consider a block | It may have failed consensus, ancestry, availability, or execution checks | Beacon block, finalized ancestry, PeerDAS, Engine API result |
| EL and CL appear to have different heads | Updates or validation may be delayed/failing | Engine API connectivity, ordered FCU processing, payload status, sync state |

Do not diagnose a fork-choice problem from one RPC field. Inspect both clients' logs/status and record the exact block hashes.

## Continue

- [Execution State Transition](state-transition.md)
- [Chain Reorganizations](../03-consensus-layer/chain-reorganizations.md)
- [Engine API](../05-client-communication/engine-api.md)
- [Engine API Workflows](../05-client-communication/engine-api-workflows.md)
- [Block Import and Reorganization Diagram](../diagrams/block-import-and-reorganization.md)

## Primary specifications

- [Execution Specs — Osaka fork implementation](https://github.com/ethereum/execution-specs/tree/a7c0f8f66608c9c4d0f0a77a03abfdb3754adb58/src/ethereum/forks/osaka)
- [Consensus Specs — Fulu Beacon Chain](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/fulu/beacon-chain.md)
- [Consensus Specs — Fulu Fork Choice](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/fulu/fork-choice.md)
- [Execution APIs — Engine API](https://github.com/ethereum/execution-apis/tree/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine)
