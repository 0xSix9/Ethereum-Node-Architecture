# Ethereum P2P Network Topology

```mermaid
flowchart TB
  subgraph LOCAL[One local node]
    EL[Execution Client]
    CL[Consensus Client]
    EL <-->|Engine API - local authenticated RPC| CL
  end
  subgraph EX[Execution P2P network]
    E1[Execution peer A]
    E2[Execution peer B]
    E3[Execution peer C]
  end
  subgraph CO[Consensus P2P network]
    C1[Consensus peer A]
    C2[Consensus peer B]
    C3[Consensus peer C]
  end
  EL <-->|devp2p / RLPx / ETH| E1
  EL <-->|devp2p / RLPx / ETH| E2
  EL <-->|devp2p / RLPx / ETH| E3
  CL <-->|libp2p / gossip / Req-Resp| C1
  CL <-->|libp2p / gossip / Req-Resp| C2
  CL <-->|libp2p / gossip / Req-Resp| C3
```

The drawing is conceptual: real clients maintain dynamic peer sets and use additional discovery, identity, validation, and peer-management mechanisms. It intentionally shows no direct P2P link between the local EL and CL; their local communication is the Engine API.

**Sources:** [Ethereum ETH protocol](https://github.com/ethereum/network-specs/blob/master/execution/eth.md), [RLPx](https://github.com/ethereum/devp2p/blob/master/rlpx.md), and [Consensus P2P](https://github.com/ethereum/consensus-specs/blob/master/specs/phase0/p2p-interface.md).
