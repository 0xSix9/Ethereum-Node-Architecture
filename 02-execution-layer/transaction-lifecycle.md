# Transaction Lifecycle

This document describes a simplified transaction lifecycle in the Execution Layer.

## Lifecycle Steps

1. A wallet creates a transaction and signs it with the account's private key.
2. The signed transaction is submitted to an Execution Client through JSON-RPC.
3. The client checks the signature, nonce, gas constraints, and other basic validity conditions.
4. A valid transaction may enter the transaction pool (txpool) and be propagated through the P2P network.
5. During Execution Payload construction, the transaction may be selected and executed.
6. Execution may change state, balances, contract storage, logs, and the transaction receipt.
7. The block containing the payload enters the consensus process, and its canonical status is coordinated with the Consensus Layer.

```mermaid
sequenceDiagram
  participant W as Wallet
  participant E as Execution Client
  participant P as Txpool / P2P
  participant C as Consensus Client
  W->>E: eth_sendRawTransaction
  E->>E: Validate transaction
  E->>P: Add and gossip
  C->>E: Engine API payload request
  E->>E: Build / execute payload
  E-->>C: Execution payload
  C->>C: Consensus processing
```

## Note

This flow is intentionally simplified. The exact payload-building process depends on the protocol version, client configuration, and builder-related mechanisms.
