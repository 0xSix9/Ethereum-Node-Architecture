# Execution JSON-RPC

## Purpose

Execution JSON-RPC is the application-facing API exposed by an Execution Client. Wallets, dApps, scripts, and developer tools use it to query execution data, simulate calls, and submit signed transactions.

It is distinct from the Engine API, which is used by the local Consensus Client to coordinate the Execution Client.

## Common methods

| Method | Typical use |
|---|---|
| `eth_chainId` | Identify the chain ID used for signing |
| `eth_blockNumber` | Read the current execution block height |
| `eth_getBlockByNumber` | Retrieve a block by height |
| `eth_getTransactionByHash` | Retrieve a transaction |
| `eth_getTransactionReceipt` | Retrieve receipt and execution outcome |
| `eth_getBalance` | Read an account balance at a block |
| `eth_getCode` | Read contract bytecode |
| `eth_getStorageAt` | Read a contract storage slot |
| `eth_call` | Execute a call without creating a transaction |
| `eth_estimateGas` | Estimate gas for a transaction request |
| `eth_feeHistory` | Retrieve fee-history information |
| `eth_sendRawTransaction` | Submit a signed transaction |
| `eth_getProof` | Request account and storage proofs |

The method set and parameters evolve. Consult the current Execution API specification and the chosen client's supported namespaces.

## Transport and exposure

Clients may offer HTTP, WebSocket, or local IPC transports. Supported transports, enabled namespaces, authentication, CORS behavior, and default bind addresses differ by implementation and version.

A public JSON-RPC endpoint is a privileged service surface. Exposing administrative namespaces or resource-intensive methods can create security and availability risks. Use an allowlist of required namespaces and methods, rate limits, authentication where appropriate, network restrictions, and monitoring.

## JSON-RPC is not consensus verification

A JSON-RPC response is a statement made by the server. An application that requires trust-minimized verification must verify relevant proofs against authenticated roots or use a node/client model that provides the required guarantees. Merely receiving a well-formed JSON response does not prove that the data is correct.

## Example request

```json
{
  "jsonrpc": "2.0",
  "method": "eth_chainId",
  "params": [],
  "id": 1
}
```

## Sources

- [Execution APIs](https://github.com/ethereum/execution-apis)
- [Ethereum JSON-RPC Documentation](https://ethereum.org/en/developers/docs/apis/json-rpc/)
- [Node Security](../06-node-operation/node-security.md)
