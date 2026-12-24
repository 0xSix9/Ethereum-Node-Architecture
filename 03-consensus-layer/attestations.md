# Attestations

## Purpose

An attestation is a signed validator message that contributes to Ethereum's consensus. It contains a vote about the Beacon Chain and checkpoint information used by the fork-choice and finality mechanisms.

**Prerequisites:** [Beacon Chain](beacon-chain.md), slots, epochs, validator duties, and [Gasper Fork Choice](fork-choice.md).

## What an attestation expresses

At a conceptual level, an attestation carries:

- a **slot** and committee context;
- a **beacon block root** that expresses the validator's head vote;
- a **source checkpoint** and **target checkpoint** used by Casper FFG;
- aggregation and signature data that allow many validator votes to be represented efficiently.

The exact container fields, bitfields, signing roots, and validation rules are defined by the fork-specific Consensus Specifications. Do not treat this conceptual list as a wire-format definition.

## Two distinct consensus effects

Attestations are involved in two related but different mechanisms:

1. **Fork choice:** each validator's latest applicable message contributes weight when selecting the head under LMD-GHOST.
2. **Finality:** source/target checkpoint votes contribute to supermajority links used by Casper FFG to justify and finalize checkpoints.

A vote for the head and a vote for a checkpoint are not interchangeable concepts, even though they are carried in the same attestation data structure.

## Committees and aggregation

Active validators are assigned to committees for attestation duties. Committee assignment distributes voting work across slots. Validators sign their assigned data; aggregation combines compatible signatures and participation information so the network does not need to gossip every individual signature independently.

Committee sizes, assignment rules, aggregation limits, and networking topics are protocol-version-specific. Consult the active consensus specification rather than hard-coding values in operational tooling.

## Duty flow

1. The Consensus Client tracks the Beacon Chain state and determines validator duties.
2. The Validator Client obtains the duty and the data to sign.
3. The Validator Client or configured signer signs the required object.
4. The signed attestation is returned to the Consensus Client.
5. The Consensus Client validates and publishes it through the consensus networking layer.
6. Other clients process the message for fork choice and epoch accounting.

The Validator Client should not be described as independently running the entire consensus protocol. It performs key-management and signing duties using information supplied by consensus software.

## Timing and correctness

Attestations are slot- and epoch-sensitive. A late, malformed, conflicting, or invalidly signed message may be ignored or penalized according to the relevant rules. Validator operators must ensure clock accuracy, reliable beacon-node connectivity, safe signer behavior, and protection against double-signing.

## Further reading

- [Fork Choice and Gasper](fork-choice.md)
- [Finality](finality.md)
- [Validator Operations](../04-validator-client/validator-operations.md)
- [Consensus Specifications](https://github.com/ethereum/consensus-specs)
