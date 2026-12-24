# Ethereum Virtual Machine (EVM)

## Purpose and scope

The Ethereum Virtual Machine (EVM) is the deterministic execution environment for Ethereum execution-layer code. It defines how bytecode instructions consume resources, read inputs, call other accounts, and produce state changes or execution results.

The EVM is not the entire Execution Layer. It does not manage peer discovery, transaction gossip, the local transaction pool, consensus fork choice, or checkpoint finality. The Execution Client supplies the EVM with a transaction, the relevant pre-state, and a fork-specific block context. It then uses the EVM result as part of the transaction and block state transition.

This chapter builds the mental model needed to understand bytecode execution, storage behavior, gas consumption, nested calls, and execution failures.

**Learning objectives**

After this chapter, you should be able to:

- distinguish EVM machine state from persistent Ethereum world state;
- explain how bytecode, the program counter, stack, memory, calldata, and gas interact;
- distinguish CALL, DELEGATECALL, and STATICCALL execution contexts;
- explain the difference between a reverted frame and an invalid transaction;
- trace a simple SSTORE operation from stack operands to persistent state;
- identify the EVM behaviors that matter for smart-contract security.

**Prerequisites:** basic binary and hexadecimal notation, accounts, signed transactions, gas, and the [Execution Layer Overview](execution-layer-overview.md).

## 1. The EVM is a deterministic state machine

A contract is not executed as Solidity source code. A compiler translates source code into EVM bytecode. The EVM interprets that bytecode under the rules active for the block being processed.

At a high level, execution takes:

- code to execute;
- an execution frame and its input data;
- a message and block context;
- the current execution state;
- an available gas budget.

It produces an outcome such as successful completion, returned data, logs, or an execution failure, together with the state effects that survive the applicable rollback rules.

Given the same valid pre-state, transaction, block context, and fork rules, conforming execution clients must derive the same protocol-visible result. Clients may optimize execution internally, but they cannot change the externally observable semantics.

The EVM is therefore a protocol-defined virtual machine, not a specification of one physical CPU, database engine, or client implementation.

## 2. The execution frame: the EVM's working environment

A message call or contract creation runs in an **execution frame**. A frame contains the temporary machine state and the context needed to interpret the current code.

### Frame components

| Component | Meaning | Lifetime |
|---|---|---|
| Code | Bytecode being interpreted | Available to the frame; the deployed code is associated with an account |
| Program counter (PC) | Position of the next instruction in the code | One frame |
| Stack | Operand values used by opcodes | One frame |
| Memory | Expandable, byte-addressed working area | One frame |
| Calldata | Input bytes supplied to the frame | One frame; read-only to EVM instructions |
| Gas remaining | Execution budget available to the frame | One frame, with fork-defined call forwarding and settlement |
| Execution context | Values such as address, caller, call value, and block context | Defined by the call type and environment |

The EVM stack operates on 256-bit words and has a protocol-defined maximum depth of 1,024 items. Arithmetic instructions operate on these words; unsigned arithmetic wraps in the 256-bit domain. Opcodes such as SDIV interpret operands using signed-integer semantics, but the underlying stack item remains a 256-bit word.

Memory is byte-addressed. Operations such as MLOAD, MSTORE, CALL, and RETURN can require memory expansion. Memory is expanded to the required word boundary, and the expansion cost is based on the difference between the old and new active memory sizes. In the familiar EVM memory-cost model, the total cost for w words has a linear component and a quadratic component:

~~~text
C_mem(w) = G_memory * w + floor(w * w / 512)
expansion_charge = C_mem(new_words) - C_mem(old_words)
~~~

The gas schedule and applicable rules must always be checked for the target fork. Do not copy an opcode gas constant from an old article and assume it is valid for every fork.

### How an instruction is processed

A simplified interpreter loop is:

1. Read the byte at the current program counter.
2. Decode it as an opcode and determine its immediate data, if any.
3. Check stack requirements and other execution preconditions.
4. Calculate and charge the required gas, including dynamic costs such as memory expansion or state access.
5. Execute the operation using the current frame and transaction context.
6. Push results, update the program counter, or transfer control to another instruction or frame.
7. Continue until the frame returns, reverts, or halts exceptionally.

This is a conceptual interpreter loop. A client may optimize or compile execution internally, but the protocol-visible behavior must remain equivalent.

## 2.1 A frame at a glance

The following diagram separates the frame's temporary machine state from the transaction state it reads and updates. It is a conceptual view, not a statement about one client's in-memory object layout.

