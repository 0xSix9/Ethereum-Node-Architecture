# Beacon Chain

## What the Beacon Chain represents

The Beacon Chain is Ethereum's consensus-layer chain and state machine. It coordinates Proof of Stake validator participation and carries execution payloads as part of Beacon blocks.

It is not a second EVM chain with an independent application state. Its state contains consensus data such as validator records, balances used by consensus accounting, checkpoints, and other protocol-defined fields.

## Slots, epochs, and blocks

The Beacon Chain organizes time into slots and epochs. A proposer may be assigned to a slot, but a slot can pass without a block. Validators also receive attestation duties, and their messages contribute to fork choice and finality.

The number of slots per epoch and slot timing are configuration parameters defined in the consensus specification. Avoid hard-coding them into a generic explanation without identifying the network and fork configuration.

## Beacon block

A Beacon block includes consensus-layer operations and an execution payload. Its signed form is propagated through the consensus P2P network. The block's consensus fields and the execution payload are validated by their respective protocol rules.

Conceptually, a Beacon block links consensus metadata and proposer information, attestations and other consensus operations, and the execution payload that contains ordered execution transactions and execution commitments. The exact block container changes across network upgrades.

## Beacon state

The Beacon state is updated through the consensus state transition. It includes validator registry data and accounting, participation information, checkpoints, and fork-dependent fields. A Beacon block root commits to a block; state roots commit to the Beacon state according to the consensus data structures.

Do not confuse the Beacon state root with the execution state root. They commit to different state machines and are authenticated through different structures.

## Relationship to the Execution Layer

The CL obtains the execution payload from the block and coordinates with the EL to validate it. For local proposals, the CL can request a payload build from the EL. This coordination happens through the Engine API, not through the consensus P2P gossip protocol.

## Sources

- [Consensus Specifications](https://github.com/ethereum/consensus-specs)
- [Ethereum Node Architecture](https://ethereum.org/en/developers/docs/nodes-and-clients/node-architecture/)
