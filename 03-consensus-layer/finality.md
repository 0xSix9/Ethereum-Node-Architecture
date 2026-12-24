# Finality

In Ethereum, finality refers to a state in which a checkpoint has been finalized under the Proof of Stake consensus rules.

## Inclusion, Canonical Head, and Finality

- **Inclusion:** A transaction has been included in a block.
- **Canonical head:** The block is currently part of the chain selected by fork choice.
- **Finalized:** The relevant checkpoint has been finalized according to the consensus rules.

A transaction being included in a block does not, by itself, mean that it is finalized.

## Casper FFG

Ethereum's finality mechanism relies on validator votes for checkpoints. To understand it in detail, study source checkpoints, target checkpoints, supermajority links, and epochs.

## Reference

- [Consensus Specifications](https://github.com/ethereum/consensus-specs)
