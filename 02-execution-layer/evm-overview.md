# EVM Overview

The Ethereum Virtual Machine (EVM) is the deterministic execution environment for Ethereum smart contracts.

## Core Concepts

- **Bytecode:** The instructions produced when a smart contract is compiled.
- **Opcode:** A low-level EVM instruction, such as ADD, SLOAD, or CALL.
- **Stack:** The primary data structure used to hold temporary values during opcode execution.
- **Memory:** Temporary data space used during a message call.
- **Storage:** Persistent contract data that is part of the blockchain state.
- **Gas:** The unit used to measure computational and resource costs.

## The EVM and the Execution Client

The EVM is part of an Execution Client's execution logic; it is not an independent network client. The Execution Client validates a transaction and provides the execution environment. The EVM executes the contract instructions, and the resulting changes are applied to state.

## References

- [Ethereum Virtual Machine](https://ethereum.org/en/developers/docs/evm/)
- [Execution Specifications](https://github.com/ethereum/execution-specs)
