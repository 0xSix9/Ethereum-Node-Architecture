# Proof of Stake

Ethereum uses Proof of Stake to select block proposers and determine the weight of consensus votes.

## The Role of Validators

Validators participate by depositing ETH and running validator software. Their duties can include proposing blocks and submitting attestations. Incorrect behavior or failure to perform certain duties may have economic consequences under the protocol rules.

## Core Duties

- **Proposer:** Proposes a block for an assigned slot.
- **Attester:** Submits a signed vote concerning the block and checkpoints.

## Important Distinction

The Consensus Client implements the consensus rules. The Validator Client manages validator keys and signs messages associated with validator duties. These are separate software responsibilities.
