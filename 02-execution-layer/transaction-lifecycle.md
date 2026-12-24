# Transaction Lifecycle

## Purpose and boundaries

This chapter follows a signed Ethereum transaction through the execution layer and explains where the consensus layer becomes involved.

**Prerequisites:** account model, transaction fields, gas, and the [EVM Overview](evm-overview.md).

A transaction being accepted by one node's transaction pool is not the same as being included in a block, accepted by consensus, or finalized.

> **Fork scope:** The wallet-to-txpool and execution-validity concepts remain useful across forks, but the Beacon proposal / payload embedding path is fork-dependent. The flow in this chapter is the current Mainnet model in the 24 December 2026 snapshot. Under Gloas / ePBS, the Beacon block carries a signed payload bid and the payload envelope is revealed later. See [Protocol and Fork Status](../protocol-status.md) and [Enshrined PBS](../03-consensus-layer/enshrined-proposer-builder-separation.md).

## 1. Creation and submission

A wallet constructs a transaction request, obtains the necessary network parameters (for example, chain ID and fee information), and signs the encoded transaction. The signed transaction is submitted to an Execution Client, commonly through `eth_sendRawTransaction`.

The node receives a serialized transaction. It does not receive the sender's private key and should not need it to verify the transaction signature.

## 2. Local admission checks

The receiving execution client performs transaction decoding and validity/admission checks. These include signature recovery, chain ID and transaction-type compatibility, nonce constraints, intrinsic gas and fee constraints, and whether the sender can cover the required costs under the applicable rules.

The exact admission policy is implementation-specific. A transaction may be valid under consensus rules but rejected by a particular node's local txpool policy, for example because of fee thresholds, pool capacity, replacement policy, or insufficient local state.

## 3. Transaction pool and propagation

A transaction accepted by local policy may enter that node's **transaction pool (txpool)**. The pool is local, volatile node data—not a globally replicated, consensus-defined mempool. Different nodes can have different pending transactions and ordering.

Execution clients may announce and propagate transactions to peers using the execution P2P protocol. Peers independently validate and apply their own pool policies. Propagation is therefore best-effort, not a guarantee that every node receives or retains a transaction.

See [Transaction Pool](txpool.md) and [Execution P2P Network](../07-networking/execution-network.md).

## 4. Payload construction and execution

When a block proposer needs an execution payload, the local execution client constructs one according to the supplied payload attributes and its local construction strategy. Its candidate transaction set can change while the payload is being built.

Transactions are executed in payload order against the evolving state. Each transaction consumes gas and can update balances, contract storage, logs, and other execution data. A reverted transaction may still consume gas and produce a receipt; its state changes are rolled back according to EVM transaction semantics.

The payload commits to execution results, including a state root and receipts root. The Consensus Client embeds the execution payload in a Beacon block (or obtains it through an optional builder workflow).

## 5. Consensus and confirmation

The CL processes the Beacon block and coordinates payload validation with the EL through the Engine API. Consensus fork choice selects a head based on consensus rules; finality is a separate process involving checkpoint votes.

Do not equate these states:

| State | Meaning |
|---|---|
| Submitted | A wallet sent the signed transaction to an endpoint |
| RPC accepted | The endpoint accepted the submission request; this does not guarantee propagation or inclusion |
| Pending locally | The node currently retains the transaction in its local pool |
| Included | The transaction appears in an execution payload in a block |
| Canonical | The containing block is on the chain currently selected by fork choice |
| Finalized | The relevant consensus checkpoint has been finalized |

## Flow diagram

```mermaid
flowchart TD
  A[Wallet creates and signs transaction] --> B[eth_sendRawTransaction]
  B --> C[Execution client decodes and checks]
  C -->|Rejected by validation or local policy| X[RPC error / not admitted]
  C -->|Admitted| D[Local txpool]
  D --> E[Best-effort P2P propagation]
  D --> F[Candidate payload construction]
  F --> G[Ordered EVM execution]
  G --> H[Execution payload and state commitment]
  H --> I[Consensus client processes Beacon block]
  I --> J[Fork choice selects canonical head]
  J --> K[Checkpoint finality over time]
```

## Important edge cases

- **Replacement:** a sender may submit a transaction with the same nonce and a higher fee; replacement thresholds are client policy.
- **Nonce gaps:** a transaction with a future nonce may be retained in a queued state or rejected, depending on client policy.
- **Reorganization:** an included transaction can become non-canonical after a reorg and may return to a pool, be replaced, or be dropped.
- **Execution revert:** inclusion does not imply that the EVM call succeeded. Inspect the receipt status and logs.
- **Private order flow and builders:** some transactions are sent outside the public txpool. A public-node txpool is not the complete universe of transactions that may appear in a block.

## Sources

- [Execution Specifications](https://github.com/ethereum/execution-specs)
- [Execution APIs](https://github.com/ethereum/execution-apis)
- [Ethereum Wire Protocol (ETH)](https://github.com/ethereum/network-specs/blob/master/execution/eth.md)
- [Geth transaction pool documentation](https://geth.ethereum.org/docs/interacting-with-geth/rpc/ns-txpool)
