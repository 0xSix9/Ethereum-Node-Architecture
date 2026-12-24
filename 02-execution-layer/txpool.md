# Execution Transaction Pool (Txpool)

## What the txpool is

A transaction pool is local execution-client machinery that stores transactions which may be included in a future execution payload. It is often called a mempool, but it is not one globally synchronized pool and its admission rules are not generally consensus rules.

Each node has its own view, capacity limits, replacement policy, eviction policy, and peer connectivity. Two honest nodes can therefore have different pending transaction sets.

## Admission versus consensus validity

It is useful to separate three questions:

1. **Is the transaction valid under the protocol rules?** This is ultimately determined by the fork-specific execution rules and the state against which it is executed.
2. **Will this client admit and retain it in its local pool?** This is partly a client policy and may depend on fee thresholds, capacity, sender balance, nonce ordering, and configuration.
3. **Will a proposer include it?** Inclusion depends on payload construction, transaction ordering, available gas, builder strategy, and possibly private order flow.

A local txpool accepting a transaction does not guarantee that the network will propagate it or that a proposer will include it.

## Pending and queued transactions

Clients may distinguish transactions that are executable against the current known account nonce from transactions that depend on earlier nonces. Some clients expose labels such as `pending` and `queued`, but exact classification and RPC output are implementation-specific.

For example, if an account's next executable nonce is 10, a transaction with nonce 12 cannot execute before transactions that advance the account through nonces 10 and 11. A client may retain it temporarily rather than discard it.

## Replacement and eviction

A new transaction can compete with an existing transaction from the same sender and nonce. Clients commonly require a fee increase to replace an existing pool entry. The required increment and other replacement conditions are local policy, not a universal fee value defined by consensus.

Pools also evict transactions due to capacity pressure, low fees, expiration, invalidation by state changes, or client-specific resource controls.

## Propagation

Execution clients exchange transactions with execution peers through the ETH networking protocol. Nodes announce or transmit transactions according to protocol and client policies; peers independently validate and decide whether to retain them.

Public P2P propagation is not the only path to block inclusion. Searchers, builders, and other infrastructure may use private transaction channels or bundles.

## Why txpool behavior matters

Txpool policy affects transaction propagation and time-to-inclusion, replacement behavior, the set of transactions visible to a local payload builder, resource consumption, and differences between RPC providers. It does **not** change the deterministic EVM result for a fixed ordered payload.

## Implementation study

- [Geth txpool namespace](https://geth.ethereum.org/docs/interacting-with-geth/rpc/ns-txpool)
- [Geth source code](https://github.com/ethereum/go-ethereum/tree/master/core/txpool)
- [Ethereum ETH wire protocol](https://github.com/ethereum/network-specs/blob/master/execution/eth.md)

Record the client version when documenting pool internals.
