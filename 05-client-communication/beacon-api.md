# Beacon API

The Beacon API is an HTTP interface for interacting with a Consensus Client.

## Common Use Cases

- Retrieve Beacon Chain status and information about blocks and epochs.
- Check validator status.
- Submit certain consensus messages through the endpoints defined by the API.

## Beacon API vs. Execution JSON-RPC

Execution JSON-RPC exposes Execution data and operations. The Beacon API exposes Consensus data and operations. Both are APIs; neither should be confused with an architectural layer.

## Reference

- [Ethereum Beacon APIs](https://github.com/ethereum/beacon-APIs)
