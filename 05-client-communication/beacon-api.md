# Beacon API

## Purpose

The Beacon API is an HTTP API exposed by a Consensus Client. It allows operators, validator software, monitoring systems, and applications to query consensus data and interact with supported consensus endpoints.

It is different from the Engine API. Beacon API requests are not the local EL–CL execution coordination protocol.

## Common endpoint families

Exact routes, versions, request schemas, authentication requirements, and availability depend on the Beacon API specification and client release. Common endpoint families include:

| Endpoint family | Typical purpose |
|---|---|
| `/eth/v1/node/...` | Node health, syncing status, and peer information |
| `/eth/v1/beacon/headers/...` | Beacon block headers |
| `/eth/v1/beacon/blocks/...` | Beacon blocks |
| `/eth/v1/beacon/states/...` | Beacon state queries |
| `/eth/v1/validator/...` | Validator duties and related operations |
| `/eth/v1/beacon/pool/...` | Supported pooled consensus objects |

Not every endpoint is necessarily enabled or exposed without authentication. Some endpoints are versioned, and some operations are client-specific extensions.

## Example operational questions

A monitoring service can use the Beacon API to ask:
- Is the beacon node syncing?
- What head and finalized checkpoint does it report?
- Does it have sufficient peers?
- What duties are assigned to a validator?
- Was a signed consensus object accepted for publication?

## Security

Validator-related endpoints can authorize signing or publishing operations. Restrict them to trusted local processes or authenticated clients. Do not expose a validator-enabled Beacon API broadly to the public internet.

## Specification

- [Ethereum Beacon APIs](https://github.com/ethereum/beacon-APIs)
- [Lighthouse HTTP API documentation](https://lighthouse-book.sigmaprime.io/api_bn.html)
- [Prysm API documentation](https://docs.prylabs.network/)
