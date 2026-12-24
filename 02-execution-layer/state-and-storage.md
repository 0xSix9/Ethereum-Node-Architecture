# Execution State and Storage

## Purpose and scope

This chapter explains the persistent data model used by Ethereum's Execution Layer and how that data is committed cryptographically. It connects the EVM's storage operations to the global world state, account and storage tries, block-header roots, and proof verification.

The key distinction is between **logical protocol state** and a client's **physical storage implementation**. Ethereum specifies the values and commitments that clients must agree on. It does not require every client to use the same database engine, file layout, cache, indexing strategy, or pruning policy.

**Learning objectives**

After this chapter, you should be able to:

- describe the account fields represented in the execution state;
- explain the relationship between the global state trie and per-account storage tries;
- distinguish stateRoot, transactionsRoot, and receiptsRoot;
- explain why code bytes are addressed through codeHash;
- distinguish memory, calldata, persistent storage, and transient storage;
- explain what an account/storage proof proves and what it does not prove;
- reason about historical-state availability and pruning.

**Prerequisites:** [EVM Overview](evm-overview.md), accounts, hashes, RLP encoding, and the basic idea of a Merkle tree.

## 1. World state: the persistent execution state

The Execution Layer maintains a protocol-level mapping from account addresses to account records. This is commonly called the **world state**.

A conventional account record is represented by four protocol fields:

| Field | Meaning |
|---|---|
| nonce | Account transaction nonce, or the contract creation nonce as applicable |
| balance | Account balance, denominated in wei |
| storageRoot | Root hash committing to this account's persistent storage trie |
| codeHash | Hash identifying the account's code representation |

This four-field representation is the protocol-facing account encoding. Client implementations may store account metadata and storage in different internal structures and derive storageRoot when computing the state commitment.

The account record does not contain an arbitrary Solidity variable list. Solidity variables are compiler-defined positions in the account's storage key-value space. The EVM sees storage keys and 256-bit values; it does not know the source-level names or types of Solidity variables.

### Contract code is committed through codeHash

The codeHash field commits to the account's code bytes. The code bytes are retrieved by their hash in the client's code storage. They are not copied into the account's four-field record.

This distinction matters when reasoning about proofs: the account proof authenticates the codeHash field. A verifier that also needs the bytecode must obtain the code bytes and independently check that their hash matches the authenticated codeHash.

**Fork-specific account-code note:** EIP-7702 introduced a delegation designator in an account's code field. Do not assume that every externally owned account always has empty-code semantics, or that a delegation designator is the same thing as ordinary deployed runtime bytecode. See [EIP-7702](https://eips.ethereum.org/EIPS/eip-7702).

## 2. The global state trie

Ethereum's execution state is committed using a Merkle Patricia Trie (MPT). The global state trie maps hashed account addresses to encoded account records.

Conceptually:

~~~text
state trie key   = keccak256(account_address)
state trie value = RLP([nonce, balance, storageRoot, codeHash])
~~~

The address is hashed before it is used as the trie key. This is often called a *secure trie*: the path is derived from a cryptographic hash of the original key.

A Merkle Patricia Trie combines two ideas:

- **Patricia path compression:** shared or single-child path segments can be compressed rather than represented as a long chain of redundant nodes.
- **Merkle commitments:** node references are committed by hashes, allowing a root hash to commit to the complete key-value mapping.

The main node forms are:

| Node form | Conceptual structure | Purpose |
|---|---|---|
| Branch | Sixteen child references plus an optional value | Represents a point where key paths diverge |
| Extension | A compact path segment and a child reference | Compresses a shared path prefix |
| Leaf | A compact remaining path and a value | Stores the value at the end of a key path |

Trie paths are expressed as nibbles (four-bit pieces). Compact hex-prefix encoding distinguishes leaf and extension paths. A child may be represented inline when its encoded representation is sufficiently short, or by a hash reference. These encoding details matter when constructing or verifying a proof.

The root hash changes when an account record changes. Since storageRoot is part of the account record, changing a contract storage slot can change that account's storage root, the account's encoded value, and ultimately the global state root.

