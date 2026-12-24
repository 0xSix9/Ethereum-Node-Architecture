# Ethereum Virtual Machine (EVM) Overview

## Purpose

The Ethereum Virtual Machine is the deterministic execution environment for EVM code. Execution clients implement the transition rules that determine how a transaction changes Ethereum's execution state.

**Prerequisites:** binary data, accounts, transactions, and gas.

## Execution model

The EVM is a stack-based virtual machine. During message-call or contract-creation execution, an execution frame operates with resources such as:

- **Stack:** a word-oriented operand stack used by opcodes.
- **Memory:** temporary, byte-addressed memory expanded during execution and discarded after the frame completes.
- **Storage:** persistent key-value state associated with an account. Writes affect the transaction's state transition if execution commits.
- **Calldata:** input bytes supplied to a call; read-only from the executing frame's perspective.
- **Code:** bytecode executed by the EVM, typically stored and identified by code hash.

The EVM also exposes environmental values and execution context, including the caller, call value, block context, and transaction context. The exact available fields and opcodes are fork-dependent.

## Opcodes and control flow

Opcodes define operations such as arithmetic, comparisons, stack manipulation, memory access, storage access, hashing, logs, calls, contract creation, and control flow. The EVM does not execute a high-level Solidity function directly; compilers translate source code into bytecode, and the EVM executes that bytecode.

The Yellow Paper and execution specifications define opcode behavior, gas costs, exceptional halting, and state effects. Client implementations must agree on externally observable execution results.

## Gas metering

Gas bounds computation and resource consumption. Opcodes and certain state operations have gas costs. A transaction supplies a gas limit and fee parameters; execution cannot consume more gas than the transaction permits.

Under EIP-1559-style fee mechanics, the effective gas price is composed from the block base fee and the transaction's allowed priority fee, subject to the transaction's fee cap. The base fee is burned, while the priority fee is paid to the block's fee recipient. Exact fee rules depend on transaction type and active fork.

Gas is not simply a measure of elapsed CPU time. It is a protocol-defined accounting mechanism intended to meter computational and state resources.

## Calls, creation, and reverts

A call creates a new execution frame. A contract may call another contract, delegate execution, or create a contract. If a frame reverts, its state changes are rolled back to the frame's entry point, while gas already consumed is not refunded as though the computation had never happened. The caller can inspect return data or failure status and decide how to proceed.

A transaction can be included and have a successful receipt status of zero (reverted/failed) while still changing nonce and fee-related state at the transaction level.

## Precompiles

Precompiles are special protocol-defined addresses that expose cryptographic or other operations with specified semantics and gas schedules. They are not ordinary user-deployed bytecode contracts, even though they are invoked through EVM call mechanisms.

The set of precompiles and their costs can change with network upgrades.

## Execution result

At block level, transactions are processed in order. The execution client derives receipts and cumulative gas usage and computes commitments such as the resulting state root and receipts root. These values are checked against the execution payload's committed fields.

## What to study next

- [State and Storage](state-and-storage.md): account state, storage tries, and proofs.
- [State Transition](state-transition.md): transaction-level and block-level state changes.
- [Transaction Lifecycle](transaction-lifecycle.md): how signed transactions reach block execution.

## Primary sources

- [Ethereum Execution Specifications](https://github.com/ethereum/execution-specs)
- [Ethereum Yellow Paper](https://ethereum.github.io/yellowpaper/paper.pdf)
- [Ethereum EVM Documentation](https://ethereum.org/en/developers/docs/evm/)
