# Block-Level Access Lists — Dependency-Aware Execution

The diagrams show the conceptual role of a Block-Level Access List (BAL). They do not prescribe one client's scheduler or internal data structure.

## 1. Ordered semantics, parallelizable work

~~~mermaid
flowchart TD
  BLOCK["Block with ordered transactions"] --> EXEC["Execute under fork rules"]
  EXEC --> ACCESS["Record accessed accounts<br/>and storage locations"]
  EXEC --> OUT["Protocol-defined transaction outcomes"]
  ACCESS --> BAL["Validate and encode<br/>block-level access list"]
  OUT --> BAL
  BAL --> DEP["Derive state dependencies"]
  DEP --> SCHEDULE["Schedule independent work concurrently"]
  SCHEDULE --> MERGE["Apply dependency-safe results"]
  MERGE --> ROOT["Compute / verify post-state commitments"]
  ROOT --> VALID{"All fork-specific checks pass?"}
  VALID -->|Yes| ACCEPT["Execution payload valid"]
  VALID -->|No| REJECT["Reject payload"]
~~~

## 2. Why dependencies still matter

~~~mermaid
flowchart LR
  A["Tx A<br/>write slot X"] --> C["Tx C<br/>read slot X"]
  B["Tx B<br/>write unrelated slot Y"]
  C --> RESULT["Must observe Tx A's<br/>committed ordered effect"]
  B -.->|"May run concurrently when<br/>all other dependencies permit"| A
~~~

The lower diagram is illustrative only. Whether two transactions can run concurrently depends on the complete fork-defined access set and all observable execution dependencies, not just one storage slot.

## Key distinctions

- A BAL is block-scoped; an EIP-2930 access list is transaction-scoped.
- A BAL can help clients identify independent state work; it does not authorize changing the block's transaction order.
- A parallel implementation must preserve the same protocol-visible state, receipts, and commitments as the specified transition.
- Amsterdam / Glamsterdam BAL rules are testnet / future-Mainnet behavior in the 24 December 2026 snapshot.

## Sources

- [EIP-7928 — Block-Level Access Lists](https://eips.ethereum.org/EIPS/eip-7928)
- [Amsterdam Engine API payload structure](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/amsterdam.md)
