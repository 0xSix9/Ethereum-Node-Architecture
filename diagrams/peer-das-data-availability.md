# PeerDAS — Data Distribution, Sampling, and Reconstruction

This diagram is a conceptual view of the Fulu PeerDAS data path. It distinguishes the extended blob matrix from the column subnets and separates long-lived custody from per-slot sampling.

## 1. From a blob to column gossip

~~~mermaid
flowchart TB
  BLOB["Blob data"] --> EXT["Erasure-code extension"]
  EXT --> MATRIX["Extended data matrix<br/>one row per blob"]
  MATRIX --> CELLS["Cells with KZG proofs"]
  CELLS --> COLS["128 indexed columns"]
  COLS --> SUBNETS["Column subnet 0 ... 127<br/>consensus P2P gossip"]
  SUBNETS --> NODES["Different nodes subscribe<br/>to different column subsets"]
~~~

A column contains the cell at one column index for each blob row in the block. It is not an independent copy of a complete blob.

## 2. Custody, sampling, and recovery

~~~mermaid
flowchart TD
  ID["Node identity + active preset"] --> ASSIGN["Derive custody groups / columns"]
  ASSIGN --> CUSTODY["Subscribe and retain<br/>assigned columns"]
  ID --> SAMPLE["Select per-slot sample columns"]
  SAMPLE --> RECEIVE["Receive sidecars from peers"]
  RECEIVE --> VERIFY["Validate sidecar and KZG proofs"]
  VERIFY --> OK{"Enough valid samples<br/>under protocol rules?"}
  OK -->|No| REQUEST["Request missing columns<br/>from other peers"]
  REQUEST --> RECEIVE
  OK -->|Yes| AVAILABLE["Availability evidence"]
  CUSTODY --> STORE["Retain required columns"]
  RECEIVE --> MATRIX["Accumulate available columns"]
  MATRIX --> HALF{"At least 64 of 128<br/>columns available?"}
  HALF -->|Yes| RECON["Reconstruct missing columns"]
  RECON --> SEED["Cross-seed recovered columns<br/>to help repair network gaps"]
  HALF -->|No| MORE["Continue retrieval / wait<br/>subject to protocol deadlines"]
  MORE --> RECEIVE
~~~

## Reading the diagrams correctly

- The 128-column matrix and the 64-column reconstruction threshold come from the Fulu specification.
- Custody and sample counts depend on the active network preset and the node's validator role / effective balance. The diagram intentionally does not hard-code a universal custody count.
- Sampling is not equivalent to downloading every column.
- A valid KZG proof authenticates a sampled cell; availability is inferred from the sampling protocol and its network assumptions.
- PeerDAS is a Consensus Layer data-availability mechanism. It does not replace EL transaction execution or Engine API coordination.

## Sources

- [EIP-7594 — PeerDAS](https://eips.ethereum.org/EIPS/eip-7594)
- [Fulu data-availability sampling core](https://github.com/ethereum/consensus-specs/blob/e9ff03ac36e5e4fe834503e790dad511368c69a6/specs/fulu/das-core.md)
- [Ethereum.org — PeerDAS](https://ethereum.org/roadmap/fusaka/peerdas/)
