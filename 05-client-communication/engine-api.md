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
- exchange version/configuration information where specified.

The EL remains responsible for execution validity and state transition. The CL remains responsible for Beacon Chain consensus, fork choice, and validator coordination.

## Core method families

The central method families include:

- `engine_newPayloadVx`: submit an execution payload received as part of a Beacon block for validation by the EL.
- `engine_forkchoiceUpdatedVx`: communicate the CL's fork-choice state and optionally initiate payload construction using payload attributes.
- `engine_getPayloadVx`: retrieve a previously initiated payload build.
- `engine_exchangeTransitionConfigurationVx`: exchange transition configuration information where applicable.

The suffix `Vx` is significant. Method and structure versions evolve, and versions of different methods are not necessarily synchronized. Additional methods and payload fields may be introduced by network upgrades. Always use the versioned specification relevant to the active fork.

## Two workflows—not one linear sequence

There are two important conceptual paths:

1. **Payload construction:** the CL sends fork-choice state and payload attributes with `engine_forkchoiceUpdated`; if the EL starts a build, it returns a payload ID; the CL later calls `engine_getPayload`.
2. **Payload validation:** when the CL receives a Beacon block containing an execution payload, it submits that payload using `engine_newPayload`. The EL validates it and returns a status such as `VALID`, `INVALID`, or `SYNCING` (the precise response model is versioned).

These methods can occur in larger state-dependent workflows, but they must not be presented as a universal `newPayload → forkchoiceUpdated → getPayload` sequence. See [Engine API Workflows](engine-api-workflows.md).

## Fork-choice state and payload attributes

A fork-choice update communicates the CL's view of the execution payload chain, including head, safe, and finalized execution block hashes. When the CL intends the EL to build a payload, it supplies fork-dependent payload attributes such as timestamp, randomness, fee recipient, and other attributes introduced by later upgrades.

A successful fork-choice update does not itself return the complete execution payload. It may return a payload identifier that is later used with `engine_getPayload`.

## Authentication and network boundary

The Engine API is normally exposed on a dedicated interface, commonly using port 8551, and protected by JWT authentication using a shared secret. The port number is a default convention, not a substitute for binding, firewalling, and access control.

Treat the Engine API as a privileged control interface. Do not expose it to untrusted networks. Keep the JWT secret readable only by the intended processes and operators. See [Node Security](../06-node-operation/node-security.md).

## Compatibility and failure handling

The EL and CL must be compatible with the active fork and Engine API versions. Operators should monitor mismatched fork support, authentication failures, timeouts, invalid payload statuses, syncing states, and execution/consensus client disagreement.

An EL–CL pair is not a generic plug-and-play HTTP integration: the clients must implement compatible versions and fork semantics.

## Normative references

- [Execution APIs — Engine API](https://github.com/ethereum/execution-apis/tree/main/src/engine)
- [Engine API common definitions and versioning](https://github.com/ethereum/execution-apis/blob/main/src/engine/common.md)
- [Ethereum Node Architecture](https://ethereum.org/en/developers/docs/nodes-and-clients/node-architecture/)
