# Execution JSON-RPC

Execution JSON-RPC is the interface applications use to interact with an Execution Client.

## Common Use Cases

- Read account balances and block information.
- Read contract storage and execute calls without submitting transactions.
- Submit signed transactions.
- Retrieve transaction receipts and logs.
- Estimate gas and inspect network status.

## Example Methods

| Method | Purpose |
|---|---|
| `eth_chainId` | Returns the chain ID |
| `eth_blockNumber` | Returns the current block number |
| `eth_getBalance` | Returns an account balance |
| `eth_call` | Executes a call without submitting a transaction |
| `eth_sendRawTransaction` | Submits a signed transaction |
| `eth_getTransactionReceipt` | Retrieves a transaction receipt |

## Reference

- [Execution APIs](https://github.com/ethereum/execution-apis)
