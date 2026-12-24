# Validator Client Overview

## What a Validator Client does

A Validator Client (VC) manages validator signing duties. It works with a Consensus Client (often called a beacon node) to obtain duties and signing data, then produces signatures using local keys or a configured remote signer.

A VC is not the Consensus Layer itself. The Consensus Client maintains the Beacon Chain state, processes consensus messages, and runs fork choice; the VC performs validator-specific signing and key-management operations.

## Main responsibilities

- load or access validator signing keys;
- obtain proposal, attestation, and other assigned duties;
- verify signing requests and relevant context;
- request signatures from a local key store or remote signer;
- return signed objects to the Consensus Client for publication;
- track validator status and expose operational information.

Exact boundaries between VC and beacon-node processes vary by client implementation. Follow the chosen client's security model and API documentation.

## Key separation

Validator signing keys are high-value secrets. They should not be copied casually between machines or exposed through general-purpose APIs. A remote signer can separate key custody from the beacon node, but introduces its own authentication, availability, and trust boundaries.

## Non-validator nodes

A node that only follows the chain and serves data does not need a Validator Client or active validator keys.

## Sources

- [Consensus Specifications](https://github.com/ethereum/consensus-specs)
- [Ethereum Proof of Stake](https://ethereum.org/en/developers/docs/consensus-mechanisms/pos/)
