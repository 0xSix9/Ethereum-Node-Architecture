# Consensus Layer Overview

## Responsibility

The Consensus Layer (CL) implements Ethereum's Proof of Stake consensus protocol. It processes Beacon Chain blocks and validator messages, maintains consensus state, selects the current chain head, tracks justified and finalized checkpoints, and coordinates execution with the EL.

A Consensus Client does not execute EVM transactions as its primary responsibility. It asks the Execution Client to validate execution payloads and build payloads through the Engine API.

## Core concepts

- **Slot:** a time unit in which a proposer may be assigned to publish a Beacon block.
- **Epoch:** a protocol-defined group of slots used for validator duties and checkpoint accounting.
- **Validator:** a participant whose effective stake contributes to consensus and who signs protocol messages.
- **Attestation:** a signed vote containing head and checkpoint information.
- **Fork choice:** selects the current head among competing branches.
- **Finality:** finalizes checkpoints when Casper FFG conditions are met.

Exact timing constants, state fields, duties, and transition rules are specified by the active fork's Consensus Specifications.

## Consensus client responsibilities

A CL typically synchronizes Beacon Chain blocks and state; maintains connections to consensus peers; validates consensus-layer message structure and signatures; maintains validator duties and committee assignments; processes attestations and other consensus operations; runs fork choice and updates justified/finalized checkpoints; exchanges execution payloads and fork-choice updates with the EL; and exposes the Beacon API.

## Consensus and execution validity

A Beacon block has consensus-layer validity conditions. Its execution payload also has execution-layer validity conditions. The CL coordinates with the EL to determine whether the payload is valid. A block signature is not a substitute for execution validation.

## Protocol and implementation boundary

Consensus Specifications define the normative transition, fork-choice, and networking requirements. Lighthouse, Prysm, Teku, Nimbus, and Lodestar may organize code, databases, APIs, and operational features differently while implementing the same protocol rules.

## Continue

- [Beacon Chain](beacon-chain.md)
- [Attestations](attestations.md)
- [Fork Choice and Gasper](fork-choice.md)
- [Finality](finality.md)
- [Consensus P2P Network](../07-networking/consensus-network.md)

## Sources

- [Consensus Specifications](https://github.com/ethereum/consensus-specs)
- [Ethereum Proof of Stake](https://ethereum.org/en/developers/docs/consensus-mechanisms/pos/)
