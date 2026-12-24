# Enshrined Proposer-Builder Separation (ePBS)

## Purpose and fork scope

Enshrined Proposer-Builder Separation (ePBS) moves the proposer/builder commitment and reveal workflow into Ethereum's consensus protocol. It changes how a Beacon block commits to an execution payload and how the network observes whether that payload is revealed on time and its data is available.

**Fork scope:** ePBS is specified by EIP-7732 and the Gloas Consensus Layer fork, which is part of Glamsterdam. At this repository's 24 December 2026 snapshot, Gloas is active on Sepolia and Hoodi but not Mainnet. Read [Protocol and Fork Status](../protocol-status.md) before assuming these rules apply to a production Mainnet node.

This chapter explains the protocol design in the current Gloas specification snapshot. It is not an implementation guide for a particular consensus client or builder.

**Prerequisites:** [Beacon Chain](beacon-chain.md), [Block Proposal](block-proposal.md), [Attestations](attestations.md), [Fork Choice](fork-choice.md), [PeerDAS](../07-networking/peer-das-and-data-availability.md), and [Engine API](../05-client-communication/engine-api.md).

## 1. Why separate proposing from building?

The proposer is selected by Proof of Stake to publish a Beacon block. Building a competitive execution payload requires transaction selection, ordering, state execution, and often specialized MEV infrastructure. These are different responsibilities with different operational costs.

The external builder ecosystem developed around proposer-builder separation using middleware such as MEV-Boost and relays. ePBS changes the protocol boundary: the proposer can commit to a builder's bid within the Beacon block, and the builder reveals the corresponding execution payload under consensus-defined rules.

The objective is not to make builders inherently trusted. It is to put the bid, reveal, timeliness, availability, and payment rules into the consensus protocol instead of relying entirely on an off-protocol relay contract and operator convention.

## 2. The central objects

The Gloas specification introduces or changes several consensus objects:

| Object | Purpose |
|---|---|
| Builder | A protocol-registered entity that can submit execution payload bids and reveal payloads |
| Execution payload bid | A commitment that identifies the proposed execution payload and the value offered to the Beacon proposer |
| Signed execution payload bid | The builder-authenticated bid included in the Beacon block body |
| Execution payload envelope | The later-revealed execution payload associated with the Beacon block and its bid |
| Payload Timeliness Committee (PTC) | A committee assigned to assess whether the payload reveal and associated data availability meet the slot's timing requirements |
| Payload attestation | An aggregated statement about payload timeliness / availability, distinct from an ordinary Beacon attestation |
| Builder pending payment | Consensus-accounted payment obligation associated with the accepted bid, settled under the fork's rules |

The bid is not the execution payload. It is a signed commitment to a specific payload identity and payment terms. The envelope is the later reveal. The exact SSZ containers, signatures, domains, fields, and validation rules are defined in the fork-specific consensus specification.

## 3. High-level proposal and reveal lifecycle

A conceptual Gloas workflow is:

1. The Consensus Client determines the proposer duty and the relevant parent Beacon / execution context.
2. The proposer obtains candidate bids from the protocol's builder network or chooses a self-built payload.
3. The selected signed execution payload bid is included in the Beacon block body.
4. The proposer signs and publishes the Beacon block containing that bid.
5. The builder reveals the corresponding signed execution payload envelope and disseminates the associated data-column sidecars.
6. Validators assigned to the PTC observe whether the matching envelope is revealed in time and whether the required blob data is available from their view.
7. PTC members publish payload attestation messages; aggregators and proposers include valid aggregates according to the Gloas rules.
8. Fork choice accounts for the relevant payload status and timeliness / availability information.
9. When a subsequent block processes the parent payload under the Gloas state transition, execution requests and builder-payment effects are applied according to the specification.

The actual protocol has strict slot-relative deadlines, signatures, gossip validation, fork-choice state, and edge cases. This sequence is an architectural guide, not code to implement a validator.

See the [ePBS / Gloas flow diagram](../diagrams/enshrined-pbs-gloas.md).

## 4. Why the payload is revealed after the Beacon block

The proposer first commits to the builder's bid rather than embedding the complete execution payload in the Beacon block body as in the earlier model. This separates the consensus proposal from the later payload reveal.

The bid commits to important properties including the execution block hash, the execution-requests commitment, and the value offered to the proposer. The builder later reveals the payload envelope that must match the bid and the corresponding Beacon block context.

This design creates a temporal boundary. The network must determine not only whether the Beacon block is valid, but also whether the execution payload was revealed and its data became available according to the fork's timing and availability rules.

## 5. Payload Timeliness Committee (PTC)

The PTC is a protocol-assigned subset of validators with a payload-specific duty. Its messages are not interchangeable with the ordinary Beacon attestation.

At a high level, PTC members assess whether:
- the execution payload envelope corresponding to the block was observed by the relevant deadline; and
- the associated blob data was available according to their sampling / data-availability view.

Their signed payload-attestation messages are processed under Gloas-specific rules. The fork-choice implementation uses payload status and timeliness information alongside the Beacon block tree. This is why the PTC must be studied together with the Gloas fork-choice specification, not merely as another generic attestation committee.

The PTC does not replace LMD-GHOST or Casper FFG. It adds protocol information about the payload side of a block whose reveal is separated in time from the Beacon proposal.

## 6. Deferred execution-payload processing

A key Gloas design choice is that the later execution payload envelope does not create a second Beacon state for the same Beacon block. The bid commits to the execution block identity and execution-requests root. The payload's corresponding consensus effects—including the processing of execution requests and builder-payment settlement—are applied when the next Beacon block processes that parent payload, as specified by Gloas.