~~~mermaid
flowchart TB
  subgraph FRAME["One EVM execution frame"]
    CONTEXT["Call context and block environment"]
    CODE["Selected code and program counter"]
    DECODE["Decode current opcode"]
    STACK["256-bit operand stack"]
    GAS["Gas meter and dynamic-cost checks"]
    OP{"Opcode operation"}
    MEMORY["Frame-local memory"]
    INPUT["Read-only calldata"]
    NESTED["Nested call or contract creation"]
    OUTCOME["Return, REVERT, or exceptional halt"]

    CONTEXT --> DECODE
    CODE --> DECODE
    DECODE --> STACK
    DECODE --> GAS
    STACK --> OP
    GAS --> OP
    OP --> MEMORY
    OP --> INPUT
    OP --> NESTED
    NESTED --> OUTCOME
    MEMORY --> OUTCOME
    INPUT --> OUTCOME
  end

  OP -->|"SLOAD / SSTORE"| TXSTATE["Transaction-scoped state view"]
  OP -->|"TLOAD / TSTORE"| TRANSIENT["Transaction-scoped transient state"]
  TXSTATE -->|"Surviving changes"| BLOCK["Block transition and state commitment"]
  TRANSIENT -->|"Discarded at transaction end"| END["Transaction boundary"]
~~~

## 3. Do not confuse memory, calldata, storage, and code

These data areas solve different problems and have different persistence rules.

| Data area | Access | Persistence | Typical use |
|---|---|---|---|
| Stack | Opcode operands | Cleared when the frame ends | Arithmetic and instruction inputs |
| Memory | Byte-addressed reads and writes | Cleared when the frame ends | Temporary buffers and call data preparation |
| Calldata | Read-only input bytes | Available to the frame | Function selector and encoded arguments |
| Persistent storage | Account-scoped key-value state | Persists when state changes commit | Contract variables and durable protocol state |
| Transient storage | Account-scoped key-value state | Shared across frames in one transaction; cleared at transaction end | Temporary coordination between calls |
| Code | Bytecode selected for execution | Associated with account code semantics | Program instructions |

**Memory is not storage.** Writing a value with MSTORE changes only the current frame's memory. It does not update a contract storage slot.

**Calldata is not memory.** Calldata is the frame's read-only input. A contract can copy calldata into memory before processing or forwarding it, but the two areas remain distinct.

**Transient storage is not memory.** TLOAD and TSTORE access transaction-scoped state that can be shared by calls using the same storage context. Unlike memory, transient storage can be observed by later frames in the same transaction. Unlike persistent storage, it is discarded when the transaction ends. Writes made in a reverted frame are rolled back according to the transient-storage rules.

