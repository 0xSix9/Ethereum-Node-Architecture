# Execution Layer Overview

The Execution Layer (EL) is responsible for executing transactions and computing changes to account and smart contract state.

## Responsibilities

- Receive and propagate transactions through the peer-to-peer network.
- Validate transactions according to Execution rules.
- Execute smart contract bytecode in the EVM.
- Calculate gas usage and state changes.
- Build and validate Execution Payloads.
- Expose the Execution JSON-RPC API to applications.

## Conceptual Inputs and Outputs

The main inputs for executing a block are the parent state and the block's transaction list. Executing the transactions in order produces a new state and transaction receipts. The result is checked against protocol rules and the block's commitments.

```mermaid
flowchart LR
  T[Transactions] --> V[Transaction Validation]
  P[Parent State] --> E[EVM Execution]
  V --> E
  E --> S[New Execution State]
  E --> R[Receipts / Logs]
  S --> H[State Root]
```

## What the EL Does Not Do on Its Own

In post-Merge Ethereum, an Execution Client does not independently determine the canonical chain using Proof of Stake consensus. That responsibility belongs to the Consensus Layer. The two clients coordinate through the Engine API.
