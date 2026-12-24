# Engine API Workflows

## Payload construction

```mermaid
sequenceDiagram
  participant CL as Consensus Client
  participant EL as Execution Client
  CL->>EL: engine_forkchoiceUpdatedVx(state, payloadAttributes)
  EL-->>CL: payloadStatus + payloadId
  Note over EL: Build candidate payload
  CL->>EL: engine_getPayloadVx(payloadId)
  EL-->>CL: Versioned execution payload response
```

## Payload validation

```mermaid
sequenceDiagram
  participant CL as Consensus Client
  participant EL as Execution Client
  CL->>EL: engine_newPayloadVx(receivedPayload)
  EL->>EL: Execute and validate payload
  EL-->>CL: PayloadStatus
  CL->>EL: engine_forkchoiceUpdatedVx(forkchoiceState, null)
  EL-->>CL: PayloadStatus
```

These are separate conceptual workflows, not a complete implementation state machine. Consult the active Engine API version for the exact method sequence, parameters, and status handling.

**Source:** [Ethereum Execution APIs — Engine API](https://github.com/ethereum/execution-apis/tree/main/src/engine).