EIP-1153 introduced TLOAD and TSTORE. The exact opcode availability and gas rules depend on the active fork. See [EIP-1153](https://eips.ethereum.org/EIPS/eip-1153).

## 4. A concrete bytecode example: writing a storage slot

Consider this small runtime bytecode sequence:

~~~text
PUSH1 0x2a
PUSH1 0x00
SSTORE
STOP
~~~

Read it from top to bottom:

1. PUSH1 0x2a pushes the value 42 onto the stack.
2. PUSH1 0x00 pushes the storage key 0 onto the stack. The key is now the top item.
3. SSTORE pops the key first and the new value second, then attempts to write value 42 to slot 0 of the current storage context.
4. STOP ends the frame successfully.

The example shows the relationship between the stack and persistent storage. It does not specify one fixed SSTORE gas cost. SSTORE pricing depends on the original value at transaction start, the current value, the new value, access status, refund rules, and the active fork.

For comparison, MSTORE writes to frame memory rather than account storage. A value placed in memory disappears when the frame ends unless it is explicitly returned or copied into another operation.

## 5. Calls create nested execution frames

A contract can transfer control to another account. The EVM creates a child frame, executes the requested code, and then reports the child's outcome to the calling frame.

The call opcode determines which account supplies the code, which account owns the storage context, and which caller/value context is visible to the child.

| Operation | Code executed | Storage context | Caller and value context |
|---|---|---|---|
| CALL | Target account's code | Target account | New message context: caller is the current contract; value is the supplied call value |
| DELEGATECALL | Target account's code | Calling contract's context | Inherits caller and call value from the parent frame |
| STATICCALL | Target account's code | Target account | Read-only child context; no value is supplied |
| CREATE / CREATE2 | Initcode supplied for creation | New contract account being created | Creation context follows the CREATE operation and current execution frame |

Important distinctions:

- **CALL** executes another account's code with that account as the active storage context.
- **DELEGATECALL** executes code from another address while retaining the caller's storage context and propagating the parent caller/value. This is why proxy implementations can operate on the proxy's storage.
- **STATICCALL** sets a static execution context. State-changing operations are prohibited in that frame and its subcalls; an attempted prohibited operation causes an exception.
- **CREATE and CREATE2** execute initcode. The bytes returned by successful initcode become the account's deployed runtime code. Initcode and runtime code are not interchangeable.

A child frame can return data or report failure. A parent frame can inspect that outcome and decide whether to continue or propagate the failure. A child failure does not necessarily make the entire transaction fail.

The full semantics are fork-defined. See [EIP-7: DELEGATECALL](https://eips.ethereum.org/EIPS/eip-7) and [EIP-214: STATICCALL](https://eips.ethereum.org/EIPS/eip-214).

## 6. Gas is protocol resource accounting

Gas is a protocol-defined measure of resource consumption. It is not a direct measurement of wall-clock execution time or a promise that every opcode takes the same amount of CPU time on every machine.

An opcode can have:

- a fixed base cost;
- a dynamic cost based on its operands;
- a memory-expansion charge;
- a state-access charge;
- a call or contract-creation charge;
- fork-specific conditions or refunds.

State access is particularly important. EIP-2929 introduced warm/cold access accounting for addresses and storage keys. EIP-2200 defines structured SSTORE net gas metering based on original, current, and new slot values. EIP-3529 changed refund rules. These are examples of why gas costs must be tied to the active fork rather than memorized as timeless constants.

References: [EIP-2200](https://eips.ethereum.org/EIPS/eip-2200), [EIP-2929](https://eips.ethereum.org/EIPS/eip-2929), and [EIP-3529](https://eips.ethereum.org/EIPS/eip-3529).

Gas serves two related purposes:

1. It bounds computation and resource consumption so that a transaction cannot execute indefinitely or consume unlimited resources.
2. It provides a protocol accounting mechanism for the resources consumed by a transaction.

Transaction fees are settled by the transaction/block processing rules around EVM execution. The EVM consumes gas; it does not independently decide the network's fee market or transaction inclusion policy. See [EIP-1559](https://eips.ethereum.org/EIPS/eip-1559).

## 7. Revert, exceptional halt, and successful return

An EVM frame can finish in several different ways.

| Outcome | State effects of the frame | Gas behavior | Caller-visible result |
|---|---|---|---|
| Successful return | Frame changes are eligible to be incorporated into the parent transaction state | Unused frame gas is returned under call rules | Success and return data |
| REVERT | Changes made in the reverted scope are rolled back; logs from that scope are discarded | Remaining gas is not automatically consumed | Failure and optional revert data |
| Exceptional halt, such as out of gas or invalid opcode | Changes made in the failing scope are rolled back | The failing frame's remaining execution gas is consumed under the exceptional-halt rules | Failure without a normal successful return |

REVERT is not the same as running out of gas. EIP-140 introduced an explicit way to abort execution, roll back state changes, and provide return data without consuming all remaining gas.

A child-frame revert can be caught by the caller. If the caller handles the failure and later completes successfully, the top-level transaction can still succeed. If the top-level execution fails, the transaction receipt reports failure even though the transaction itself may still have been valid for inclusion.

See [EIP-140: REVERT](https://eips.ethereum.org/EIPS/eip-140) and [EIP-658: Receipt Status](https://eips.ethereum.org/EIPS/eip-658).

## 8. Fork-dependent EVM behavior

The EVM is a stable conceptual model, but its instruction set, gas schedule, account-code behavior, and state rules evolve through network upgrades.

Examples include:

- **Transient storage:** EIP-1153 added TLOAD and TSTORE with transaction-scoped lifetime.
- **Warm/cold access accounting:** EIP-2929 changed gas accounting for state access.
- **SELFDESTRUCT semantics:** EIP-6780 restricted the historical deletion behavior. Do not infer that every SELFDESTRUCT call deletes code and storage.
- **Delegated code for EOAs:** EIP-7702 introduced a delegation designator in an account's code field. An account that historically behaved as an EOA can therefore participate in code execution through delegation. This does not make its delegation designator identical to ordinary deployed runtime bytecode.

When explaining one of these features, cite the relevant EIP and identify the fork in which the rule applies. See [EIP-6780](https://eips.ethereum.org/EIPS/eip-6780) and [EIP-7702](https://eips.ethereum.org/EIPS/eip-7702).

## 9. Security implications

The EVM's context and rollback rules are directly relevant to smart-contract security.

- **Reentrancy:** CALL transfers control to another account. That account can call back into the original contract before the original frame completes. Review which state changes have happened before each external call.
- **DELEGATECALL storage context:** delegated code writes to the caller's storage context. An incompatible storage layout or untrusted implementation address can corrupt critical state or authorize unintended behavior.
- **STATICCALL assumptions:** static execution prevents state changes in the static subtree, but it does not prove that returned data is honest or that the called contract is harmless.
- **Gas griefing and denial of service:** loops, memory expansion, external calls, and expensive state access can consume the available gas budget.
- **Transient-storage misuse:** transient values survive across frames within one transaction and are rolled back on frame reverts. They are not automatically cleared on every return from an internal call.
- **Fork assumptions:** contracts and tools that rely on historical opcode costs or SELFDESTRUCT behavior can become incorrect after a fork.

These are security consequences of execution semantics, not claims that every use of the corresponding opcode is vulnerable.

## 10. What the EVM does not decide

The EVM does not determine:

- whether a remote node will accept a transaction into its local txpool;
- whether the transaction will propagate to peers;
- which proposer will include the transaction or its position in a block;
- whether the containing Beacon block is canonical or finalized.

Those questions belong to transaction-pool policy, block construction, execution-payload validation, and the Consensus Layer. Continue with [Transaction Lifecycle](transaction-lifecycle.md), [State Transition](state-transition.md), and [Fork Choice and Gasper](../03-consensus-layer/fork-choice.md).

## Summary

The EVM is the deterministic bytecode execution engine inside the Execution Client. Its frame-local machine state (program counter, stack, memory, and gas) is distinct from persistent account storage. Calls create nested frames whose context depends on the opcode used. Frame failures follow explicit rollback and gas rules, while transaction-level accounting is handled by the surrounding state transition.

## Check your understanding

1. Why does writing a value with MSTORE not modify a contract's persistent state?
2. How does DELEGATECALL differ from CALL with respect to storage context?
3. What is the difference between REVERT and an out-of-gas exceptional halt?
4. Why can a transaction have a failed receipt and still change the sender's nonce and fee balance?
5. Why should an audit never assume one fixed SSTORE gas cost across all forks?

## Primary sources

- [Ethereum.org — EVM](https://ethereum.org/en/developers/docs/evm/)
- [Ethereum Execution Specifications](https://github.com/ethereum/execution-specs)
- [Execution Specifications — Amsterdam EVM interpreter (pinned snapshot)](https://github.com/ethereum/execution-specs/blob/a7c0f8f66608c9c4d0f0a77a03abfdb3754adb58/src/ethereum/forks/amsterdam/vm/interpreter.py)
- [Execution Specifications — Amsterdam EVM gas model (pinned snapshot)](https://github.com/ethereum/execution-specs/blob/a7c0f8f66608c9c4d0f0a77a03abfdb3754adb58/src/ethereum/forks/amsterdam/vm/gas.py)
- [EIP-7 — DELEGATECALL](https://eips.ethereum.org/EIPS/eip-7)
- [EIP-140 — REVERT](https://eips.ethereum.org/EIPS/eip-140)
- [EIP-214 — STATICCALL](https://eips.ethereum.org/EIPS/eip-214)
- [EIP-1153 — Transient Storage](https://eips.ethereum.org/EIPS/eip-1153)
- [EIP-2200 — SSTORE Net Gas Metering](https://eips.ethereum.org/EIPS/eip-2200)
- [EIP-2929 — Warm/Cold Access Costs](https://eips.ethereum.org/EIPS/eip-2929)
- [EIP-3529 — Reduction in Refunds](https://eips.ethereum.org/EIPS/eip-3529)
- [EIP-6780 — SELFDESTRUCT Changes](https://eips.ethereum.org/EIPS/eip-6780)
- [EIP-7702 — Set Code for EOAs](https://eips.ethereum.org/EIPS/eip-7702)

**Versioning note:** the pinned Execution Specifications links identify one fork-specific executable specification snapshot. They are implementation-oriented references, not a claim that every client uses the same internal architecture or that every rule shown is active on every network. Always select the fork rules relevant to the chain and block being studied.
