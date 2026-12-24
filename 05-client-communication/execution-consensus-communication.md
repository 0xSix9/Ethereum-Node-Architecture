# Execution–Consensus Communication

The Execution Layer and Consensus Layer have separate responsibilities, but they must exchange data to build and validate blocks. The Engine API provides this coordination.

- The CL manages fork-choice information and requests payload construction.
- The EL builds the payload or validates it against the Execution rules.
- The result of payload validation is returned to the CL.

```mermaid
sequenceDiagram
  participant CL as Consensus Client
  participant EL as Execution Client
  CL->>EL: engine_newPayload(...)
  EL-->>CL: VALID / INVALID / SYNCING
  CL->>EL: engine_forkchoiceUpdated(...)
  EL-->>CL: payload status / payloadId
  CL->>EL: engine_getPayload(...)
  EL-->>CL: Execution Payload
```

This is an educational diagram. Parameters and call sequences depend on the Engine API version and network conditions.

## Reference

- [Execution APIs](https://github.com/ethereum/execution-apis)
