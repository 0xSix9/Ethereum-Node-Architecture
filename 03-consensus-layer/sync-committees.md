# Sync Committees and Consensus Light Clients

## Purpose

Sync committees provide compact validator signatures that allow light clients to follow Beacon Chain headers without downloading and fully processing every Beacon block and validator attestation.

They were introduced with the Altair upgrade and are defined by the consensus specifications.

## High-level model

A sync committee is a protocol-assigned set of validators that signs relevant beacon block headers. A light client can verify a signature from the expected committee and use authenticated proofs to learn the next committee and finality information.

A client must not accept an arbitrary signature set. It verifies the relevant fork and sync-committee period; the committee public keys authenticated by the previous trusted update; the aggregate signature and participation information; the Merkle branches that connect update data to authenticated beacon roots; and finality and optimistic-update rules.

## What sync committees do not do

- They do not replace the full validator set in the consensus protocol.
- They do not themselves execute transactions.
- A sync-committee signature is not a proof that arbitrary RPC data is correct.
- They do not eliminate the need for a safe bootstrap trust anchor.

## Light-client updates

The consensus light-client protocol defines bootstrap data, updates, and validation rules. In broad terms, updates allow a light client to track the head optimistically and learn finalized checkpoints with proof material. The exact update structures and validation conditions are fork-specific.

## Why this matters to combined light clients

A consensus light client can authenticate Beacon data. To verify execution state, a higher-level client must also correctly authenticate the execution state commitment contained in the execution payload header and verify the corresponding execution proof. The consensus proof and the execution MPT proof solve different parts of the trust problem.

## Sources

- [Altair Light Client Sync Protocol](https://github.com/ethereum/consensus-specs/blob/master/specs/altair/light-client/sync-protocol.md)
- [Consensus Specifications](https://github.com/ethereum/consensus-specs)
- [Ethereum Light Clients](https://ethereum.org/en/developers/docs/nodes-and-clients/light-clients/)
