# Official and Primary Resources

Use the source that is authoritative for the claim being made. A client README is useful for implementation and operations; it does not replace a protocol specification. For fork-sensitive claims, prefer the fork-specific document and pin the inspected commit.

## Ethereum architecture and developer documentation

- [Nodes and Clients](https://ethereum.org/en/developers/docs/nodes-and-clients/)
- [Node Architecture](https://ethereum.org/en/developers/docs/nodes-and-clients/node-architecture/)
- [Light Clients](https://ethereum.org/en/developers/docs/nodes-and-clients/light-clients/)
- [EVM](https://ethereum.org/en/developers/docs/evm/)
- [Patricia Merkle Trie](https://ethereum.org/en/developers/docs/data-structures-and-encoding/patricia-merkle-trie/)
- [Proof of Stake](https://ethereum.org/en/developers/docs/consensus-mechanisms/pos/)
- [Gasper](https://ethereum.org/en/developers/docs/consensus-mechanisms/pos/gasper/)

## Protocol status and roadmaps

- [Fusaka roadmap](https://ethereum.org/roadmap/fusaka/)
- [PeerDAS roadmap](https://ethereum.org/roadmap/fusaka/peerdas/)
- [Glamsterdam roadmap and status](https://ethereum.org/roadmap/glamsterdam/)
- [Hegotá roadmap and status](https://ethereum.org/roadmap/hegota/)
- [Ethereum Foundation protocol announcements](https://blog.ethereum.org/category/protocol/)
- [Repository fork-status snapshot](../protocol-status.md)

## Protocol specifications

- [Execution Specifications](https://github.com/ethereum/execution-specs)
- [Consensus Specifications](https://github.com/ethereum/consensus-specs)
- [Execution APIs](https://github.com/ethereum/execution-apis)
- [Beacon APIs](https://github.com/ethereum/beacon-APIs)
- [Ethereum P2P Network Specifications](https://github.com/ethereum/network-specs)
- [Ethereum devp2p](https://github.com/ethereum/devp2p)
- [Ethereum Yellow Paper](https://ethereum.github.io/yellowpaper/paper.pdf)
- [Ethereum EIPs](https://eips.ethereum.org/)

## Fork-specific specifications used in this repository snapshot

### Fulu / PeerDAS

- [EIP-7594 — PeerDAS](https://eips.ethereum.org/EIPS/eip-7594)
- [Fulu data-availability sampling core, pinned consensus-specs commit](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/fulu/das-core.md)
- [Fulu P2P interface, pinned consensus-specs commit](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/fulu/p2p-interface.md)

### Gloas / ePBS

- [EIP-7732 — Enshrined Proposer-Builder Separation](https://eips.ethereum.org/EIPS/eip-7732)
- [Gloas Beacon Chain specification, pinned consensus-specs commit](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/gloas/beacon-chain.md)
- [Gloas Fork Choice specification, pinned consensus-specs commit](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/gloas/fork-choice.md)
- [Gloas P2P interface, pinned consensus-specs commit](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/gloas/p2p-interface.md)

### Amsterdam / BAL and state pricing

- [EIP-7928 — Block-Level Access Lists](https://eips.ethereum.org/EIPS/eip-7928)
- [EIP-8189 — SNAP v2](https://eips.ethereum.org/EIPS/eip-8189)
- [EIP-8037 — State Creation Gas Cost Increase](https://eips.ethereum.org/EIPS/eip-8037)
- [EIP-8038 — State-Access Gas Cost Update](https://eips.ethereum.org/EIPS/eip-8038)
- [Amsterdam Engine API specification, pinned execution-apis commit](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/amsterdam.md)

## Execution clients

| Client | Repository |
|---|---|
| Geth | [ethereum/go-ethereum](https://github.com/ethereum/go-ethereum) |
| Reth | [paradigmxyz/reth](https://github.com/paradigmxyz/reth) |
| Nethermind | [NethermindEth/nethermind](https://github.com/NethermindEth/nethermind) |
| Besu | [hyperledger/besu](https://github.com/hyperledger/besu) |
| Erigon | [erigontech/erigon](https://github.com/erigontech/erigon) |

## Consensus clients

| Client | Repository |
|---|---|
| Lighthouse | [sigp/lighthouse](https://github.com/sigp/lighthouse) |
| Prysm | [OffchainLabs/prysm](https://github.com/OffchainLabs/prysm) |
| Teku | [Consensys/teku](https://github.com/Consensys/teku) |
| Nimbus | [status-im/nimbus-eth2](https://github.com/status-im/nimbus-eth2) |
| Lodestar | [ChainSafe/lodestar](https://github.com/ChainSafe/lodestar) |

## Networking specifications

- [Execution ETH Wire Protocol, pinned 23 December 2026](https://github.com/ethereum/network-specs/blob/42ceb27d730e562009d3a18dd0737e334623f356/execution/eth.md)
- [Execution SNAP Protocol, pinned 23 December 2026](https://github.com/ethereum/network-specs/blob/42ceb27d730e562009d3a18dd0737e334623f356/execution/snap.md)
- [RLPx Transport](https://github.com/ethereum/devp2p/blob/master/rlpx.md)
- [Discovery v4](https://github.com/ethereum/devp2p/tree/master/discv4)
- [Discovery v5](https://github.com/ethereum/devp2p/tree/master/discv5)
- [Consensus P2P Interface](https://github.com/ethereum/consensus-specs/blob/master/specs/phase0/p2p-interface.md)
- [Fulu PeerDAS P2P Interface](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/fulu/p2p-interface.md)
- [Gloas P2P Interface](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/gloas/p2p-interface.md)

## APIs and authentication

- [Engine API definitions](https://github.com/ethereum/execution-apis/tree/main/src/engine)
- [Execution JSON-RPC API](https://github.com/ethereum/execution-apis/tree/main/src)
- [Beacon API specification](https://github.com/ethereum/beacon-APIs)
- [Engine API JWT authentication](https://github.com/ethereum/execution-apis/blob/main/src/engine/authentication.md)

## Proposer-builder ecosystem (optional)

- [MEV-Boost](https://github.com/flashbots/mev-boost)
- [Flashbots Builder documentation](https://docs.flashbots.net/)

## Versioning guidance

Specifications are organized by network upgrade and evolve over time. When citing a specification in a durable article:

1. Link to the relevant fork-specific document or release/tag, not only a moving main branch.
2. Record the relevant fork and the date or commit inspected.
3. Distinguish normative requirements from client implementation details.
4. Re-check API method and structure versions after network upgrades.
5. State whether the described rule is active on Mainnet, testnet-only, or still under development.

For a code-level explanation, link to a specific client source path and preferably a release tag or commit. Avoid citing an unpinned master path when the precise implementation matters.
