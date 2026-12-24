# Validator Lifecycle

## Overview

A validator passes through several protocol-defined states. A deposit does not mean the validator immediately begins proposing and attesting, and an exit request does not mean funds become withdrawable instantly.

## Conceptual phases

1. **Key generation:** validator signing and withdrawal-related credentials are prepared using approved tooling. They serve different purposes and should not be conflated.
2. **Deposit and recognition:** the deposit process makes the validator eligible for inclusion in the consensus validator registry under protocol rules.
3. **Activation eligibility and queue:** activation depends on consensus state and churn limits; it is not an immediate guarantee.
4. **Active participation:** the validator performs assigned duties such as attestations and, when selected, block proposals.
5. **Exit:** the validator initiates or is forced through an exit path, subject to queue and protocol conditions.
6. **Withdrawal eligibility and processing:** funds become withdrawable according to the applicable withdrawal rules and credentials.

## Slashing and forced exits

Certain protocol-defined offenses can result in slashing and forced exit. The exact slashable conditions are specified in the consensus transition rules. Operators must prevent concurrent validator instances from signing conflicting data.

## Key custody

- Keep signing and withdrawal credentials distinct.
- Use secure key-generation and backup procedures.
- Restrict access to signer interfaces.
- Test recovery and failover without activating the same validator key in two independent signers.
- Do not store unencrypted validator secrets in source repositories or ordinary cloud storage.

## Fork-dependent details

Validator lifecycle fields, deposit processing, balance rules, churn limits, and withdrawal behavior can change across forks. Use the active Consensus Specifications and client release documentation for exact current procedures.

## Sources

- [Consensus Specifications](https://github.com/ethereum/consensus-specs)
- [Ethereum Proof of Stake](https://ethereum.org/en/developers/docs/consensus-mechanisms/pos/)
