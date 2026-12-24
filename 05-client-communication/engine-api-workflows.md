# Engine API Workflows

> **Fork scope:** The two EL–CL workflows below describe the Engine API boundary. Their exact payload structures and method versions depend on the active fork. ePBS adds a separate Gloas consensus bid / envelope / PTC workflow; it does not replace the local Engine API. Gloas is testnet / future-Mainnet behavior in the 24 December 2026 snapshot. See [Protocol and Fork Status](../protocol-status.md) and [Enshrined PBS](../03-consensus-layer/enshrined-proposer-builder-separation.md).

The Engine API has multiple call families. Two workflows are especially important and must be understood separately.

## Workflow 1: payload construction

This path is used when the local node is preparing an execution payload for a Beacon block proposal.

```mermaid
sequenceDiagram
  participant CL as Consensus Client
  participant EL as Execution Client
  CL->>EL: engine_forkchoiceUpdatedVx(forkchoiceState, payloadAttributes)
  EL-->>CL: payloadStatus + payloadId (when build is initiated)
  Note over EL: Build candidate payload using parent state, attributes, and local strategy
  CL->>EL: engine_getPayloadVx(payloadId)
  EL-->>CL: ExecutionPayload / versioned payload response
  Note over CL: Assemble Beacon block and coordinate validator signing
```

Key points:
- `payloadAttributes` are non-null when the CL asks the EL to initiate a build.
- `forkchoiceUpdated` communicates the CL's execution fork-choice view and may initiate payload construction.
- The returned payload ID identifies a build process; it is not the payload itself.
- `getPayload` retrieves the payload associated with that build process.
- Payload fields and response envelopes depend on the active Engine API version.

## Workflow 2: payload validation

This path is used when a CL receives a Beacon block containing an execution payload.

```mermaid
sequenceDiagram
  participant Peer as Consensus peer
  participant CL as Consensus Client
  participant EL as Execution Client
  Peer-->>CL: Signed Beacon block containing execution payload
  CL->>CL: Consensus-side block checks
  CL->>EL: engine_newPayloadVx(executionPayload)
  EL->>EL: Validate payload against parent execution state
  EL-->>CL: VALID / INVALID / SYNCING / ACCEPTED (versioned newPayload status)
  Note over CL: Process status and update consensus head/fork-choice state as appropriate
  CL->>EL: engine_forkchoiceUpdatedVx(forkchoiceState, null)
  EL-->>CL: PayloadStatus response
```

This is still a simplified import path. A real client must account for unknown parents, synchronization, invalid ancestry, fork-specific fields, and ordering requirements. The important semantic distinction is that `newPayload` submits a received payload for validation; it does not ask the EL to construct a new payload.

**Status distinction:** **ACCEPTED** is a possible **newPayload** result when the payload has not been fully validated; it is not equivalent to **VALID**. By contrast, **forkchoiceUpdated** responses are restricted to **VALID**, **INVALID**, and **SYNCING**. The Paris V1 response model also defines **INVALID_BLOCK_HASH**; consult the exact method version for its response contract. See [Block Import and Validation](../02-execution-layer/block-import.md) and [Chain Reorganizations](../03-consensus-layer/chain-reorganizations.md).

## Reorganization handoff

When the CL changes its selected head, **forkchoiceUpdated** communicates the corresponding execution **headBlockHash**, **safeBlockHash**, and **finalizedBlockHash** to the EL. The EL follows this ordered CL-selected execution view; it does not independently run LMD-GHOST. A requested reorganization can exceed a client-specific depth limit and return **-38006 (Too deep reorg)**.

See [Block Import and Reorganization](../diagrams/block-import-and-reorganization.md) for the combined validation and head-change view.

## Method semantics at a glance

| Method family | Primary intent | Key result |
|---|---|---|
| `engine_newPayloadVx` | Validate a received execution payload | Payload status |
| `engine_forkchoiceUpdatedVx` | Update execution fork-choice state; optionally initiate a build | Payload status and optional payload ID |
| `engine_getPayloadVx` | Retrieve a previously initiated build | Versioned payload response |

## Versioning and ordering

Engine API method and structure versions are independently versioned. Consensus clients must respect the ordering of corresponding fork-choice updates, and execution clients must process those updates in receive order as specified. Never assume that all methods share one version number.

## References

- [Engine API specifications](https://github.com/ethereum/execution-apis/tree/main/src/engine)
- [Engine API common definitions](https://github.com/ethereum/execution-apis/blob/main/src/engine/common.md)
