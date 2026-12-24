# Finality in Ethereum

## 1. Three states that must not be confused

- **Included:** a transaction appears in an execution payload contained in a Beacon block.
- **Canonical head:** the current fork-choice algorithm selects the containing Beacon block as the chain head.
- **Finalized:** a checkpoint has reached the finality conditions defined by Ethereum's Proof of Stake protocol.

Inclusion is not finality. A block can be included and later become non-canonical during a reorganization. A canonical block can still be non-finalized.

## 2. Checkpoints and epochs

Casper FFG operates on epoch checkpoints rather than treating every individual block as finalized immediately. A checkpoint identifies the Beacon block at an epoch boundary. Attestations contain source and target checkpoint votes.

A **supermajority link** represents sufficient validator balance voting for a source-to-target checkpoint relationship. The protocol uses these links to update justified and finalized checkpoints.

## 3. Justification and finalization

At a high level:

1. A checkpoint becomes **justified** when the protocol's supermajority-vote conditions are satisfied.
2. A subsequent qualifying supermajority link from a justified checkpoint can cause an earlier checkpoint to become **finalized**.
3. The exact conditions, epoch relationships, boundary cases, and state updates are defined in the fork-specific consensus transition functions.

This intentionally avoids reducing FFG to the misleading statement that "two-thirds of validators vote for a block and it is instantly final." The votes are weighted by effective balance and evaluated over checkpoint relationships according to the specification.

## 4. Relationship to LMD-GHOST

Ethereum's consensus design is often summarized as **Gasper**, combining:

- **LMD-GHOST:** the fork-choice rule used to select the head from competing branches using validators' latest messages.
- **Casper FFG:** the finality gadget that justifies and finalizes checkpoints using supermajority links.

Fork choice answers, "Which block should be the head now?" Finality answers, "Which checkpoint has become finalized under the protocol rules?" They interact through the consensus state but solve different problems.

See [Fork Choice and Gasper](fork-choice.md) for the head-selection mechanism.

## 5. Safety and liveness intuition

Under the protocol's assumptions, conflicting finalized checkpoints should not occur without a severe consensus safety failure and slashable validator behavior. If enough stake is offline or fails to participate, finality can be delayed. The inactivity leak mechanism is designed to help the chain recover finality under prolonged non-participation, with penalties affecting inactive validators.

The simplified intuition is not a substitute for the formal accountable-safety and liveness conditions in the consensus specifications.

## 6. Why finality matters to applications

Applications may choose different confirmation policies depending on risk. A wallet, exchange, bridge, or smart-contract system should distinguish a merely included transaction from one in a canonical block and one covered by finalized consensus. A reorganization can invalidate assumptions based only on recent inclusion.

## Sources

- [Ethereum Gasper Documentation](https://ethereum.org/en/developers/docs/consensus-mechanisms/pos/gasper/)
- [Consensus Specifications — Phase 0](https://github.com/ethereum/consensus-specs/tree/master/specs/phase0)
- [Consensus Specifications — Fork Choice](https://github.com/ethereum/consensus-specs/tree/master/specs/phase0/fork-choice.md)
