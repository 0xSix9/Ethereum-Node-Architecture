# Ethereum Node Architecture Glossary

Definitions are concise orientation notes, not substitutes for the specifications. Use the linked chapters for the full mechanism and fork-specific details.

| Term | Meaning |
|---|---|
| **Account proof** | A Merkle Patricia Trie proof that an encoded account record is included under a particular execution state root. The root itself must also be authenticated. |
| **Beacon Chain** | Ethereum's consensus-layer chain and state machine. |
| **Beacon block** | A consensus-layer block containing consensus data and an execution payload. |
| **Beacon API** | HTTP API exposed by a consensus client for consensus data and validator-related operations. |
| **Calldata** | Read-only input bytes supplied to an EVM execution frame. |
| **Checkpoint** | A Beacon Chain block identified at an epoch boundary and used by Casper FFG. |
| **CL (Consensus Layer)** | The part of Ethereum responsible for Proof of Stake consensus, fork choice, and finality. |
| **Code hash (codeHash)** | The hash committed by an account record to identify its code representation. |
| **Consensus Client** | Software implementing the consensus-layer protocol. |
| **DELEGATECALL** | EVM call operation that executes code from another address while retaining the caller's storage context and propagating the parent caller/value context. |
| **EVM (Ethereum Virtual Machine)** | Deterministic bytecode execution environment implemented by execution clients. |
| **EVM frame** | One message-call or contract-creation execution context, with its own program counter, stack, memory, gas budget, and call context. |
| **EL (Execution Layer)** | The part of Ethereum responsible for EVM execution, transactions, and execution state. |
| **Engine API** | Authenticated interface connecting a local consensus client and execution client. |
| **Epoch** | A protocol-defined grouping of Beacon Chain slots used for validator duties and checkpoint accounting. |
| **Execution Client** | Software implementing transaction execution and execution-layer state transition. |
| **Execution payload** | Execution-layer block data embedded in a Beacon block. |
| **Execution state / world state** | The protocol-level mapping from account addresses to account records. |
| **Execution state transition** | The deterministic process that derives an execution block's post-state and commitments from its parent state, ordered transactions, block context, and fork rules. |
| **Execution receipt status** | The top-level transaction execution outcome recorded in a receipt: 1 for success and 0 for failure under EIP-658. |
| **Finality** | Protocol-level finalization of a checkpoint under Casper FFG. |
| **Fork choice** | Rule used to select the current head among competing valid branches. |
| **Gasper** | Common name for Ethereum's combined fork-choice and finality design (LMD-GHOST + Casper FFG). |
| **Initcode** | Bytecode executed during contract creation. Its successful output becomes the contract's deployed runtime code. |
| **LMD-GHOST** | Latest-message-driven fork-choice rule that selects the head by weighing validators' latest messages over subtrees. |
| **Memory** | Expandable, byte-addressed temporary data area belonging to one EVM frame. |
| **MPT (Merkle Patricia Trie)** | Trie structure used to commit to Ethereum execution state and related key-value data. |
| **P2P** | Peer-to-peer networking between independently operated nodes. |
| **Persistent storage** | Account-scoped key-value state that survives successful execution and is committed through storageRoot and stateRoot. |
| **Precompile** | Protocol-defined address that exposes a specified operation, often cryptographic, through call semantics rather than ordinary deployed bytecode. |
| **Program counter (PC)** | EVM frame field identifying the next bytecode instruction to process. |
| **Receipt** | Protocol data recording a transaction's execution status, cumulative gas accounting, logs, and related fields. |
| **RLP** | Recursive Length Prefix encoding used in Ethereum protocol data structures, including account and trie-node encodings. |
| **RLPx** | Encrypted transport used by the execution-layer devp2p stack. |
| **State root (stateRoot)** | Cryptographic commitment to the execution world state after the relevant block transition. |
| **Storage root (storageRoot)** | Root hash committing to one account's persistent storage trie. |
| **Storage trie** | Per-account Merkle Patricia Trie that commits to persistent contract storage slots. |
| **Transient storage** | Account-scoped key-value state shared by frames within one transaction and discarded at transaction end. |
| **Transaction pool (txpool)** | A node-local collection of transactions awaiting possible inclusion in an execution payload. |
| **Validator Client (VC)** | Software that manages validator signing duties and keys or connects to a signer. |
| **World state** | The global execution state mapping addresses to account records. |
| **Weak subjectivity** | Proof of Stake trust model requiring a sufficiently recent trusted checkpoint for safe long-offline synchronization. |

## Related sections

- [Node Architecture](01-node-overview/node-architecture.md)
- [EVM Overview](02-execution-layer/evm-overview.md)
- [Execution State and Storage](02-execution-layer/state-and-storage.md)
- [Execution State Transition](02-execution-layer/state-transition.md)
- [Fork Choice](03-consensus-layer/fork-choice.md)
- [Engine API](05-client-communication/engine-api.md)
- [Networking](07-networking/overview.md)

## Primary sources

- [Ethereum Execution Specifications](https://github.com/ethereum/execution-specs)
- [Ethereum.org — EVM](https://ethereum.org/en/developers/docs/evm/)
- [Ethereum.org — Accounts](https://ethereum.org/en/developers/docs/accounts/)
- [Ethereum.org — Patricia Merkle Trie](https://ethereum.org/en/developers/docs/data-structures-and-encoding/patricia-merkle-trie/)
- [EIP-1153 — Transient Storage](https://eips.ethereum.org/EIPS/eip-1153)
- [EIP-658 — Receipt Status](https://eips.ethereum.org/EIPS/eip-658)