## 3. Each account has its own storage trie

Persistent contract storage is represented by a separate storage trie for each account.

Conceptually:

~~~text
storage trie key   = keccak256(storage_slot_key)
storage trie value = RLP(storage_value)
~~~

The storage slot key is a 256-bit value. A slot whose value is zero is represented as absent under the trie rules rather than as a durable nonzero entry.

The root of an account's storage trie is the account's storageRoot. An account with no persistent storage entries uses the empty storage-trie root.

This creates a two-level commitment:

1. The global state trie commits to the account record.
2. The account record's storageRoot commits to that account's storage trie.

A storage proof is therefore not verified directly against the global state root as though all storage slots were global leaves. The verifier first authenticates the account record and its storageRoot, then verifies the requested storage slot against that storageRoot.

## 4. Code storage and account commitments

The logical relationship between account state, storage, code, and block commitment is:

~~~mermaid
flowchart TD
  HEADER["Execution block header<br/>stateRoot"] --> WORLD["Global state MPT"]
  WORLD --> ACCOUNT["Account record<br/>nonce · balance · storageRoot · codeHash"]
  ACCOUNT -->|storageRoot| STORAGE["Per-account storage MPT"]
  ACCOUNT -->|codeHash| CODE["Code bytes addressed by hash"]
  STORAGE --> SLOT["Hashed storage-slot key<br/>RLP-encoded value"]
  CODE --> BYTECODE["Bytecode used by EVM execution"]
~~~

The diagram describes protocol commitments, not a mandatory physical database layout.

The state trie commits to account records. The storage trie commits to persistent storage values. The code hash commits to the corresponding bytecode. A client may place these data in different database tables, files, caches, or content-addressed stores, provided it produces and verifies the required protocol commitments.

## 5. Three block roots that must not be confused

An execution block header contains several independent commitments. Three important ones are:

| Header field | What it commits to | Main question it answers |
|---|---|---|
| stateRoot | The post-execution global account state | What is the resulting execution state after the block transition? |
| transactionsRoot | The ordered transaction list in the block | Which transactions, in which order, are included? |
| receiptsRoot | The ordered transaction receipts | What execution outcomes, gas accounting, and logs were recorded? |

These roots are not interchangeable.

For example, a transaction can be included in transactionsRoot while its execution fails. Its receipt is still included in receiptsRoot with a failure status. The resulting stateRoot reflects the state changes that survive the transaction's rollback and settlement rules.

The roots allow a verifier to check different claims. A transaction proof does not prove an account balance; an account proof does not prove that a transaction succeeded; and a receipt proof does not by itself authenticate the block or its place in the canonical chain.

## 6. Memory, calldata, persistent storage, and transient storage

These data areas are easy to confuse but have different owners and lifetimes.

| Area | Owner/context | Lifetime | Included in world state? |
|---|---|---|---|
| Stack | One EVM frame | Frame execution | No |
| Memory | One EVM frame | Frame execution | No |
| Calldata | One EVM frame's input | Frame execution | No |
| Persistent storage | Account storage context | Persists across successful state transitions | Yes, through storageRoot and stateRoot |
| Transient storage | Account storage context within a transaction | Shared by eligible frames in one transaction; cleared at transaction end | No |

Transient storage was introduced by EIP-1153 through TLOAD and TSTORE. It behaves like account-scoped storage during a transaction, including rollback behavior across reverted frames, but it is discarded at the end of that transaction.

Storage ownership follows the call context. With CALL or STATICCALL, the target account owns the storage context. With DELEGATECALL or CALLCODE, the caller's storage context is retained. This is particularly important for proxy contracts and transient-storage reentrancy guards.

A common security mistake is to treat transient storage like frame-local memory. It is not cleared when an internal call simply returns. Another mistake is to assume that transient values persist into the next transaction. They do not.

