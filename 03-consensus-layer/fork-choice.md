# Fork Choice and Gasper

## Why fork choice exists

During network delays, two or more valid Beacon blocks can compete as possible heads. A consensus client needs a deterministic rule for selecting which branch to build on and which head to expose.

Ethereum's Proof of Stake design is commonly called **Gasper**, combining LMD-GHOST fork choice with Casper FFG finality. They are related but distinct mechanisms.

## 1. LMD-GHOST: selecting the head

LMD-GHOST means **Latest Message Driven — Greediest Heaviest Observed SubTree**.

At a high level:
1. Validators send attestations that include a vote for a Beacon block root.
2. Fork choice considers each validator's latest applicable message, rather than counting every historical vote from that validator.
3. The algorithm starts from a justified checkpoint and repeatedly follows the child subtree with the greatest validator-balance weight.
4. The selected path determines the current head.

This is a simplified explanation. The fork-choice specification includes details such as equivocating validators, proposer boost, timing, attestation validity, and state-dependent constraints. Do not implement a fork-choice algorithm from this summary.

## 2. Casper FFG: finalizing checkpoints

Casper FFG uses source and target checkpoint votes. A checkpoint can become justified when the protocol's supermajority-link conditions are met. A later qualifying link can finalize an earlier justified checkpoint.

See [Finality](finality.md) for the justification/finalization model and why a canonical head is not automatically finalized.

## 3. How the mechanisms interact

- LMD-GHOST chooses the head of the current Beacon Chain fork.
- Casper FFG advances justified and finalized checkpoints.
- The justified checkpoint provides an anchor for fork choice.
- Validator attestations contribute to both mechanisms through their head and checkpoint data.

A reorganization of a non-finalized head is possible. Conflicting finalized checkpoints would represent a severe consensus safety failure, not an ordinary head reorganization.

## 4. Proposer boost and timing

A simplified "choose the branch with the most votes" model omits timing attacks and late-block behavior. The fork-choice specification includes proposer boost to reduce the influence of certain timing imbalances. Its exact calculation and applicability must be read from the active fork's specification.

## Diagram

```mermaid
flowchart TB
  A[Latest validator messages] --> B[LMD-GHOST]
  B --> C[Select current Beacon Chain head]
  A --> D[Source and target checkpoint votes]
  D --> E[Casper FFG]
  E --> F[Update justified and finalized checkpoints]
  F --> B
```

## What this does not mean

- The EL does not run LMD-GHOST to choose the Beacon head.
- EVM execution validity is not determined by validator stake weight.
- A transaction included in a head block is not necessarily finalized.
- "Two-thirds of validators" is shorthand; the protocol evaluates effective balances and exact voting conditions.

## Primary sources

- [Ethereum Gasper overview](https://ethereum.org/en/developers/docs/consensus-mechanisms/pos/gasper/)
- [Consensus Specifications — Fork Choice](https://github.com/ethereum/consensus-specs/tree/master/specs/phase0/fork-choice)
- [Consensus Specifications](https://github.com/ethereum/consensus-specs)
