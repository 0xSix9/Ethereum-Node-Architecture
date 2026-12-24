# Proof of Stake

## Basic model

Ethereum Proof of Stake uses validators to propose blocks and attest to the chain. A validator's effective balance influences its consensus weight and reward/penalty accounting. Validators participate by signing protocol-defined messages with validator keys.

Proof of Stake is not simply token voting at arbitrary times. Duties, messages, signature domains, fork choice, checkpoint accounting, and penalties are protocol-defined.

## Validator keys and credentials

A validator uses signing keys for consensus duties. Withdrawal credentials determine how withdrawals are authorized and where funds can be withdrawn under the applicable protocol rules. These purposes are distinct and should not be conflated.

Validator signing keys must be protected separately from ordinary wallet keys. Use audited tooling, secure backups, and a signing setup that prevents duplicate or conflicting signatures.

## Duties

A validator may have duties such as proposing a Beacon block when selected, attesting to the chain, participating in sync committee duties when assigned, and participating in fork-specific duties introduced by protocol upgrades.

Duties are assigned according to consensus state and active fork rules. The Validator Client coordinates signing; the Consensus Client implements the consensus state machine and provides duty data.

## Rewards and penalties

Validators can receive rewards for timely and correct participation. They can incur penalties for inactivity or other protocol-defined failures. The exact reward and penalty formulas depend on effective balance, participation, protocol constants, and the active fork.

Do not treat staking rewards as fixed interest or as a guaranteed yield. Validator economics are protocol accounting, not a promise of investment return.

## Slashing

Slashing is a severe penalty for specific slashable offenses, including defined forms of conflicting proposals or attestations. The exact offenses are precisely specified; casual language such as "double-signing anything" is too broad.

Operationally, validator operators must prevent two independent signing instances from producing conflicting messages for the same validator key. Backups should preserve safe signer state, and failover procedures must not create concurrent active signers.

## Activation, exit, and withdrawal

The validator lifecycle includes deposit/registration, activation eligibility and queueing, active duties, exit, and eventual withdrawal under protocol rules. These are distinct states and may be affected by churn limits and fork-specific changes.

## Sources

- [Consensus Specifications](https://github.com/ethereum/consensus-specs)
- [Ethereum Proof of Stake](https://ethereum.org/en/developers/docs/consensus-mechanisms/pos/)
- [Validator Lifecycle](../04-validator-client/validator-lifecycle.md)