See [EIP-1153](https://eips.ethereum.org/EIPS/eip-1153) and the [EVM Overview](evm-overview.md).

## 7. Proofs: what is authenticated and what is not

An account proof demonstrates that an encoded account record is included under a specific state root. A storage proof demonstrates that a value is included under a specific account storage root.

A typical proof-verification process has two layers:

1. **Authenticate the state root.** Obtain the execution state root from a block header whose relationship to Ethereum's accepted chain is itself authenticated.
2. **Verify the trie path.** Verify the account proof against the state root. Extract the account's storageRoot. If storage is required, verify the storage proof against that storageRoot.

The Execution JSON-RPC method eth_getProof can return account and storage proof material. The returned proof is data to verify, not a statement that should be trusted merely because a node supplied it.

A syntactically valid proof against an unauthenticated or attacker-selected root does not establish a trustworthy Ethereum fact. Root authentication and proof verification are separate requirements.

For the API surface, see [Execution JSON-RPC](../05-client-communication/execution-json-rpc.md). For the relationship between consensus headers and execution commitments, see [Light Clients](../06-node-operation/light-client.md).

## 8. Historical state, pruning, and archive behavior

A client may retain the current execution state while pruning historical state data that is not required for its configured workload. Historical block bodies, receipts, historical state versions, traces, and indexes are separate data categories.

Do not assume that a node can answer every historical-state query merely because it is a full node. The retention and indexing behavior depends on the client, synchronization mode, database design, and configuration. Archive-capable deployments are intended for workloads that need historical state, but archive behavior and supported query capabilities are also client-specific.

Pruning does not change the protocol definition of stateRoot. It changes which historical data the local node retains and can serve.

## 9. Security implications

- **Untrusted RPC proofs:** verify the root's authenticity and the proof path yourself when the application requires trust-minimized data.
- **Storage layout:** proxy and delegated-code designs must avoid unintended storage-slot collisions. A code change can interpret existing slots differently.
- **Transient storage:** transaction-scoped state can cross call-frame boundaries. Reentrancy logic must account for nested calls and reverts.
- **Code hash assumptions:** EIP-7702 changes some historical assumptions about externally owned account code. Code inspection must follow the applicable fork semantics.
- **Pruning and availability:** a client may be unable to serve historical data even when it is correctly following the current chain.

## Summary

The world state is a global account map committed by stateRoot. Each account's storageRoot commits to its own persistent storage trie; codeHash commits to code stored by hash. Transactions and receipts have their own roots. Memory, calldata, and transient storage are not persistent world-state entries. A proof is useful only when both the root and the proof path are authenticated.

## Check your understanding

1. Why is storageRoot part of an account record rather than a global list of every storage slot?
2. What is the difference between stateRoot and receiptsRoot?
3. Why does an account proof need an authenticated state root?
4. Where are the code bytes represented relative to the account record?
5. Why does transient storage survive an internal return but not the end of the transaction?

## Primary sources

- [Ethereum.org — Accounts](https://ethereum.org/en/developers/docs/accounts/)
- [Ethereum.org — Patricia Merkle Trie](https://ethereum.org/en/developers/docs/data-structures-and-encoding/patricia-merkle-trie/)
- [Ethereum Execution Specifications](https://github.com/ethereum/execution-specs)
- [Execution Specifications — State model (pinned snapshot)](https://github.com/ethereum/execution-specs/blob/a7c0f8f66608c9c4d0f0a77a03abfdb3754adb58/src/ethereum/state.py)
- [Execution Specifications — MPT-backed state (pinned snapshot)](https://github.com/ethereum/execution-specs/blob/a7c0f8f66608c9c4d0f0a77a03abfdb3754adb58/src/ethereum/state_mpt.py)
- [EIP-1186 — eth_getProof](https://eips.ethereum.org/EIPS/eip-1186)
- [Execution APIs — eth_getProof](https://github.com/ethereum/execution-apis)
- [EIP-1153 — Transient Storage](https://eips.ethereum.org/EIPS/eip-1153)
- [EIP-7702 — Set Code for EOAs](https://eips.ethereum.org/EIPS/eip-7702)

**Implementation note:** the pinned Execution Specifications code illustrates one fork-specific model. Its internal account and database structures are not a requirement that every execution client must use the same storage layout.
