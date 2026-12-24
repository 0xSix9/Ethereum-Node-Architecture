# Beacon Chain

The Beacon Chain is Ethereum's Proof of Stake consensus chain. It manages the information required to coordinate validators, slots, epochs, votes, and consensus state.

## Slots and Epochs

- A **slot** is a protocol-defined time interval that provides an opportunity for a block to be proposed.
- An **epoch** consists of a set of slots.
- Validators are assigned specific duties for slots and epochs according to the protocol rules.

## The Role of a Beacon Block

A Beacon Block carries consensus data and can reference the Execution Payload associated with that block. In the post-Merge architecture, the consensus block and the execution payload are related but distinct concepts.

## Reference

- [Consensus Specifications](https://github.com/ethereum/consensus-specs)
