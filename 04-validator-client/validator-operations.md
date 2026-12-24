# Validator Operations

## Daily operating model

A validator deployment normally includes an Execution Client, a Consensus Client, and Validator Client software. The VC relies on the CL for duties and consensus context; the CL relies on the EL for execution payload construction and validation.

## Operational checklist

- Confirm EL and CL are both synchronized and connected to peers.
- Confirm the CL reports the expected head and finalized checkpoint.
- Confirm validator keys are loaded and duties are being received.
- Monitor attestation inclusion and proposal performance.
- Monitor clock synchronization and host resource pressure.
- Verify the Engine API connection and JWT authentication.
- Ensure the validator signing system cannot run concurrently in two active instances.

## Proposer and attester duties

An attester signs assigned attestation data and returns it to the CL for publication. A proposer signs the required proposal object for its assigned slot. The VC should validate the signing request's domain and context according to the client's and signer's security model.

## Slashing protection

Use a slashing-protection database or equivalent safe signer state supported by the client. Before migrations or failover:
1. stop or isolate the old signer;
2. safely transfer required slashing-protection data;
3. verify the new signer cannot conflict with the old instance;
4. only then resume duties.

Never clone a live validator setup and run both copies independently with the same signing keys.

## Remote signers

Remote signing can improve key isolation but creates a privileged network service. Protect it with strong authentication, network restrictions, careful request validation, audit logs, and availability planning.

## Incident response

If signing safety is uncertain, prioritize preventing conflicting signatures over maximizing one missed duty. Follow the chosen client and signer documentation for safe shutdown, recovery, and slashing-protection procedures.

## Sources

- [Consensus Specifications](https://github.com/ethereum/consensus-specs)
- [Lighthouse documentation](https://lighthouse-book.sigmaprime.io/)
- [Prysm documentation](https://docs.prylabs.network/)
