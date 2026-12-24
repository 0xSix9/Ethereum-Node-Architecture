# Engine API

The Engine API is the communication interface between the Execution Client and Consensus Client in Ethereum's post-Merge architecture.

## Why Is It Needed?

The EL and CL have separate responsibilities, but they must exchange information to build and validate blocks. The Engine API provides this coordination.

## Examples of Engine API Methods

- `engine_newPayload`: Submits an execution payload for validation.
- `engine_forkchoiceUpdated`: Updates fork-choice information and, when appropriate, requests payload construction.
- `engine_getPayload`: Retrieves a previously requested execution payload.

The exact method names, versions, and behavior are defined by the Engine API Specification and depend on the active network fork.

## Securing the Interface

The Engine API is generally exposed through a private interface protected by JWT authentication. It should not be exposed without restrictions to the public internet.

## Reference

- [Execution APIs Repository](https://github.com/ethereum/execution-apis)
