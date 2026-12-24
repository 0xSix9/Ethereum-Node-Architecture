# Execution State Transition

## Purpose and scope

The execution state transition defines how Ethereum derives the next execution state from a parent state and a block under the rules of the active fork. It connects transaction validity, EVM execution, fee settlement, receipts, block-level processing, and the execution commitments carried by the block header or execution payload.

This chapter distinguishes three questions that are often confused:

1. Is a transaction valid for inclusion in a block?
2. Does the transaction's EVM execution succeed or fail?
3. Is the block containing the transaction accepted by consensus and later finalized?

These questions are answered by different rules and components.

**Learning objectives**

After this chapter, you should be able to:

- describe the state transition function and its inputs/outputs;
- distinguish transaction validity from runtime execution success;
- explain the transaction-level stages surrounding EVM execution;
- explain how ordered transactions produce a block post-state;
- distinguish stateRoot, transactionsRoot, and receiptsRoot;
- explain why a reverted transaction can still consume fees and change the sender's nonce;
- distinguish execution validity from consensus canonicality and finality;
- explain why fork-specific block structures, including BALs, must not be projected onto older forks.

**Prerequisites:** [EVM Overview](evm-overview.md), [Execution State and Storage](state-and-storage.md), transaction fields, gas, and the [Transaction Lifecycle](transaction-lifecycle.md).

## 1. The state transition function

Ethereum execution can be modeled as a deterministic state transition:

~~~text
F_fork(parent_state, block, chain_context)
    -> post_state, receipts, execution_commitments
~~~

This is a conceptual model, not a literal JSON-RPC method or a universal client function name.

The result depends on:

- the parent execution state;
- the ordered transactions in the block;
- block context, such as timestamp, fee recipient, base fee, randomness, and other fork-defined values;
- chain context and any recent block data needed by execution rules;
- the fork rules active for that block;
- fork-defined block-level operations in addition to ordinary user transactions.

For the same valid inputs and fork rules, conforming execution clients must derive the same protocol-visible result. They can use different databases, caches, state trackers, parallelization strategies, or code paths internally, but the resulting commitments must agree.

## 2. Transaction validity is not EVM success

Before a transaction can be executed as part of a valid block, it must satisfy the transaction-validity and block-inclusion rules for the active fork.

Those checks include, as applicable:

- transaction type and encoding are supported at the block's fork;
- signature and sender recovery are valid;
- chain ID and replay-protection rules are satisfied;
- nonce is valid for the sender's current state;
- intrinsic gas and transaction gas limits satisfy the rules;
- fee fields and base-fee constraints are valid;
- the sender can cover the value and required up-front costs;
- transaction-specific fields, such as access lists, authorization data, or blob-related fields, are valid where applicable.

The exact checks vary by transaction type and fork.

A distinction is essential:

- A transaction that fails a validity or inclusion rule makes the containing block invalid. It is not a normal included transaction with a failed receipt.
- A valid transaction whose top-level EVM execution later reverts can still be included in a valid block. It receives a failure status in its receipt, and transaction-level accounting still applies.

Local txpool admission is a separate concern. A node can reject a transaction under its local pool policy even though the transaction could be valid under consensus rules. Conversely, txpool acceptance is not proof that a future block containing the transaction will be valid.

See [Transaction Pool](txpool.md) and [Transaction Lifecycle](transaction-lifecycle.md).

## 3. Transaction-level processing

A transaction is not just an EVM call. The surrounding execution rules validate and account for the transaction before and after the EVM frame runs.

A simplified transaction lifecycle is:

1. **Decode and validate the transaction.** Recover the sender and check signature, type, nonce, fee, gas, and fork-specific inclusion constraints.
2. **Prepare transaction state and context.** Construct the execution environment from the transaction and block context. Apply the transaction-level effects required by the active fork, including nonce and fee handling.
3. **Run the top-level EVM operation.** Execute a message call or contract creation with the applicable gas budget and state context.
4. **Resolve the EVM outcome.** Commit successful frame effects into the transaction's working state, or roll back the state changes belonging to reverted/failed execution scopes.
5. **Settle resources and fees.** Account for consumed gas, unused gas, applicable refunds, fee recipient payment, burned fees, and any fork-specific resource accounting.
6. **Create the receipt.** Record the transaction outcome, cumulative gas accounting, logs, and derived receipt fields.
7. **Merge the transaction's surviving changes into block processing.** The next transaction executes against the state resulting from the prior transactions in the same block.

