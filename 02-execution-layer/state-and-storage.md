# Execution State and Storage

## 1. The execution state

The execution state is the protocol-level mapping from account addresses to account records. A conventional account record contains:

- `nonce`
- `balance`
- `storageRoot`
- `codeHash`

The storage root commits to the account's contract storage trie. The code hash identifies the account's code, which is stored separately from the account record. An externally owned account usually has empty-code semantics; a contract account has code and may have persistent storage.

## 2. The global state trie

Ethereum's execution state is committed using a Merkle Patricia Trie (MPT). Conceptually, a key-value map is represented by a tree whose nodes are encoded and hashed. A root hash commits to the entire map: changing an account record changes the relevant path and therefore changes the root.

For the state trie, the account address is hashed to derive the trie key. The account value is an RLP-encoded account record. Contract storage is represented by a separate storage trie; storage-slot keys are also hashed before lookup. Contract bytecode is addressed by its code hash rather than being stored as a value in every account record.

The trie is both a storage structure and a commitment structure. It allows a client to produce a Merkle proof showing that a particular account or storage value is included under a known root.

## 3. State root and block headers

The execution block header contains a `stateRoot` that commits to the post-state after executing the block's transactions and applicable protocol-level state transitions. A verifier can recompute execution and compare the result with the commitment.

The state root is not a snapshot of a database file. It is a cryptographic commitment to a logical state. Different clients may use different physical databases, caching, pruning, or indexing strategies while producing the same protocol-defined root.

## 4. Storage, memory, and calldata

| Data area | Lifetime | Writable by executing code? | Main purpose |
|---|---|---|---|
| Stack | One EVM frame | Yes | Opcode operands |
| Memory | One EVM frame | Yes | Temporary byte arrays |
| Calldata | Call input | No, read-only | Function input and message data |
| Storage | Persistent account state | Yes, subject to execution rules | Contract's durable key-value data |
| Code | Persistently associated with account | Not by ordinary storage writes | EVM bytecode |

These areas have different gas and persistence semantics. In particular, memory is not contract storage, and calldata is not a persistent account variable.

## 5. Historical state, pruning, and archive behavior

A node can retain recent state while pruning historical trie data that is no longer required for its configured workload. An archive configuration preserves historical state needed to query old block states, but storage schemes and available indexes vary by client.

Do not assume a universal retention window such as a fixed number of blocks. Pruning behavior is client- and configuration-specific, and historical block bodies, receipts, state, and indexes are distinct data categories.

## 6. Proof verification and light access

An account or storage proof is meaningful only when checked against an authenticated state root. A proof returned by an RPC provider is not trustworthy merely because it is syntactically valid; the verifier must independently authenticate the root and verify the path/value relationship.

A consensus light client can authenticate recent consensus headers using the light-client protocol. A higher-level application can then use suitable proofs against an authenticated execution state commitment, provided the data format and fork-specific linkage are correctly verified.

## Sources

- [Execution Specifications](https://github.com/ethereum/execution-specs)
- [Ethereum Data Structures](https://ethereum.org/en/developers/docs/data-structures-and-encoding/patricia-merkle-trie/)
- [Ethereum JSON-RPC: eth_getProof](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_getproof)
- [Ethereum Yellow Paper](https://ethereum.github.io/yellowpaper/paper.pdf)
