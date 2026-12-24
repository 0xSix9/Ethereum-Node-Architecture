# Protocol and Fork Status

> **Research snapshot: 24 December 2026.** This page separates Mainnet behavior from testnet and development-network behavior. It is a dated research aid, not a substitute for the chain configuration and client release notes used by an operator.

## Network-upgrade status

| Upgrade | Execution / consensus names | Status at this snapshot | What this repository treats as active |
|---|---|---|---|
| Fusaka | Osaka / Fulu | Active on Ethereum Mainnet since 3 December 2025 | PeerDAS and the other activated Fusaka rules are part of the Mainnet architecture. |
| Glamsterdam | Amsterdam / Gloas | Active on Sepolia since 6 October 2026 and Hoodi since 15 December 2026; not activated on Mainnet | ePBS, Gloas fork-choice changes, Block-Level Access Lists, Amsterdam-specific SNAP v2 / BAL synchronization, and associated gas/resource changes are explained as **testnet/future-fork behavior**, not current Mainnet rules. |
| Hegotá | Bogotá / Heze | Development-network testing | Treat as research/development material only. Do not assume its proposals are finalized or active on public testnets or Mainnet. |

The ethereum.org Glamsterdam roadmap page lists 26 January 2027 as the expected Mainnet date but explicitly marks it unconfirmed. The Ethereum Foundation's 1 December Hoodi reschedule announcement lists Mainnet activation as TBD. Therefore, this repository records Glamsterdam Mainnet activation as **not active; expected date unconfirmed**. Re-check official release announcements before publishing an activation date.

## What this means for this repository

### Fusaka / PeerDAS — Mainnet

PeerDAS is not a speculative future feature in this snapshot. It changes how blob data is distributed and checked by the consensus networking stack. The repository treats the Fulu data-availability sampling design as part of the current Mainnet node model.

Read:
- [PeerDAS and Data Availability](07-networking/peer-das-and-data-availability.md)
- [PeerDAS diagram](diagrams/peer-das-data-availability.md)
- [Consensus Network](07-networking/consensus-network.md)

The exact blob target, maximums, custody configuration, and client support must still be checked against the current network configuration and client releases. Do not turn one preset's values into timeless constants.

### Glamsterdam / ePBS and Block-Level Access Lists — testnets

Glamsterdam combines the Amsterdam Execution Layer fork with the Gloas Consensus Layer fork. In this snapshot, the relevant testnet deployments are live, but Mainnet has not activated the upgrade.

Read:
- [Enshrined Proposer-Builder Separation](03-consensus-layer/enshrined-proposer-builder-separation.md)
- [ePBS / Gloas diagram](diagrams/enshrined-pbs-gloas.md)
- [Block-Level Access Lists and Parallel Execution](02-execution-layer/block-access-lists-and-parallel-execution.md)
- [SNAP Protocol](02-execution-layer/snap-protocol.md) — SNAP v2 adds BAL-based state catch-up for Amsterdam.
- [Block access-list diagram](diagrams/block-access-lists-and-parallel-execution.md)

The ePBS and BAL chapters are deliberately labeled as fork-specific. Their presence in this repository does not mean current Mainnet nodes already follow Gloas or Amsterdam.

### Hegotá — development only

Hegotá is the planned upgrade after Glamsterdam. At this snapshot its work is in development-network testing. Its prospective scope includes changes that may affect account authentication and validator signatures, but proposals and schedules can change. This repository does not treat Hegotá proposals as normative Mainnet behavior.

## Source snapshots used

The following upstream repositories were checked at the stated commits. These are reproducibility anchors for this documentation snapshot, not claims that no later changes exist.

| Source | Commit | Upstream commit date |
|---|---|---|
| Consensus Specifications | [e9ff03a](https://github.com/ethereum/consensus-specs/commit/e9ff03ac36e5e4fe834503e790dad511368c69a6) | 24 December 2026 |
| Execution APIs | [074c220](https://github.com/ethereum/execution-apis/commit/074c220c6a19b89f5c75642c23a44e036c35a60c) | 15 December 2026 |
| Execution Specifications | [a7c0f8f](https://github.com/ethereum/execution-specs/commit/a7c0f8f66608c9c4d0f0a77a03abfdb3754adb58) | 23 December 2026 |
| Ethereum Network Specifications | [42ceb27](https://github.com/ethereum/network-specs/commit/42ceb27d730e562009d3a18dd0737e334623f356) | 23 December 2026 |

## Primary status references

- [Fusaka Mainnet announcement](https://blog.ethereum.org/2025/11/06/fusaka-mainnet-announcement)
- [Fusaka roadmap](https://ethereum.org/roadmap/fusaka/)
- [PeerDAS overview](https://ethereum.org/roadmap/fusaka/peerdas/)
- [Glamsterdam roadmap and status](https://ethereum.org/roadmap/glamsterdam/)
- [Glamsterdam Hoodi reschedule — Ethereum Foundation, 1 December 2026](https://blog.ethereum.org/2026/12/01/glamsterdam-hoodi-reschedule)
- [Hegotá roadmap and status](https://ethereum.org/roadmap/hegota/)
- [EIP-7594 — PeerDAS](https://eips.ethereum.org/EIPS/eip-7594)
- [EIP-7732 — Enshrined Proposer-Builder Separation](https://eips.ethereum.org/EIPS/eip-7732)
- [EIP-7928 — Block-Level Access Lists](https://eips.ethereum.org/EIPS/eip-7928)
- [EIP-8189 — SNAP v2](https://eips.ethereum.org/EIPS/eip-8189)
- [EIP-8037 — State Creation Gas Cost Increase](https://eips.ethereum.org/EIPS/eip-8037)
- [EIP-8038 — State-Access Gas Cost Update](https://eips.ethereum.org/EIPS/eip-8038)

## Updating this page

Before changing a status:
1. Verify the event on the official Ethereum roadmap and the Ethereum Foundation / client-team announcement.
2. Distinguish the date a testnet activated from the date Mainnet activates.
3. Check both EL and CL fork names and the relevant client release requirements.
4. Update the affected chapters and diagrams in the same change.
5. Update the research snapshot and source commit table.

Do not silently convert an expected date into a confirmed date.
