# Block-Level Access Lists and Parallel Execution

## Purpose and fork scope

Block-Level Access Lists (BALs) describe the accounts and storage locations touched during execution of a block and commit to the relevant access information and post-transaction values. They are designed to make more of execution work parallelizable, including state reads, transaction validation, and state-root computation.

**Fork scope:** EIP-7928 is part of the Amsterdam Execution Layer work in Glamsterdam. At the 24 December 2026 research snapshot, Glamsterdam is live on Sepolia and Hoodi but not Mainnet. This chapter describes the testnet / future-fork design; it is not a statement about current Mainnet block formats. See [Protocol and Fork Status](../protocol-status.md).

**Prerequisites:** [EVM Overview](evm-overview.md), [State and Storage](state-and-storage.md), [State Transition](state-transition.md), transaction ordering, and the difference between EIP-2930 transaction access lists and block-level commitments.

## 1. Why block-level access information matters

An execution client processes a block's transactions in a deterministic order. Later transactions may read values written by earlier transactions. This creates dependencies that can prevent naive parallel execution.

However, many transactions touch independent accounts or storage slots. If a client can determine which state locations a transaction reads or writes, it can schedule independent work concurrently while preserving the protocol-defined result.

A transaction access list such as EIP-2930 is supplied by the transaction sender and affects access/gas semantics. It is not a complete, protocol-enforced record of every state location actually touched by the entire block.

EIP-7928 introduces an enforced block-level access list that records actual block execution accesses and post-state values. It provides a protocol-visible structure that clients can use to identify dependencies and optimize data access and validation.

## 2. What a BAL represents

Conceptually, a block access list records:
- accounts accessed while processing the block;
- storage locations accessed for those accounts;
- access information in the order and structure defined by the fork specification;
- post-transaction values needed by the specified state-update and commitment rules.

The exact encoding, ordering, inclusion rules, and validation are normative details of EIP-7928 and the Amsterdam execution specification. Do not construct a BAL from this summary or assume a client-specific internal access journal is byte-for-byte equivalent to the protocol encoding.

A BAL is not a replacement for the execution payload's transactions, receipts, or state root. It is an additional block-level data structure with its own validity and commitment requirements.

## 3. From ordered transactions to dependency-aware work

A conceptual model:

1. A block contains an ordered transaction list.
2. Execution semantics define the exact state changes and observable results for that order.
3. The execution process records the accounts and storage locations touched and the required post-transaction data.
4. The BAL is validated against the fork-specific rules and block execution.
5. A client can use the declared dependency information to parallelize safe work, including state reads and parts of transaction execution / state-root computation.
6. The client must still derive the same protocol-visible result as sequential execution in the block's committed order.

A BAL does not mean that every transaction is independent. Transactions may access the same account or storage slot, may depend on earlier transaction results, or may interact through other stateful execution effects. The scheduler must respect these dependencies.

## 4. Parallel execution does not change EVM determinism

The protocol-visible result remains deterministic. Parallelism is an implementation strategy constrained by the fork's access information and dependency rules.

For example:
- Transaction A reads storage slot X.
- Transaction B writes storage slot Y.
- If the protocol-defined accesses establish that these operations are independent, a client may perform safe work concurrently.
- If transaction C reads a value written by A, C must observe the value that the ordered state transition requires.

A client cannot reorder transactions in the block or expose an outcome that differs from the specified sequential semantics merely because it has a parallel execution engine.

This is the core distinction: **parallelize the work, not the consensus meaning of transaction order.**

## 5. BAL versus other access and state structures

| Structure | Scope | Main purpose |
|---|---|---|
| EIP-2930 access list | One transaction | Sender-provided address / storage-key access hints with gas consequences |
| Runtime access tracking | Client-internal execution | Records the state accesses observed by one implementation |
| Block-Level Access List | Entire block, fork-defined format | Protocol-enforced record of block accesses and post-transaction state data |
| State root | Post-block world state | Cryptographic commitment to final execution state |
| Receipts root | Ordered receipts | Cryptographic commitment to transaction execution receipts |

Do not use "access list" without identifying which scope and format you mean.

