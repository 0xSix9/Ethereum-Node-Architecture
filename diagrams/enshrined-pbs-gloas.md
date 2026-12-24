# Enshrined PBS — Gloas Bid, Reveal, and Payload Attestation

This is a conceptual sequence for the Gloas fork. Exact messages, deadlines, signature domains, and fork-choice transitions must be read from the fork-specific specifications.

## Bid and reveal path

~~~mermaid
sequenceDiagram
  participant B as Builder
  participant CL as Proposer Consensus Client
  participant VC as Validator Client
  participant NET as Consensus P2P
  participant PTC as Payload Timeliness Committee
  participant EL as Execution Client

  B->>NET: Signed execution payload bid
  NET-->>CL: Candidate bids
  CL->>CL: Select bid (or self-build)
  CL->>VC: Beacon block signing request
  VC-->>CL: Signed Beacon block
  CL->>NET: Beacon block containing signed bid
  B->>NET: Signed execution payload envelope
  B->>NET: Data column sidecars
  NET-->>PTC: Envelope and data observations
  PTC->>PTC: Check matching payload, timeliness, availability
  PTC->>NET: Payload attestation messages
  NET-->>CL: Aggregated payload attestations
  CL->>EL: Fork-specific execution payload validation
  EL-->>CL: Execution validity status
  CL->>CL: Track payload status in Gloas fork choice
  Note over CL: Parent-payload consensus effects are processed<br/>at the child-block transition under Gloas rules
~~~

## Architectural boundaries

~~~mermaid
flowchart TB
  subgraph CONS["Consensus protocol (Gloas)"]
    BID["Signed execution payload bid"]
    BLOCK["Beacon block proposal"]
    ENV["Execution payload envelope"]
    PTC["Payload Timeliness Committee"]
    PA["Payload attestations"]
    FC["Fork choice + payload status"]
    STATE["Parent-payload processing<br/>and builder payment effects"]
    BID --> BLOCK
    BLOCK --> ENV
    ENV --> PTC
    PTC --> PA
    PA --> FC
    FC --> STATE
  end
  ENV --> EL["Execution Client"]
  EL --> VALID["Execution validity result"]
  VALID --> FC
  DA["PeerDAS data-column network"] --> PTC
~~~

## What the diagram does not imply

- The builder bid is not proof that its payload is already available or execution-valid.
- PTC payload attestations are not ordinary Beacon attestations.
- PTC availability observation does not replace EL execution validation.
- The Engine API is still the local EL–CL interface; the builder / envelope gossip path is consensus networking.
- This diagram describes Gloas testnet / future-fork behavior in the 24 December 2026 snapshot, not current Mainnet behavior.

## Sources

- [EIP-7732 — ePBS](https://eips.ethereum.org/EIPS/eip-7732)
- [Gloas Beacon Chain specification](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/gloas/beacon-chain.md)
- [Gloas Fork Choice specification](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/gloas/fork-choice.md)
- [Gloas P2P specification](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/gloas/p2p-interface.md)
