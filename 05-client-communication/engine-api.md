# Engine API

## Purpose

The Engine API is the authenticated interface through which a Consensus Client coordinates an Execution Client after The Merge. It carries execution payloads and fork-choice information between the two clients.

It is **not** the wallet-facing Execution JSON-RPC API and is **not** a P2P protocol between different Ethereum nodes.

**Prerequisites:** post-Merge architecture, execution payloads, Beacon blocks, and the distinction between execution and consensus validation.

## Responsibilities

The Engine API allows the CL to:

- communicate the consensus fork-choice view to the EL;
- ask the EL to start building an execution payload for a proposed block;
- retrieve a payload built by the EL;
- submit a received execution payload to the EL for execution validation;
- use fork-defined auxiliary methods to retrieve payload bodies or blob data, and to exchange other data where specified.

The EL remains responsible for execution validity and state transition. The CL remains responsible for Beacon Chain consensus, fork choice, and validator coordination.

## Core method families

The three central method families used in payload validation and construction are:

- `engine_newPayloadVx`: submit an execution payload received as part of a Beacon block for validation by the EL.
- `engine_forkchoiceUpdatedVx`: communicate the CL's fork-choice state and optionally initiate payload construction using payload attributes.
- `engine_getPayloadVx`: retrieve a previously initiated payload build.

### Method-version history

> **Fork-status warning:** This table records method definitions present in the pinned Execution APIs snapshot. It includes Amsterdam and Bogota versions that belong to future-fork specifications; it is **not** a Mainnet capability matrix. At the 24 December 2026 snapshot, Amsterdam / Gloas is active on Sepolia and Hoodi but not Mainnet. Check the paired clients' engine_exchangeCapabilities result and the active chain fork before selecting a method. See [Protocol and Fork Status](../protocol-status.md).