## 6. Relationship to state transition and payload validation

The BAL is part of the fork-specific execution payload / block processing rules. The execution client must validate the relevant encoding and semantics and compute the block commitments required by the active fork.

A block whose BAL is malformed or inconsistent with the execution rules is not made valid by having a correct transaction list or a plausible state root. The execution client must apply the fork-specific validation requirements.

The Amsterdam Engine API payload structure adds the relevant block access list data to the execution payload version used by that fork. See the [Amsterdam Engine API specification](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/amsterdam.md).

## 7. Relationship to state pricing

Glamsterdam also includes changes intended to price state growth and state access more accurately. These changes are related to the cost of maintaining and accessing state, but they are not the same mechanism as the BAL.

- [EIP-8037](https://eips.ethereum.org/EIPS/eip-8037) specifies state-creation gas cost changes.
- [EIP-8038](https://eips.ethereum.org/EIPS/eip-8038) updates state-access gas costs.
- [EIP-7928](https://eips.ethereum.org/EIPS/eip-7928) specifies block-level access information.

Treat each EIP as a separate rule set, and use the active fork specification for exact gas accounting. Do not copy proposed or testnet gas figures into Mainnet assumptions.

## 8. Security and implementation review

### Incorrect access recording

If a client computes or validates access information incorrectly, it may derive inconsistent dependencies or reject valid blocks. Review both the protocol validation path and the client's internal access-journal implementation.

### Dependency and ordering mistakes

A parallel scheduler must preserve all observable dependencies. A missed write-after-read, read-after-write, or write-after-write dependency can produce a divergent state result.

### Malformed or oversized data

BAL data is consensus-critical block input under the fork. Clients must validate encoding, bounds, and semantic constraints without allowing malformed data to create unbounded CPU or memory consumption.

### Cross-client compatibility

Independent clients must agree on BAL validity and resulting commitments. Test vectors and differential testing are especially important because clients may use different data structures and parallel execution engines internally.

### Version confusion

Do not interpret an Amsterdam BAL field in a pre-Amsterdam Mainnet payload. Fork-specific fields, method versions, and validation requirements must be selected from the block timestamp / chain configuration and paired client capabilities.

## 9. What to inspect in a real client

For a pinned Amsterdam-capable execution client:
1. Locate block access-list encoding and decoding.
2. Trace how account and storage accesses are recorded.
3. Find how the client derives and validates post-transaction values.
4. Inspect the dependency analysis and parallel scheduler.
5. Identify the sequential fallback or ordering guarantees.
6. Trace BAL validation from payload import to block commitment checks.
7. Compare behavior with the EIP and Amsterdam execution specification.

Record the client release or commit. Do not project an implementation's internal access-list representation onto the protocol.

## Summary

A Block-Level Access List is an enforced, fork-specific record of state locations accessed during block execution and related post-transaction values. It can expose dependencies that let clients parallelize safe work, while preserving the exact transaction order and deterministic execution result. BALs, transaction access lists, runtime access journals, and state roots are different structures.

## Check your understanding

1. Why is an EIP-2930 transaction access list not a substitute for a block-level access list?
2. How can a client parallelize reads without changing the specified transaction order?
3. What dependency prevents a later transaction from reading a value before the earlier write it depends on?
4. Why must BAL validation be fork-aware?
5. How do BALs differ from stateRoot and receiptsRoot?

## Primary sources

- [EIP-7928 — Block-Level Access Lists](https://eips.ethereum.org/EIPS/eip-7928)
- [Amsterdam Execution API specification, pinned commit](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/amsterdam.md)
- [EIP-8037 — State Creation Gas Cost Increase](https://eips.ethereum.org/EIPS/eip-8037)
- [EIP-8038 — State-Access Gas Cost Update](https://eips.ethereum.org/EIPS/eip-8038)
- [Glamsterdam roadmap and status](https://ethereum.org/roadmap/glamsterdam/)
- [Glamsterdam Hoodi reschedule — Ethereum Foundation](https://blog.ethereum.org/2026/12/01/glamsterdam-hoodi-reschedule)
