# Chain Reorganizations in Ethereum

> **Scope:** Ordinary post-Merge Mainnet head changes in the repository snapshot dated 24 December 2026. Gloas/ePBS is a testnet/future-fork model in this snapshot and must not be projected onto current Mainnet. See [Protocol and Fork Status](../protocol-status.md).

## 1. What a reorganization changes

A **chain reorganization (reorg)** occurs when the chain selected as canonical changes from one branch to another after the node has already observed a different head.

~~~text
                 A1 ── A2   (previous head)
                /
Common ancestor
                \
                 B1 ── B2   (new head)
~~~

If fork choice selects B2 instead of A2, B1 → B2 becomes canonical after the common ancestor. A1 and A2 become non-canonical. They are not necessarily invalid: both branches may contain valid blocks, while only one branch is currently selected.

A reorg is not the same as an EVM transaction reverting, an invalid block being rejected, a node syncing missing history, or a checkpoint becoming finalized.

## 2. Why the head can change

Ethereum does not select the head by choosing the branch with the largest block number. The Consensus Layer runs fork choice using validator messages, the justified checkpoint, timing rules, and proposer boost.

A head can change when competing blocks are observed in different network locations and later information changes the fork-choice result, when new attestations change branch weights, or when timing-related rules affect the preferred head. If an execution payload is found invalid, its branch becomes ineligible; that is an execution-validity failure, not simply a competition between two valid branches.

### Fulu proposer reorganization is constrained

The Fulu fork-choice specification includes a proposer-head reorg rule. Its conditions include a late head, competitive FFG information, acceptable finalization progress, an on-time proposer, a single-slot reorg, a sufficiently weak head, and a sufficiently strong parent. It also specifies a proposer-equivocation case.

This is not an unrestricted longest-chain rule. See [Fulu get_proposer_head](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/fulu/fork-choice.md#modified-get_proposer_head).

## 3. How the CL and EL coordinate a head change

The CL owns Beacon Chain fork choice. The EL validates execution payloads and maintains the execution-chain view corresponding to the CL-selected head.

A simplified sequence is:

1. The CL processes a Beacon block and/or validator messages and updates its fork-choice store.
2. The CL recomputes the selected Beacon head and its corresponding execution payload hash.
3. The CL sends **engine_forkchoiceUpdatedVx** with the new execution **headBlockHash**, **safeBlockHash**, and **finalizedBlockHash**.
4. The EL checks that the requested fork-choice state is consistent with known valid payloads and safe/finalized ancestry constraints.
5. If valid and within the client's supported reorg depth, the EL updates its canonical execution-chain view to follow the requested head.

The Engine API requires ordered fork-choice updates and defines **-38006 (Too deep reorg)** when a requested reorg exceeds a client-specific limit. This does not let the EL choose a Beacon head independently.

### What happens to execution state?

Conceptually, the EL changes the canonical state from the old branch to the new branch at their common ancestor. The state associated with the new head becomes the canonical execution state used by normal canonical queries.

The internal method is client-specific. Clients may use state snapshots, journals, cached states, reverse diffs, or re-execution. Do not assume every client deletes old state and replays every transaction from genesis. Non-canonical block data may be retained for a time to support reorg handling and block-hash queries.

See [Engine API fork-choice routines](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/paris.md#engine_forkchoiceupdatedv1) and [message ordering](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/common.md#message-ordering).

## 4. Transactions, receipts, state, and logs after a reorg

A transaction included in a block that becomes non-canonical loses that particular canonical inclusion. The EVM did not independently undo it; the node changed which branch's post-state is canonical.

After a reorg:
- The transaction may be included again on the new canonical branch.
- It may return to a local txpool if still valid and accepted by that client's pool policy.
- It may be replaced, dropped, or remain absent. Txpool recovery is not a global consensus guarantee.
- A receipt previously observed may no longer describe a canonical inclusion. Applications must not treat a recent receipt as irreversible before their confirmation policy is met.
- Contract state queried at the canonical head can change because the selected branch changed.
- Logs from the old branch must be treated as removed by clients implementing the Execution API subscription behavior.

The **eth_subscribe** specification says logs removed because of a chain reorg are delivered with **removed: true**. Logs from the new branch may then be emitted. The same transaction's logs can therefore be observed more than once across a reorg.

See [Execution API log subscriptions](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/eth/subscribe.yaml).

## 5. Canonical, safe, and finalized are different

| Term | Meaning | Application interpretation |
|---|---|---|
| **Canonical head / latest** | The head selected by the node's current fork-choice view | Current view; can still change |
| **Safe** | A block considered safe under specified synchrony and honesty assumptions | Stronger than a recent head, but not the same as finalized |
| **Finalized** | A block covered by a finalized consensus checkpoint | Strongest normal protocol confirmation level |

The Engine API fork-choice state contains separate head, safe, and finalized execution block hashes. The specification requires the safe block to be equal to or an ancestor of the head. Do not collapse these fields into one generic "confirmed" state.

- **Safe** is not a synonym for **finalized**.
- Finality is not a guarantee against every imaginable consensus safety failure.
- Conflicting finalized checkpoints would represent a severe consensus safety failure, not an ordinary short head reorg.

See [ForkchoiceStateV1](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/paris.md#forkchoicestatev1) and [Finality](finality.md).

## 6. Design guidance for dApps, indexers, and infrastructure

Applications deriving durable data from blocks must be reorg-aware. A robust indexer should:

1. **Store branch identity:** block hash, parent hash, block number, transaction hash, and log index. A block number alone does not identify a unique block across competing branches.
2. **Check continuity:** compare each new head's parent hash with the previously observed head. A mismatch requires finding the common ancestor and reconciling the changed range.
3. **Make derived state reversible:** use undo records, branch-aware records, or deterministic replay from a checkpoint. Avoid irreversible database mutations based on unfinalized logs.
4. **Handle removed/repeated logs:** process **removed: true**, de-duplicate using branch-specific identity, and allow the same transaction to appear again in another canonical block.
5. **Choose a confirmation policy:** use the latest head for low-latency provisional UX; use safe/finalized status when application risk requires stronger confirmation. Never label an inclusion finalized merely because a receipt exists.

This matters for off-chain services reacting to deposits, withdrawals, liquidations, governance events, bridge messages, or other data derived from recent blocks. Contract execution results and an application's belief about canonical history are different layers.

## 7. Debugging checklist

When a receipt, balance, or log appears to disappear:
- Record the old block hash and parent hash.
- Query the current head and compare its ancestry with the old block.
- Find the common ancestor and identify the replacement branch.
- Check the EL payload status and CL head/finality view.
- Re-query receipts and logs against the new canonical branch.
- Check whether the transaction returned to a local txpool or was included elsewhere.
- Verify that the application did not treat an unfinalized event as irreversible.

## Continue

- [Execution Block Import and Validation](../02-execution-layer/block-import.md)
- [Fork Choice and Gasper](fork-choice.md)
- [Finality](finality.md)
- [Engine API Workflows](../05-client-communication/engine-api-workflows.md)
- [Block Import and Reorganization Diagram](../diagrams/block-import-and-reorganization.md)

## Primary specifications

- [Consensus Specs — shared fork-choice logic](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/phase0/fork-choice.md)
- [Consensus Specs — Fulu fork-choice changes](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/fulu/fork-choice.md)
- [Execution APIs — Engine API common definitions](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/common.md)
- [Execution APIs — Engine API fork-choice update](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/paris.md#engine_forkchoiceupdatedv1)
- [Execution APIs — log subscription behavior](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/eth/subscribe.yaml)
