# Proposer-Builder Separation (PBS) and MEV-Boost

## Why separate proposing from building?

A proposer is the validator selected by the consensus protocol to publish a Beacon block. A builder specializes in selecting and ordering transactions to construct an execution payload. Separating these roles can create a competitive block-building market instead of requiring every validator operator to run sophisticated transaction-ordering infrastructure.

This document focuses on the external builder ecosystem and MEV-Boost. It does not describe an enshrined, protocol-level PBS design as though it were already the only way Ethereum works.

## Roles

| Role | Responsibility |
|---|---|
| Proposer / validator | Holds the consensus duty and signs the Beacon block proposal |
| Builder | Selects and orders transactions and constructs an execution payload |
| Relay | Receives builder submissions, performs checks, and mediates bids/payload delivery |
| MEV-Boost | Local middleware that queries configured relays and presents a selected bid to the proposer |
| Consensus Client | Coordinates the proposer workflow and publishes the resulting Beacon block |
| Execution Client | Validates the execution payload according to execution rules |

MEV-Boost is middleware run by a validator operator. It is not itself a consensus client or an execution client, and use of it is not required by the base consensus protocol.

## Simplified builder workflow

1. The validator registers relevant information with the builder marketplace through MEV-Boost and relays.
2. Builders receive transactions or order flow and construct candidate execution payloads.
3. Builders submit bids and payload data to relays.
4. MEV-Boost queries relays for a candidate execution payload header and selects among returned bids according to its configured policy.
5. The proposer signs a **blinded Beacon block** containing the execution payload header rather than the full payload body.
6. The signed blinded block is submitted through MEV-Boost to the selected relay.
7. The relay returns the full execution payload, allowing the client to reconstruct the signed full Beacon block and publish it.

Exact APIs, registration fields, timeouts, relay checks, and fork-dependent payload fields are versioned. Consult the Builder API specification and the current MEV-Boost implementation documentation.

## Why the blinded block matters

The proposer can commit to the selected payload header without first receiving the full transaction body. This enables the builder to keep its full payload private until the proposer has signed the commitment. It also creates an availability and trust boundary: the proposer depends on the relay to return the full payload after the signed blinded block is submitted.

The final Beacon block and execution payload must still pass consensus and execution validation. A relay's checks do not replace validation by Ethereum clients.

## Security and decentralization trade-offs

External builder infrastructure can improve access to sophisticated block construction, but it introduces additional dependencies:
- relay availability and censorship policy;
- builder concentration and order-flow concentration;
- payload withholding or delivery failure;
- proposer privacy and information leakage;
- relay validation and monitoring assumptions;
- operational failure close to the proposal deadline.

Operators should understand the configured relays, fallback behavior, client support, and risks before enabling external building.

## Enshrined PBS versus MEV-Boost

Do not use these terms interchangeably:
- **MEV-Boost** is an external middleware implementation used in today's proposer-builder ecosystem.
- **Enshrined PBS** refers to protocol-level designs that would place more of the proposer/builder separation rules directly in Ethereum's consensus protocol.

Research proposals and future upgrades can change this area. Check current specifications and roadmap material before making claims about protocol status.

## Sources

- [Flashbots MEV-Boost](https://github.com/flashbots/mev-boost)
- [Flashbots MEV-Boost documentation](https://docs.flashbots.net/flashbots-mev-boost/introduction)
- [Flashbots Builder API / Relay documentation](https://github.com/flashbots/flashbots-docs)
- [Consensus Specifications](https://github.com/ethereum/consensus-specs)
