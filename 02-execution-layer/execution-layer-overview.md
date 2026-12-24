# Execution Layer Overview

## Responsibility

The Execution Layer (EL) defines how transactions are validated and executed, how the resulting account state is represented, and how execution data is made available to applications and the consensus layer.

An Execution Client is one implementation of those rules. It does not independently decide Ethereum's Proof of Stake canonical head. After The Merge, it works with a Consensus Client.

## Core responsibilities

1. **Transaction handling:** accept signed transactions through configured interfaces, apply local admission policy, and maintain a transaction pool.
2. **P2P exchange:** propagate execution transactions and exchange execution-chain data with peers; use the optional SNAP protocol for authenticated bulk state transfer during supported synchronization modes.
3. **EVM execution:** execute transactions in order using the fork-specific EVM rules and gas schedule.
4. **State transition:** derive the post-state and execution commitments for a candidate or received payload.
5. **Payload construction:** build an execution payload when requested by the CL, using payload attributes and a client-specific selection strategy.
6. **Payload validation:** validate a payload received from the CL against parent state and execution rules.
7. **Application API:** expose Execution JSON-RPC methods for chain queries, simulation, and transaction submission.

## Inputs and outputs

The EL consumes signed transactions, parent execution state, fork-dependent block context, and payload attributes where a new payload is requested. It produces or validates an execution payload and computes commitments such as the state root and receipts root.

The Consensus Client supplies the consensus-selected execution ancestry and block-construction context through the Engine API. The EL reports execution status; the CL remains responsible for consensus fork choice and finality.

## EL is not the whole node

An execution client alone does not implement post-Merge Proof of Stake consensus. A normal post-Merge node pairs an EL with a CL. The two clients also use separate P2P networks.

## Fork-aware execution topics

The execution rules and payload schema are fork-dependent. In the 24 December 2026 repository snapshot:

- Fusaka / Osaka execution rules are active on Mainnet.
- Amsterdam / Glamsterdam execution rules are available on Sepolia and Hoodi but are not active on Mainnet.
- BAL and state-pricing material must therefore be read as fork-specific testnet / future-Mainnet behavior.

See [Protocol and Fork Status](../protocol-status.md), [Block-Level Access Lists and Parallel Execution](block-access-lists-and-parallel-execution.md), and [Engine API](../05-client-communication/engine-api.md).

## Topics in this section

- [Execution Clients](execution-clients.md)
- [SNAP Protocol](snap-protocol.md)
- [Transaction Lifecycle](transaction-lifecycle.md)
- [Transaction Pool](txpool.md)
- [EVM Overview](evm-overview.md)
- [State and Storage](state-and-storage.md)
- [State Transition](state-transition.md)
- [Block-Level Access Lists and Parallel Execution](block-access-lists-and-parallel-execution.md)

## Primary sources

- [Execution Specifications](https://github.com/ethereum/execution-specs)
- [Execution APIs](https://github.com/ethereum/execution-apis)
- [Ethereum Node Architecture](https://ethereum.org/en/developers/docs/nodes-and-clients/node-architecture/)
- [Protocol and Fork Status](../protocol-status.md)
