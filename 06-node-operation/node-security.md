# Ethereum Node Security

## Security model

A node is a network-facing infrastructure service. Its attack surface includes public P2P networking, JSON-RPC, Beacon API endpoints, the Engine API, validator signing interfaces, local databases, operating-system access, and the software supply chain.

Security is about controlling authority and limiting exposure—not merely setting a password.

## 1. Separate API trust boundaries

- **Execution JSON-RPC:** expose only required namespaces and methods. Disable or isolate administrative/debug methods unless there is a specific operational need.
- **Beacon API:** restrict validator-related endpoints and any endpoint that can publish privileged messages.
- **Engine API:** treat as a privileged EL–CL control interface. Keep it on a private interface and protect it with JWT authentication.
- **Remote signer:** isolate it from general application traffic and require strong authentication and strict request validation.

The default Engine API port is commonly 8551, but the default port is not a security boundary.

## 2. JWT authentication

The Engine API uses JWT authentication with a shared secret. Protect the secret with filesystem permissions, secure provisioning, and controlled rotation. Both clients must use the intended secret and configuration.

JWT authentication does not make a publicly exposed Engine API safe. Network isolation and firewall rules remain essential.

## 3. Network exposure

- Bind local-only APIs to loopback or a private interface when possible.
- Allowlist trusted hosts and network ranges.
- Keep P2P ports separate from RPC ports.
- Use firewall rules and reverse-proxy controls for public endpoints.
- Apply rate limits and request-size limits where supported.
- Do not assume CORS is authentication; CORS mainly governs browser behavior.

## 4. Validator key security

Validator keys can authorize slashable consensus messages. Use secure generation, encrypted and access-controlled storage, appropriate backups, and a safe signer architecture. Use slashing protection and ensure only one active signer instance can issue messages for a validator key.

A backup restored without the correct signing history can be dangerous. Recovery procedures must preserve slashing-protection state.

## 5. Host and software security

- Run clients as unprivileged dedicated users.
- Keep the OS, client binaries, dependencies, and container images updated.
- Verify release provenance and checksums/signatures when available.
- Restrict filesystem permissions and secret access.
- Monitor disk, memory, CPU, open file descriptors, and unexpected process/network activity.
- Test upgrades on a non-critical environment before changing validator infrastructure.

## 6. Availability and data integrity

Protect databases from unsafe concurrent access and untested backup/restore operations. A database backup is useful only if restore has been tested. Maintain sufficient disk headroom and monitor I/O latency; a full disk can cause a node to stop functioning.

## 7. Data-availability and builder trust boundaries

### PeerDAS

PeerDAS adds consensus P2P column gossip, sampling, custody, and reconstruction to the node's availability surface. Protect against malformed or oversized sidecars, unbounded reconstruction work, peer-resource exhaustion, and correlated peer isolation. Verify sidecar and cell proof material under the active fork rules; a peer's identity or custody claim is not proof of honest service. Maintain peer diversity and monitor sampling / retrieval failures. See [PeerDAS and Data Availability](../07-networking/peer-das-and-data-availability.md).

### Gloas / ePBS (testnet / future fork)

Gloas adds builder bids, payload envelopes, PTC messages, and payload-timeliness / availability decisions. Review signature and bid validation, envelope-to-bid matching, slot deadlines, data availability, payload-status transitions, and builder-payment accounting. A bid is not proof that the payload is available or execution-valid. These rules are not active on Mainnet in the 24 December 2026 snapshot; see [Enshrined PBS](../03-consensus-layer/enshrined-proposer-builder-separation.md) and [Protocol and Fork Status](../protocol-status.md).

## Security review checklist

- [ ] Engine API is private and JWT-protected.
- [ ] Public RPC exposes only intended methods.
- [ ] Beacon API privileged endpoints are restricted.
- [ ] Validator keys and signer state are protected.
- [ ] Slashing protection survives migrations and restores.
- [ ] Firewall and reverse-proxy rules are documented.
- [ ] Client releases and dependencies are updated through a verified process.
- [ ] Backups and recovery procedures are tested.
- [ ] Metrics and logs alert on loss of sync, peer collapse, disk pressure, and signer failures.

## Sources

- [Execution APIs — Engine API authentication](https://github.com/ethereum/execution-apis/blob/main/src/engine/authentication.md)
- [Geth Security](https://geth.ethereum.org/docs/fundamentals/security)
- [Ethereum Node Architecture](https://ethereum.org/en/developers/docs/nodes-and-clients/)
