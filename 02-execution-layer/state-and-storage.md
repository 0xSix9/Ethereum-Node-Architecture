# Execution State and Storage

The Execution State represents the state of Ethereum accounts. Transaction execution changes this state.

## Account State

Each account in Ethereum's state model is represented by data that includes:

- Nonce
- Balance
- Storage root
- Code hash

Accounts with code execute smart contract logic. Externally owned accounts can sign and send transactions.

## State Trie

Ethereum uses data structures based on the Merkle Patricia Trie to commit to state data. The State Root in a block header is a cryptographic commitment to the state associated with that block.

## Storage Is Different from Memory

- **Memory:** Temporary data used during the current execution.
- **Storage:** Persistent contract data that is part of the contract's state.
- **Calldata:** Input data supplied to a call, which is generally read-only during execution.

## Why Does This Matter?

Understanding state and storage is essential for understanding EVM execution, gas costs, state roots, synchronization, and client behavior.