Engine API method versions are independent: a version change to one method does not imply that other methods receive the same version number. The following versions are defined in the fork-specific documents in [`ethereum/execution-apis`](https://github.com/ethereum/execution-apis/tree/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine), inspected at commit [`074c220`](https://github.com/ethereum/execution-apis/commit/074c220c6a19b89f5c75642c23a44e036c35a60c) (15 December 2026). This is a specification history, not a claim that every version is supported by every client or active on Mainnet at the same time.

| Method family | Versions defined in the inspected specification |
|---|---|
| `engine_newPayload` | [V1 — Paris](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/paris.md#engine_newpayloadv1), [V2 — Shanghai](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/shanghai.md#engine_newpayloadv2), [V3 — Cancun](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/cancun.md#engine_newpayloadv3), [V4 — Prague](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/prague.md#engine_newpayloadv4), [V5 — Amsterdam](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/amsterdam.md#engine_newpayloadv5), [V6 — Bogota](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/bogota.md#engine_newpayloadv6) |
| `engine_forkchoiceUpdated` | [V1 — Paris](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/paris.md#engine_forkchoiceupdatedv1), [V2 — Shanghai](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/shanghai.md#engine_forkchoiceupdatedv2), [V3 — Cancun](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/cancun.md#engine_forkchoiceupdatedv3), [V4 — Amsterdam](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/amsterdam.md#engine_forkchoiceupdatedv4), [V5 — Bogota](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/bogota.md#engine_forkchoiceupdatedv5) |
| `engine_getPayload` | [V1 — Paris](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/paris.md#engine_getpayloadv1), [V2 — Shanghai](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/shanghai.md#engine_getpayloadv2), [V3 — Cancun](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/cancun.md#engine_getpayloadv3), [V4 — Prague](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/prague.md#engine_getpayloadv4), [V5 — Osaka](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/osaka.md#engine_getpayloadv5), [V6 — Amsterdam](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/amsterdam.md#engine_getpayloadv6) |
| `engine_getPayloadBodiesByHash` | [V1 — Shanghai](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/shanghai.md#engine_getpayloadbodiesbyhashv1), [V2 — Amsterdam](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/amsterdam.md#engine_getpayloadbodiesbyhashv2) |
| `engine_getPayloadBodiesByRange` | [V1 — Shanghai](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/shanghai.md#engine_getpayloadbodiesbyrangev1), [V2 — Amsterdam](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/amsterdam.md#engine_getpayloadbodiesbyrangev2) |
| `engine_getBlobs` | [V1 — Cancun](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/cancun.md#engine_getblobsv1), [V2 and V3 — Osaka](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/osaka.md#engine_getblobsv2), [V4 — Amsterdam](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/amsterdam.md#engine_getblobsv4) |
| `engine_getInclusionList` | [V1 — Bogota](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/bogota.md#engine_getinclusionlistv1) |

A version listed for a fork must be interpreted with that fork's specification and timestamp rules. Do not assume an older version accepts payloads from a later fork. Use capability exchange and the client documentation for the actual EL–CL pair to determine which versions are available.

### Capability discovery and client identification

- `engine_exchangeCapabilities` has **no version suffix**. The Execution Client **MUST** support it; the Consensus Client **MAY** call it. The request and response list the versioned Engine API methods supported by the respective client. See [Engine API common definitions](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/common.md#capabilities).
- `engine_getClientVersionV1` is specified separately for client identification. The specification says clients **SHOULD** support the methods in that document; it is not one of the three central payload workflow methods. See [Client Version Specification](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/identification.md).

### Deprecated method: `engine_exchangeTransitionConfigurationV1`

This method was defined for the Paris transition workflow, but the Cancun specification deprecated it:

1. Consensus Client software **MUST NOT** call `engine_exchangeTransitionConfigurationV1`.
2. Execution Client software **MUST NOT** surface an error to the user because the method is not called.
3. Consensus and Execution Clients **MAY** remove support after Cancun. If support is removed, the method **MUST** also be removed from the relevant `engine_exchangeCapabilities` request or response list.

Therefore, `engine_exchangeTransitionConfigurationV1` is historical/deprecated and must not be presented as a core current method family. See the [Paris method definition](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/paris.md#engine_exchangetransitionconfigurationv1) and the [Cancun deprecation rule](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/cancun.md#deprecate-engine_exchangetransitionconfigurationv1).

## Two workflows—not one linear sequence

There are two important conceptual paths:

1. **Payload construction:** the CL sends fork-choice state and payload attributes with `engine_forkchoiceUpdated`; if the EL starts a build, it returns a payload ID; the CL later calls `engine_getPayload`.
2. **Payload validation:** when the CL receives a Beacon block containing an execution payload, it submits that payload using `engine_newPayload`. The EL validates it and returns a versioned payload status: `VALID`, `INVALID`, `SYNCING`, or `ACCEPTED` where defined. `ACCEPTED` is not fully validated and must not be treated as `VALID`.

These methods can occur in larger state-dependent workflows, but they must not be presented as a universal `newPayload → forkchoiceUpdated → getPayload` sequence. See [Engine API Workflows](engine-api-workflows.md).

## Fork-choice state and payload attributes

A fork-choice update communicates the CL's view of the execution payload chain, including head, safe, and finalized execution block hashes. When the CL intends the EL to build a payload, it supplies fork-dependent payload attributes such as timestamp, randomness, fee recipient, and other attributes introduced by later upgrades.

A successful fork-choice update does not itself return the complete execution payload. It may return a payload identifier that is later used with `engine_getPayload`.

### Payload-validation status is not fork-choice status

For `engine_newPayloadVx`, the versioned payload-status model includes `VALID`, `INVALID`, `SYNCING`, and `ACCEPTED` where the active method defines them. `latestValidHash` identifies the latest known valid ancestor on the payload branch; it does not establish canonicality. The Paris V1 status model additionally defines `INVALID_BLOCK_HASH`; consult the response definition for the exact method version rather than assuming every version has an identical enum.

For `engine_forkchoiceUpdatedVx`, the response status set is narrower: `VALID`, `INVALID`, or `SYNCING`. This method communicates the CL's selected execution head plus safe and finalized hashes; it is not another payload-validation vote. See [Block Import and Validation](../02-execution-layer/block-import.md) and [Chain Reorganizations](../03-consensus-layer/chain-reorganizations.md).

## Authentication and network boundary

The Engine API is normally exposed on a dedicated interface, commonly using port 8551, and protected by JWT authentication using a shared secret. The port number is a default convention, not a substitute for binding, firewalling, and access control.

Treat the Engine API as a privileged control interface. Do not expose it to untrusted networks. Keep the JWT secret readable only by the intended processes and operators. See [Node Security](../06-node-operation/node-security.md).

## Compatibility and failure handling

The EL and CL must be compatible with the active fork and Engine API versions. Operators should monitor mismatched fork support, authentication failures, timeouts, invalid payload statuses, syncing states, and execution/consensus client disagreement.

An EL–CL pair is not a generic plug-and-play HTTP integration: the clients must implement compatible versions and fork semantics.

## Normative references

- [Execution APIs — Engine API fork specifications](https://github.com/ethereum/execution-apis/tree/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine)
- [Engine API common definitions and versioning](https://github.com/ethereum/execution-apis/blob/074c220c6a19b89f5c75642c23a44e036c35a60c/src/engine/common.md)
- [Block Import and Validation](../02-execution-layer/block-import.md)
- [Chain Reorganizations](../03-consensus-layer/chain-reorganizations.md)
- [Ethereum Node Architecture](https://ethereum.org/en/developers/docs/nodes-and-clients/node-architecture/)
