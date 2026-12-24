# Ethereum Node Architecture Glossary

Definitions are concise orientation notes, not substitutes for the specifications.

| Term | Meaning |
|---|---|
| **Beacon Chain** | Ethereum's consensus-layer chain and state machine. |
| **Beacon block** | A consensus-layer block containing consensus data and an execution payload. |
| **Beacon API** | HTTP API exposed by a consensus client for consensus data and validator-related operations. |
| **Checkpoint** | A Beacon Chain block identified at an epoch boundary and used by Casper FFG. |
| **CL (Consensus Layer)** | The part of Ethereum responsible for Proof of Stake consensus, fork choice, and finality. |
| **Consensus Client** | Software implementing the consensus-layer protocol. |
| **Execution Client** | Software implementing transaction execution and execution-layer state transition. |
| **EL (Execution Layer)** | The part of Ethereum responsible for EVM execution, transactions, and execution state. |
| **Engine API** | Authenticated interface connecting a local consensus client and execution client. |
| **Epoch** | A protocol-defined grouping of Beacon Chain slots used for validator duties and checkpoint accounting. |
| **Execution payload** | Execution-layer block data embedded in a Beacon block. |
| **Execution state** | The account state resulting from execution-layer state transitions. |
| **Fork choice** | Rule used to select the current head among competing valid branches. |
| **Finality** | Protocol-level finalization of a checkpoint under Casper FFG. |
| **Gasper** | Common name for Ethereum's combined fork-choice and finality design (LMD-GHOST + Casper FFG). |
| **LMD-GHOST** | Latest-message-driven fork-choice rule that selects the head by weighing validators' latest messages over subtrees. |
| **MPT** | Merkle Patricia Trie, Ethereum's execution state commitment structure. |
| **Payload attributes** | Fork-dependent inputs supplied by the CL to the EL when initiating execution payload construction. |
| **P2P** | Peer-to-peer networking between independently operated nodes. |
| **RLPx** | Encrypted transport used by the execution-layer devp2p stack. |
| **Slot** | A time unit in the Beacon Chain during which a proposer may be selected to propose a block. |
| **State root** | Cryptographic commitment to the execution state after the relevant block transition. |
| **Sync committee** | Validator committee whose signatures support consensus light-client updates. |
| **Transaction pool (txpool)** | A node-local collection of transactions awaiting possible inclusion in an execution payload. |
| **Validator Client (VC)** | Software that manages validator signing duties and keys or connects to a signer. |
| **Weak subjectivity** | Proof of Stake trust model requiring a sufficiently recent trusted checkpoint for safe long-offline synchronization. |

## Related sections

- [Node Architecture](01-node-overview/node-architecture.md)
- [Execution State and Storage](02-execution-layer/state-and-storage.md)
- [Fork Choice](03-consensus-layer/fork-choice.md)
- [Engine API](05-client-communication/engine-api.md)
- [Networking](07-networking/overview.md)