This is an educational sequence. Exact validation order, resource accounting, and fork-specific operations must be read from the relevant fork specification.

### Why a reverted transaction still has effects

Suppose a valid transaction calls a contract. The contract writes to storage and then executes REVERT.

The EVM changes made inside the reverted scope are rolled back. Logs emitted in that reverted scope are discarded. However, the transaction was already validly included and its transaction-level effects are not erased as if the transaction had never existed. In particular, the sender's nonce and fee settlement still follow the transaction rules.

This is why a failed transaction receipt does not mean that every aspect of the transaction had no effect.

Under EIP-658, the receipt status is 1 for success and 0 for failure. Do not interpret status 0 as "the transaction was invalid for inclusion." It reports failure of the transaction's top-level execution outcome.

See [EIP-140 — REVERT](https://eips.ethereum.org/EIPS/eip-140) and [EIP-658 — Receipt Status](https://eips.ethereum.org/EIPS/eip-658).

## 4. Block-level processing

A block transition processes more than a list of EVM calls. Depending on the active fork, it can include block-level validation and protocol operations before or after ordinary transactions.

A simplified model is:

~~~mermaid
flowchart TD
  PARENT["Parent execution state"] --> CONTEXT["Build fork-specific block context"]
  BLOCK["Candidate execution payload"] --> HEADER["Validate header and block context"]
  CONTEXT --> HEADER
  HEADER --> PRE["Fork-defined pre-transaction operations"]
  PRE --> LOOP["Process transactions in their committed order"]
  LOOP --> VALID["Check transaction validity"]
  VALID -->|Invalid for inclusion| REJECT["Reject the block"]
  VALID -->|Valid| TX["Apply transaction-level effects and execute EVM"]
  TX --> OUTCOME["Settle resources and create receipt"]
  OUTCOME --> MERGE["Merge surviving transaction changes into block working state"]
  MERGE --> NEXT{"More transactions?"}
  NEXT -->|Yes: use updated working state| LOOP
  NEXT -->|No| POST["Fork-defined post-transaction operations"]
  POST --> ROOTS["Compute state, transaction, receipt and other commitments"]
  ROOTS --> MATCH{"Match block commitments and validity rules?"}
  MATCH -->|No| REJECT
  MATCH -->|Yes| ACCEPT["Return valid execution result"]
~~~

The diagram is deliberately simplified. The actual pre-transaction and post-transaction operations, block fields, and validation sequence depend on the active fork. For example, withdrawals, system operations, requests, blob-related fields, or additional commitment structures may be introduced or changed by upgrades.

## 5. Transaction order is part of the input

Transactions in a block execute in their committed order. Each transaction sees the state produced by earlier transactions in that block.

For example, if transaction A changes a contract storage slot and transaction B reads that slot later in the same block, B executes against the state after A, assuming A's change survived its execution and the relevant state transition rules.

This is why transaction ordering can affect application behavior and why the state transition must use the exact ordered transaction list. The EVM result for a fixed transaction and fixed context is deterministic; the set and order of transactions selected by a proposer or builder are separate inputs.

## 6. State changes, rollback, and commit boundaries

It is useful to think about state changes at three nested levels.

| Boundary | What can be rolled back? | What survives? |
|---|---|---|
| EVM call frame | State changes and logs made in the reverted frame and its reverted subcalls | State changes from successful scopes that remain part of the parent execution |
| Transaction | Top-level EVM execution changes are rolled back when the transaction's top-level execution fails | Valid transaction-level effects and fee/nonce settlement required by the fork rules |
| Block | A block whose execution or commitments fail is rejected; its computed changes are not adopted as a valid post-state | The parent state remains the base for a different valid block |

This is a conceptual rollback model. A client's implementation may use snapshots, journals, copy-on-write data structures, state diffs, or another mechanism.

A useful implementation-oriented reference is the [Execution Specifications state tracker](https://github.com/ethereum/execution-specs/blob/a7c0f8f66608c9c4d0f0a77a03abfdb3754adb58/src/ethereum/forks/amsterdam/state_tracker.py). It illustrates one fork-specific formal model; it does not require every client to use the same internal data structure.

## 7. Receipts and execution commitments

After processing a transaction, execution derives a receipt. The receipt includes the execution status, cumulative gas accounting, logs, and related fields as defined by the active transaction/receipt format.

At block level, the execution client computes commitments that include:

| Commitment | What it commits to |
|---|---|
| stateRoot | Post-block execution world state |
| transactionsRoot | Ordered transaction list |
| receiptsRoot | Ordered receipts |
| logsBloom | Bloom filter derived from the block's logs |

Other fields and commitments may be present depending on the fork, including blob-related accounting, withdrawals, requests, and later additions.

A root is a cryptographic commitment, not a database snapshot. The stateRoot does not describe how the client stores its database files. It commits to the logical post-state according to the protocol's state encoding.

## 8. Gas and fee settlement are not the same as EVM execution

The EVM meters execution using gas. Transaction and block processing apply the fee rules around that execution.

Under EIP-1559-style fee mechanics:

- the base fee is burned;
- the priority fee is credited to the block's fee recipient;
- the sender's effective payment is constrained by the transaction fee fields and the block base fee;
- unused gas and applicable refunds are settled according to the active rules.

Blob transactions introduced a separate blob-gas accounting mechanism under EIP-4844. Blob gas is not ordinary EVM execution gas and should not be merged into one undifferentiated quantity.

Later forks may alter the accounting model. In particular, the Amsterdam testnet specification includes separate state-creation and state-access pricing changes. Do not apply EIP-8037 / EIP-8038 rules or testnet gas figures to pre-Amsterdam Mainnet blocks. See [Protocol and Fork Status](../protocol-status.md).

## 9. Block-Level Access Lists and execution strategy

The Amsterdam execution specification introduces a protocol-defined Block-Level Access List (BAL). It records block-level account and storage access information and related post-transaction values, enabling clients to identify dependencies and parallelize safe work.

A BAL does not change the block's committed transaction order or permit a client to expose a state that differs from the fork's deterministic transition. Parallel execution is an implementation strategy constrained by the BAL and all other observable dependencies.

At the 24 December 2026 snapshot, this is Glamsterdam testnet / future-Mainnet behavior, not the active Mainnet payload format.

See [Block-Level Access Lists and Parallel Execution](block-access-lists-and-parallel-execution.md) and [the BAL diagram](../diagrams/block-access-lists-and-parallel-execution.md).

## 10. Worked scenario: a contract writes and then reverts

Consider a contract whose top-level function performs these operations:

1. reads or writes a persistent storage slot;
2. emits a log;
3. executes REVERT.

Assume the transaction itself passes all inclusion-validity checks.

The result is:

- the contract's state changes made in the reverted execution scope are rolled back;
- logs from that reverted scope are not included in the transaction receipt;
- the transaction is still included in the block;
- the receipt reports status 0;
- transaction-level nonce and fee accounting still apply;
- the block's stateRoot reflects the state after all surviving transaction and block-level effects, not the temporary reverted write.

This is a hypothetical execution trace, not a claim about a particular on-chain transaction.

## 11. Execution validity is not consensus finality

The Execution Layer determines whether the execution payload is valid relative to its parent execution state and the active execution rules.

The Consensus Layer determines how the Beacon block containing that payload fits into consensus processing, fork choice, and checkpoint finality.

Do not collapse these concepts:

- **Execution-valid:** the execution payload produces the required execution result and commitments.
- **Consensus-valid:** the Beacon block satisfies the applicable consensus rules.
- **Canonical head:** the block is on the branch currently selected by fork choice.
- **Finalized:** the relevant consensus checkpoint has met the protocol's finality conditions.

A valid execution payload is not, by itself, evidence that its containing Beacon block is canonical or finalized. A reorganization is a consensus fork-choice change; it is not the same thing as an EVM transaction reverting.

See [Fork Choice and Gasper](../03-consensus-layer/fork-choice.md), [Finality](../03-consensus-layer/finality.md), and [Engine API Workflows](../05-client-communication/engine-api-workflows.md).

## 12. Security and developer implications

### Smart Contract Developer

- A successful JSON-RPC submission is not a guarantee of execution success.
- A transaction can be included with receipt status 0.
- A transaction can be included and later become non-canonical during a reorganization.
- Storage changes are ordered and state-dependent; earlier transactions in a block can affect later ones.
- A contract should not treat a recent inclusion as equivalent to finality.

### Smart Contract Security Researcher

- Distinguish invalid transaction rejection from valid-transaction runtime failure.
- Inspect the rollback boundary: frame, transaction, or rejected block.
- Verify that clients derive the same state root and receipt commitments for the same valid inputs.
- Investigate fork-specific changes to gas/resource accounting and account semantics.
- Treat transaction order and block context as inputs to the execution result, not as properties chosen by the EVM itself.
- When reviewing parallel execution, verify that the access/dependency model preserves all sequentially observable behavior.

## Summary

The state transition derives an execution block's post-state and commitments from its parent state, ordered transactions, block context, and fork rules. Transaction validity determines whether a transaction can be included; EVM success determines the top-level execution outcome. A reverted execution can still leave transaction-level nonce and fee effects. Fork-specific additions such as BALs can change how clients compute the same deterministic result, but they do not change the need to validate the correct fork rules.

## Check your understanding

1. Why does a transaction with an invalid signature invalidate a block, while a valid transaction that executes REVERT can still appear in a block?
2. Which state changes are rolled back by REVERT, and which transaction-level effects remain?
3. Why must transactions be executed in their committed block order?
4. What does receiptsRoot prove that stateRoot does not?
5. Why is a valid execution payload not sufficient to prove finality?
6. Why does a BAL not allow a client to reorder transactions arbitrarily?

## Primary sources

- [Ethereum Execution Specifications](https://github.com/ethereum/execution-specs)
- [Execution Specifications — Amsterdam block processing, pinned snapshot](https://github.com/ethereum/execution-specs/blob/a7c0f8f66608c9c4d0f0a77a03abfdb3754adb58/src/ethereum/forks/amsterdam/fork.py)
- [Execution Specifications — Transaction state tracking, pinned snapshot](https://github.com/ethereum/execution-specs/blob/a7c0f8f66608c9c4d0f0a77a03abfdb3754adb58/src/ethereum/forks/amsterdam/state_tracker.py)
- [Execution Specifications — EVM interpreter, pinned snapshot](https://github.com/ethereum/execution-specs/blob/a7c0f8f66608c9c4d0f0a77a03abfdb3754adb58/src/ethereum/forks/amsterdam/vm/interpreter.py)
- [EIP-140 — REVERT](https://eips.ethereum.org/EIPS/eip-140)
- [EIP-658 — Receipt Status](https://eips.ethereum.org/EIPS/eip-658)
- [EIP-1559 — Fee Market](https://eips.ethereum.org/EIPS/eip-1559)
- [EIP-4844 — Blob Gas](https://eips.ethereum.org/EIPS/eip-4844)
- [EIP-7928 — Block-Level Access Lists](https://eips.ethereum.org/EIPS/eip-7928)
- [EIP-8037 — State Creation Gas Cost Increase](https://eips.ethereum.org/EIPS/eip-8037)
- [EIP-8038 — State-Access Gas Cost Update](https://eips.ethereum.org/EIPS/eip-8038)
- [Execution APIs](https://github.com/ethereum/execution-apis)

**Versioning note:** the pinned Amsterdam Execution Specifications snapshot illustrates a fork-specific formal model. Pre-/post-transaction steps, gas accounting, BAL fields, and validation details must be checked against the active fork and execution-payload version for the chain being studied.
