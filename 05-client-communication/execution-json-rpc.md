# Execution JSON-RPC

## Purpose and boundary

Execution JSON-RPC is the application-facing API exposed by an Execution Client. Wallets, dApps, scripts, indexers, and developer tools use it to query execution data, simulate calls, estimate resources, and submit signed transactions.

It is distinct from:
- the **Engine API**, used by the local Consensus Client to coordinate execution with the EL;
- the **Beacon API**, exposed by the Consensus Client for consensus data and validator-related operations;
- the **execution P2P protocol**, used by ELs to communicate with other execution peers.

## 1. Common method families

| Method | Typical use | Important caveat |
|---|---|---|
| eth_chainId | Identify the chain ID used for signing | Does not prove the endpoint is honest or on the intended fork |
| eth_blockNumber | Read the endpoint's reported latest execution height | A load-balanced provider may briefly expose stale data |
| eth_getBlockByNumber / Hash | Retrieve block header and optionally transactions | Block tags and canonicality must be interpreted carefully |
| eth_getTransactionByHash | Retrieve a known transaction | A pending transaction may not have a mined block location |
| eth_getTransactionReceipt | Retrieve receipt and execution outcome | Receipt status 0 means execution failure, not invalid-for-inclusion |
| eth_getBalance | Read account balance at a block identifier | Historical reads depend on node retention and provider support |
| eth_getCode | Read code at a block identifier | Account code semantics can be fork-dependent |
| eth_getStorageAt | Read a storage slot at a block identifier | Storage layout is contract/compiler-specific |
| eth_call | Execute a call without creating a transaction | It is a simulation against the selected state, not a consensus transaction |
| eth_estimateGas | Estimate gas for a transaction request | The result is state- and client-dependent and is not a guarantee of later success |
| eth_feeHistory | Retrieve fee-market history | Fee recommendations are estimates, not guarantees |
| eth_sendRawTransaction | Submit a signed transaction | RPC acceptance does not guarantee propagation, inclusion, or execution success |
| eth_getProof | Request account and storage proofs | The state root must be authenticated independently |

The method set and parameters evolve. Consult the current Execution API specification and the chosen client's supported namespaces.

## 2. Block identifiers and chain views

Many state and block queries accept a block identifier or tag. Common tags include:

- **earliest:** the earliest block supported by the method / client.
- **latest:** the endpoint's current latest execution block.
- **safe:** the execution block associated with the consensus client's safe head, when supported and correctly coordinated.
- **finalized:** the execution block associated with the finalized consensus checkpoint, when supported.
- **pending:** a provider's pending execution view, often incorporating local pending transactions; this is not a globally agreed block.

These tags do not all mean the same thing. In particular:
- latest may be reorganized;
- safe is not identical to finalized;
- finalized is stronger than a recent canonical head but still depends on the endpoint's correct consensus view;
- pending is a local / provider view, not a committed block.

Applications that make irreversible decisions should define their confirmation policy explicitly rather than treating every non-null receipt as final.

## 3. Read calls and simulations

### eth_call

eth_call executes a message call against a selected execution state without creating a signed transaction or changing canonical state. It is useful for reading contract methods and simulating a call.

The outcome can depend on:
- the block identifier and the state available at that height;
- caller, value, gas, fee and other call parameters;
- block environment values read by the contract;
- client behavior and supported call options.

A successful eth_call does not guarantee that a later transaction will succeed. Between simulation and inclusion, state, transaction ordering, base fee, block context, and available gas may change.

### eth_estimateGas

eth_estimateGas estimates a gas limit for a request using the node's simulation path. It is not a protocol guarantee and should not be treated as an exact prediction of later execution. A transaction may execute under different state or block context when it is included.

### Historical state

A client may prune historical state. A node that can serve recent state is not necessarily able to answer arbitrary historical eth_call, balance, code, or storage requests. Archive capabilities and trace indexes are client- and configuration-specific.

## 4. Proofs and provider trust

eth_getProof (EIP-1186) returns account and storage proof material. A proof is only useful after the application authenticates the state root against a trusted execution block header, and authenticates that header through an appropriate consensus trust path.

The verification problem has two parts:

1. **Root authentication:** is this execution state root associated with the Beacon / execution block the application trusts?
2. **Proof verification:** does the supplied account or storage value verify under that authenticated root?

Calling eth_getProof and trusting the RPC response without verifying both parts does not create a trustless light client.

See [State and Storage](../02-execution-layer/state-and-storage.md) and [Light Clients](../06-node-operation/light-client.md).

## 5. Transaction submission is not confirmation

eth_sendRawTransaction submits a signed serialized transaction to one endpoint. The endpoint may reject it during decoding, validation, or local txpool admission.

A successful response generally means that endpoint accepted the submission request and returned a transaction hash. It does not establish:
- that every peer received the transaction;
- that the transaction remains in a local or remote txpool;
- that a proposer or builder will include it;
- that EVM execution will succeed;
- that the containing block will remain canonical;
- that the containing block is finalized.

Trace these stages in [Transaction Lifecycle](../02-execution-layer/transaction-lifecycle.md).

## 6. Subscriptions, tracing, and client-specific namespaces

Clients may expose HTTP, WebSocket, or local IPC transports. WebSocket subscriptions can stream events such as new heads, logs, or pending-transaction notifications, but subscription semantics and delivery behavior depend on the client and provider.

Methods such as debug_traceTransaction and txpool inspection APIs are client-specific namespaces, not universal consensus JSON-RPC methods. Their parameters, trace formats, pruning requirements, and resource costs vary. Pin the client and version before relying on them.

Do not confuse a provider's pending-transaction feed with a complete view of all public and private order flow.

## 7. Exposure and operational security

A public JSON-RPC endpoint is a network-facing service surface. Exposing administrative, debug, trace, or resource-intensive methods can create security and availability risks.

Recommended controls:
- expose only the namespaces and methods required by the application;
- bind local-only APIs to loopback or a private network;
- use authentication and network restrictions for privileged interfaces;
- apply rate limits, request-size limits, and monitoring;
- separate public application RPC from validator-critical and Engine API interfaces;
- treat CORS as a browser policy, not authentication.

See [Node Security](../06-node-operation/node-security.md).

## 8. JSON-RPC is not consensus verification

A JSON-RPC response is a statement made by the server. A provider may be correct, stale, misconfigured, compromised, or inconsistent with another endpoint. Applications that require trust-minimized verification must authenticate the relevant block / state root and independently verify proofs, or operate an appropriate node/client model.

## Example request

~~~json
{
  "jsonrpc": "2.0",
  "method": "eth_chainId",
  "params": [],
  "id": 1
}
~~~

This is a request shape, not a claim about a live endpoint's response.

## Sources

- [Execution APIs](https://github.com/ethereum/execution-apis)
- [Ethereum JSON-RPC Documentation](https://ethereum.org/en/developers/docs/apis/json-rpc/)
- [EIP-1186 — eth_getProof](https://eips.ethereum.org/EIPS/eip-1186)
- [Node Security](../06-node-operation/node-security.md)
- [Protocol and Fork Status](../protocol-status.md)
