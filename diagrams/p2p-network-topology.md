# Ethereum P2P Network Topology

This diagram shows the current post-Merge Mainnet topology at the 24 December 2026 research snapshot. PeerDAS data-column subnets are part of the consensus networking path. Gloas / ePBS introduces additional fork-specific consensus objects on testnets; see the separate ePBS diagram.

~~~mermaid
flowchart TB
  subgraph LOCAL["One local node deployment"]
    EL["Execution Client"]
    CL["Consensus Client"]
    EL <-->|"Engine API<br/>private authenticated local RPC"| CL
    EL --> EP2P["Execution P2P stack<br/>devp2p / RLPx / ETH / SNAP (optional)"]
    CL --> CP2P["Consensus P2P stack<br/>libp2p / gossip / Req-Resp"]
    CP2P --> DAS["PeerDAS processing<br/>custody / sampling / proofs / reconstruction"]
  end

  subgraph EX["Execution P2P network"]
    E1["Execution peer A"]
    E2["Execution peer B"]
    E3["Execution peer C"]
  end

  subgraph CO["Consensus P2P network"]
    C1["Consensus peer A"]
    C2["Consensus peer B"]
    C3["Consensus peer C"]
  end

  subgraph COLS["PeerDAS column gossip subnets"]
    COL0(("Column subnet 0"))
    COL1(("Column subnet 1"))
    COLN(("Column subnet ... 127"))
  end

  EP2P <-->|"ETH chain / transaction exchange; SNAP state sync"| E1
  EP2P <-->|"ETH transaction / chain exchange"| E2
  EP2P <-->|"ETH transaction / chain exchange"| E3

  CP2P <-->|"Beacon gossip / Req-Resp"| C1
  CP2P <-->|"Beacon gossip / Req-Resp"| C2
  CP2P <-->|"Beacon gossip / Req-Resp"| C3

  COL0 <-->|"Data column sidecars"| CP2P
  COL1 <-->|"Data column sidecars"| CP2P
  COLN <-->|"Data column sidecars"| CP2P
~~~

## Important boundaries

- The EL and CL have separate peer sets and different networking stacks.
- SNAP is an optional execution-network satellite protocol used alongside ETH for authenticated state snapshot transfer; it is not a third network.
- The Engine API connects the local EL and CL only. It does not connect one node's EL to another node's CL.
- PeerDAS column subnets are part of consensus networking; they are not a third peer network alongside EL and CL.
- A data-column sidecar is not an execution transaction and does not execute in the EVM.
- Gloas adds fork-specific bid / envelope / payload-attestation gossip and request-response objects. Gloas is live on Sepolia and Hoodi but not Mainnet in the 24 December 2026 snapshot.

## Sources

- [Ethereum ETH protocol](https://github.com/ethereum/network-specs/blob/master/execution/eth.md)
- [Ethereum SNAP protocol](https://github.com/ethereum/network-specs/blob/master/execution/snap.md)
- [RLPx](https://github.com/ethereum/devp2p/blob/master/rlpx.md)
- [Fulu consensus P2P interface](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/fulu/p2p-interface.md)
- [Fulu data availability sampling core](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/fulu/das-core.md)
- [Gloas P2P interface](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/gloas/p2p-interface.md)
