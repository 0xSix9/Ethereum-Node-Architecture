# Attestations

An attestation is a signed validator message that communicates a vote about the chain and its checkpoints.

## Why Are Attestations Important?

Validator votes contribute to fork choice and finality calculations. The weight of these votes is related to the stake associated with the validators.

## Conceptual Components

An attestation contains data about a slot, committee, a vote for the head, and checkpoint votes. Its exact structure is defined in the Consensus Specifications.

## High-Level Flow

The Validator Client receives a duty from the Consensus Client, signs the required data, and returns the signed message to the Consensus Client for publication.

## Reference

- [Ethereum Consensus Specifications](https://github.com/ethereum/consensus-specs)
