# Execution–Consensus Communication

The Execution Client and Consensus Client are separate programs with separate P2P networks and responsibilities. The Engine API is the local, authenticated interface that coordinates them.

## Do not confuse the three network/interface boundaries

- **Engine API:** local EL–CL RPC used for execution payload validation, payload construction, and fork-choice updates.
- **Execution P2P:** execution client communication with other execution peers.
- **Consensus P2P:** consensus client communication with other consensus peers.

The Engine API does not gossip blocks or transactions to other nodes. It coordinates two local client processes (or services) that together form a node.

## Workflow A: receiving and validating a block

A simplified import path is:

1. The CL receives a signed Beacon block from a consensus peer.
2. The CL performs consensus-side checks and extracts the execution payload.
3. The CL submits the payload to the EL through `engine_newPayloadVx`.
4. The EL executes/validates the payload against the relevant parent execution state and returns a status.
5. The CL processes the returned status and, as appropriate, communicates the selected fork-choice state through `engine_forkchoiceUpdatedVx`.

The exact call sequence and follow-up behavior depend on the fork and the client's synchronization state. The important point is that `engine_newPayload` is the payload-validation path; it is not the request to build a new payload.

## Workflow B: building a payload for a proposal

A simplified local payload-building path is:

1. The CL determines the execution context for a proposal.
2. The CL calls `engine_forkchoiceUpdatedVx` with fork-choice state and non-null payload attributes.
3. The EL updates its view and may initiate payload construction, returning a payload ID.
4. The CL later calls `engine_getPayloadVx` with that ID.
5. The EL returns the execution payload (or version-specific payload response data).
6. The CL assembles the Beacon block and coordinates validator signing.

The payload builder may update its candidate as local transactions arrive. Builder-related mechanisms can replace or extend this local path.

## Why the distinction matters

The three methods have different semantics:

| Method | Core purpose | Does it retrieve a built payload? |
|---|---|---|
| `engine_newPayloadVx` | Ask EL to validate a received execution payload | No |
| `engine_forkchoiceUpdatedVx` | Update execution fork-choice view; optionally initiate payload construction | No; may return a payload ID |
| `engine_getPayloadVx` | Retrieve a previously initiated payload build | Yes |

## Diagrams

See [Engine API Workflows](engine-api-workflows.md) for separate sequence diagrams. The diagrams are conceptual and must be read together with the fork-specific Engine API specification.

## Sources

- [Execution APIs — Engine API](https://github.com/ethereum/execution-apis/tree/main/src/engine)
- [Ethereum Node Architecture](https://ethereum.org/en/developers/docs/nodes-and-clients/node-architecture/)