This avoids maintaining separate empty-payload and full-payload post-states for one Beacon block. The trade-off is that some payload-related consensus effects are applied at the child block's processing boundary.

Do not reduce this to "the CL executes Ethereum transactions." The EL remains responsible for execution validity and EVM state transition. The CL tracks the bid, envelope, availability, fork-choice status, and consensus effects defined by the fork.

## 7. Relationship to the Engine API

ePBS does not turn the Engine API into a builder-to-proposer relay API and does not replace the local EL–CL interface.

The Engine API remains the authenticated interface between an Execution Client and its paired Consensus Client. It carries execution payload validation / construction requests and fork-choice coordination. Gloas adds consensus-layer objects and networking workflows for bids, envelopes, and payload attestations. The exact Engine API payload versions and fields are fork-specific.

Use [Engine API](../05-client-communication/engine-api.md) and [Engine API Workflows](../05-client-communication/engine-api-workflows.md) for the EL–CL boundary, and the [Gloas P2P specification](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/gloas/p2p-interface.md) for the bid / envelope gossip and request-response protocol.

## 8. ePBS versus external MEV-Boost

| Topic | External PBS / MEV-Boost model | Enshrined PBS / Gloas |
|---|---|---|
| Where the separation is specified | External middleware and builder / relay APIs | Ethereum consensus protocol |
| Bid delivery | Relay marketplace and middleware | Protocol-defined builder bid objects and networking |
| Proposer commitment | Blinded Beacon block and relay workflow | Signed execution payload bid in the Beacon block |
| Payload reveal | Relay returns the payload after signed blinded block | Builder publishes a signed execution payload envelope |
| Timeliness / availability | Middleware and operator / client policies, plus base protocol checks | PTC and Gloas protocol rules |
| Payments | Builder / relay market arrangements | Protocol-accounted builder payment rules |
| Trust surface | Builder, relay, middleware, and operator configuration | Builder registration / collateral, network delivery, PTC, fork choice, and client correctness |

The table compares architecture at a high level. It does not claim that every external builder arrangement is identical or that ePBS eliminates all off-protocol infrastructure.

The older [Proposer-Builder Separation (PBS) and MEV-Boost](proposer-builder-separation.md) chapter remains useful for the external builder ecosystem. Read both chapters; do not use "MEV-Boost" and "ePBS" as synonyms.

## 9. Security and failure analysis

### Builder withholding

A builder can fail to reveal the committed envelope or reveal it too late. The protocol's payload-status and PTC rules determine how this affects availability, fork choice, and subsequent processing. A bid is not proof that the builder has already delivered the payload.

### Payload mismatch

The revealed envelope must match the committed bid and the relevant Beacon block context. Signature validity alone is not enough if the envelope's fields, block hash, execution requests, or parent relationship do not match.

### Data availability failure

The execution payload may be revealed while associated blob data is unavailable to some observers. ePBS and PeerDAS therefore interact: payload timeliness and data availability are related but distinct checks.

### Builder concentration and censorship

Protocol enshrinement does not guarantee a diverse builder market. Builder concentration, transaction censorship, order-flow concentration, and proposer preferences remain economic and network risks.

### PTC and network-view assumptions

PTC messages depend on correct committee selection, signatures, timing, gossip validation, and data-availability observation. An implementation bug, correlated network isolation, or faulty peer view can affect the evidence consumed by fork choice.

### Client diversity and fork compatibility

EL and CL clients must implement compatible fork rules and Engine API versions. An ePBS upgrade increases the importance of testing consensus-side bid / envelope processing, PTC timing, and EL payload validation together.

## 10. What to inspect in a real implementation

For a pinned Gloas-capable consensus client, trace:
1. builder bid gossip validation and pool management;
2. proposer bid selection and self-build behavior;
3. signed Beacon block construction;
4. execution payload envelope gossip and request-response recovery;
5. PTC committee calculation, signature checks, and payload-attestation aggregation;
6. fork-choice payload-status transitions and reorg handling;
7. deferred parent-payload processing and builder-payment settlement;
8. Engine API calls and EL validation status handling.

Record the exact client release or commit and compare each behavior with the matching Gloas specification. Do not infer implementation behavior from this conceptual page.

## Summary

ePBS changes the Beacon block from carrying the complete execution payload at proposal time to carrying a signed builder bid that commits to a payload revealed later. The PTC contributes protocol-defined evidence about timely reveal and data availability; Gloas fork choice tracks payload status; and the consensus state transition processes parent-payload effects under fork-specific rules. The EL still executes and validates execution payloads. At this snapshot, this is a testnet / future-Mainnet architecture, not an active Mainnet rule.

## Check your understanding

1. Why is a signed execution payload bid not equivalent to a validated execution payload?
2. Which questions does the PTC answer that an ordinary Beacon attestation does not?
3. Why does payload-envelope processing interact with PeerDAS?
4. Which responsibilities remain with the EL after ePBS?
5. What new failure modes appear when the bid and payload reveal occur at different times?

## Primary sources

- [EIP-7732 — Enshrined Proposer-Builder Separation](https://eips.ethereum.org/EIPS/eip-7732)
- [Consensus Specifications — Gloas Beacon Chain, pinned commit](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/gloas/beacon-chain.md)
- [Consensus Specifications — Gloas Fork Choice, pinned commit](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/gloas/fork-choice.md)
- [Consensus Specifications — Gloas P2P Interface, pinned commit](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/gloas/p2p-interface.md)
- [Glamsterdam Hoodi testnet reschedule — Ethereum Foundation](https://blog.ethereum.org/2026/12/01/glamsterdam-hoodi-reschedule)
