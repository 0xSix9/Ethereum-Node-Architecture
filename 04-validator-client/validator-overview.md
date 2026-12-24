# Validator Client Overview

## What a Validator Client does

A Validator Client (VC) manages validator signing duties. It works with a Consensus Client (often called a beacon node) to obtain duties and signing data, then produces signatures using local keys or a configured remote signer.

A VC is not the Consensus Layer itself. The Consensus Client maintains the Beacon Chain state, processes consensus messages, and runs fork choice; the VC performs validator-specific signing and key-management operations.

## Main responsibilities

- load or access validator signing keys;
- maintain or integrate with slashing-protection state;
- obtain proposal, attestation, and other assigned duties;
- verify signing requests and relevant context;
- request signatures from a local key store or remote signer;
- return signed objects to the Consensus Client for publication;
- track validator status and expose operational information.

Exact boundaries between VC and beacon-node processes vary by client implementation. Follow the chosen client's security model and API documentation.

## Signing is an authority boundary

A validator signature authorizes a protocol action. The signing path must validate the object type, fork/domain context, validator identity, and relevant duty data before allowing a key to sign.

The signing domain separates signatures intended for different protocol purposes. Implementations derive signing roots and domains according to the active consensus specification. A remote signer must not be treated as a generic cryptographic oracle that signs arbitrary caller-supplied bytes.

## Slashing protection

Consensus rules define slashable validator behavior. Operationally, a validator deployment must prevent unsafe duplicate signing across restarts, failover, migrations, and remote-signer replicas.

Slashing protection records prior signing decisions and helps reject conflicting requests. Its exact schema and export/import process are implementation-specific. Treat the database and its backups as critical security state, not as disposable cache.

## Key separation

Validator signing keys are high-value secrets. They should not be copied casually between machines or exposed through general-purpose APIs. A remote signer can separate key custody from the beacon node, but introduces its own authentication, availability, and trust boundaries.

## Non-validator nodes

A node that only follows the chain and serves data does not need a Validator Client or active validator keys.

## Sources

- [Consensus Specifications](https://github.com/ethereum/consensus-specs)
- [Ethereum Proof of Stake](https://ethereum.org/en/developers/docs/consensus-mechanisms/pos/)
