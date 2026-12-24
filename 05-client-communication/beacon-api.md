# Beacon API

## Purpose and boundary

The Beacon API is an HTTP API exposed by a Consensus Client. It allows operators, validator software, monitoring systems, and applications to query consensus data and interact with supported consensus endpoints.

It is different from:
- **Execution JSON-RPC**, which exposes execution-layer state and transaction methods from the EL;
- **Engine API**, which coordinates the local EL and CL;
- **Consensus P2P**, which propagates Beacon objects and other consensus messages between peers.

## 1. Endpoint families

Exact routes, versions, request schemas, authentication requirements, and availability depend on the Beacon API specification and client release.

| Endpoint family | Typical purpose |
|---|---|
| /eth/v1/node/... | Node health, syncing status, and peer information |
| /eth/v1/beacon/headers/... | Beacon block headers |
| /eth/v1/beacon/blocks/... | Beacon blocks |
| /eth/v1/beacon/states/... | Beacon state queries |
| /eth/v1/validator/... | Validator duties, registrations, and related operations |
| /eth/v1/beacon/pool/... | Supported pooled consensus objects |

The Beacon API includes versioned response objects and may expose additional routes in later forks. Do not infer route support from the API's existence; check the active specification and chosen client.

## 2. Operational questions

A monitoring service can use the Beacon API to ask:
- Is the beacon node syncing?
- What head slot and finalized checkpoint does it report?
- Does it have sufficient peers?
- What duties are assigned to a validator?
- Was a signed consensus object accepted for publication?
- Is the node receiving and serving the consensus data required by its fork, including PeerDAS sidecars where supported?

A healthy HTTP response does not prove the node is synchronized or that its reported head is finalized. Interpret health, syncing, head, and finality fields together.

## 3. Validator duties and privileged operations

Validator software uses Beacon API endpoints to obtain duties and submit signed objects. Some endpoints can publish validator-related messages or expose operational information that should not be public.

The Validator Client remains responsible for validator key access and signing. The Consensus Client maintains the Beacon state, determines duties, validates incoming consensus messages, and runs fork choice.

Restrict validator-related endpoints to trusted local processes or authenticated callers. Do not expose a validator-enabled Beacon API broadly to the public internet.

## 4. Consensus data is not execution state

The Beacon API reports consensus-layer information. It does not replace Execution JSON-RPC for contract balances, code, storage, receipts, or EVM calls.

The Beacon state root and execution state root commit to different state machines. A Beacon header or consensus proof does not automatically prove an arbitrary execution storage value; a combined light-client design must authenticate the execution commitment and verify the execution state proof separately.

See [Light Clients](../06-node-operation/light-client.md) and [State and Storage](../02-execution-layer/state-and-storage.md).

## 5. Fork-aware behavior

Beacon API objects and endpoints evolve across upgrades. Gloas introduces ePBS-related consensus objects and payload-specific processing, while Fusaka introduced PeerDAS. The availability and exact representation of related endpoints depend on the client release and active fork.

At the 24 December 2026 snapshot:
- Fusaka / PeerDAS is active on Mainnet.
- Gloas / ePBS is active on Sepolia and Hoodi, not Mainnet.

See [Protocol and Fork Status](../protocol-status.md), [PeerDAS](../07-networking/peer-das-and-data-availability.md), and [Enshrined PBS](../03-consensus-layer/enshrined-proposer-builder-separation.md).

## 6. Security and reliability

- Restrict validator-related endpoints and publication methods.
- Do not expose admin or debug routes without a specific need.
- Apply network controls, authentication where supported, and rate limits.
- Monitor head slot, sync status, peer count, finalized checkpoint progression, and EL–CL Engine API health together.
- Treat data received from remote endpoints as untrusted until validated under the relevant protocol rules.

## Specification

- [Ethereum Beacon APIs](https://github.com/ethereum/beacon-APIs)
- [Lighthouse HTTP API documentation](https://lighthouse-book.sigmaprime.io/api_bn.html)
- [Prysm API documentation](https://docs.prylabs.network/)
- [Consensus Specifications](https://github.com/ethereum/consensus-specs)
