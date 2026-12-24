# Consensus Layer Overview

## Responsibility

The Consensus Layer (CL) implements Ethereum's Proof of Stake consensus protocol. It processes Beacon Chain blocks and validator messages, maintains consensus state, selects the current chain head, tracks justified and finalized checkpoints, and coordinates execution with the EL.

A Consensus Client does not execute EVM transactions as its primary responsibility. It coordinates execution-payload construction and validation with the Execution Client through the Engine API.

## Core concepts

- **Slot:** a time unit in which a proposer may be assigned to publish a Beacon block.
- **Epoch:** a protocol-defined group of slots used for validator duties and checkpoint accounting.
- **Validator:** a participant whose effective stake contributes to consensus and who signs protocol messages.
- **Attestation:** a signed vote containing head and checkpoint information.
- **Fork choice:** selects the current head among competing branches.
- **Finality:** finalizes checkpoints when Casper FFG conditions are met.
- **Data availability:** determines whether required blob data can be obtained; since Fusaka, PeerDAS provides sampling and column custody.
- **Payload Timeliness Committee:** a Gloas-specific committee that observes execution-payload reveal timing and associated data availability.

Exact timing constants, state fields, duties, and transition rules are specified by the active fork's Consensus Specifications.

## Consensus client responsibilities

A CL typically synchronizes Beacon Chain blocks and state; maintains connections to consensus peers; validates consensus-layer message structure and signatures; maintains validator duties and committee assignments; processes attestations and other consensus operations; runs fork choice and updates justified/finalized checkpoints; exchanges execution payloads and fork-choice updates with the EL; processes PeerDAS data-availability information; and exposes the Beacon API.

## Consensus and execution validity

A Beacon block has consensus-layer validity conditions. Its execution payload also has execution-layer validity conditions. The CL coordinates with the EL to determine payload validity. A block signature is not a substitute for execution validation.

Data availability is a further, distinct question. A valid commitment and a valid sample do not mean a node has received every data byte; PeerDAS defines the sampling, custody, and reconstruction model.

## Fork-aware block and payload model

The block container and payload workflow change across upgrades:

- In the post-Merge model used by current Mainnet in this repository snapshot, the Beacon block contains the execution payload.
- In the Gloas ePBS model, the Beacon block contains a signed execution payload bid and the corresponding envelope is revealed later. The PTC provides payload-timeliness and data-availability observations, and Gloas fork choice tracks payload status.

Gloas is live on Sepolia and Hoodi but not Mainnet in the 24 December 2026 snapshot. Read [Enshrined PBS](enshrined-proposer-builder-separation.md) and [Protocol and Fork Status](../protocol-status.md) before applying Gloas behavior to a Mainnet node.

## Protocol and implementation boundary

Consensus Specifications define the normative transition, fork-choice, and networking requirements. Lighthouse, Prysm, Teku, Nimbus, and Lodestar may organize code, databases, APIs, and operational features differently while implementing the same protocol rules.

## Continue

- [Beacon Chain](beacon-chain.md)
- [Attestations](attestations.md)
- [Fork Choice and Gasper](fork-choice.md)
- [Finality](finality.md)
- [Block Proposal](block-proposal.md)
- [Enshrined PBS](enshrined-proposer-builder-separation.md)
- [Consensus P2P Network](../07-networking/consensus-network.md)
- [PeerDAS and Data Availability](../07-networking/peer-das-and-data-availability.md)

## Sources

- [Consensus Specifications](https://github.com/ethereum/consensus-specs)
- [Ethereum Proof of Stake](https://ethereum.org/en/developers/docs/consensus-mechanisms/pos/)
- [EIP-7732 — ePBS](https://eips.ethereum.org/EIPS/eip-7732)
- [EIP-7594 — PeerDAS](https://eips.ethereum.org/EIPS/eip-7594)
- [Protocol and Fork Status](../protocol-status.md)
