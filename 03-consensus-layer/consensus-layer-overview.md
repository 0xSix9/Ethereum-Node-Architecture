# Consensus Layer Overview

The Consensus Layer (CL) coordinates agreement among Ethereum nodes on the canonical chain and applies the network's Proof of Stake rules.

## Responsibilities

- Follow the Beacon Chain.
- Manage fork choice.
- Process block proposals and attestations.
- Calculate checkpoints and finality.
- Coordinate with the Execution Layer to ensure that a block's execution payload is valid.

## Interaction with the EL

The Consensus Client uses the Engine API to request the construction or validation of an Execution Payload. The CL is responsible for consensus decisions, while the EL checks transaction execution according to the Execution rules.

## References

- [Consensus Specifications](https://github.com/ethereum/consensus-specs)
- [Ethereum Proof of Stake](https://ethereum.org/en/developers/docs/consensus-mechanisms/pos/)
