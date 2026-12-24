# Execution Clients

An Execution Client implements Ethereum's execution-layer rules. Multiple independent implementations are important because they provide client diversity and reduce dependence on a single codebase.

## Common execution clients

| Client | Implementation language / ecosystem | Repository |
|---|---|---|
| Geth | Go | [ethereum/go-ethereum](https://github.com/ethereum/go-ethereum) |
| Reth | Rust | [paradigmxyz/reth](https://github.com/paradigmxyz/reth) |
| Nethermind | .NET / C# | [NethermindEth/nethermind](https://github.com/NethermindEth/nethermind) |
| Besu | Java | [hyperledger/besu](https://github.com/hyperledger/besu) |
| Erigon | Go | [erigontech/erigon](https://github.com/erigontech/erigon) |

This list is an ecosystem overview, not a ranking. Feature support, sync modes, database formats, RPC behavior, pruning options, and hardware recommendations change across releases.

## What an execution client must agree on

Different implementations may use different internal architectures, storage engines, caches, concurrency models, and optimization strategies. They must nevertheless produce compatible protocol-visible results for the same valid inputs under the same fork rules.

Important areas of agreement include:
- transaction and block validity;
- EVM opcode semantics and gas accounting;
- state transition and resulting roots;
- execution payload validation;
- JSON-RPC and Engine API behavior required by the relevant specifications.

## Client diversity and correlated risk

Client diversity reduces dependence on one implementation's bugs, operational assumptions, or release process. It is not a guarantee against all failures: multiple clients can share a mistaken interpretation, dependency, infrastructure provider, or configuration.

When evaluating diversity, distinguish:
- **EL diversity:** independent execution implementations validating the same execution rules.
- **CL diversity:** independent consensus implementations processing the same Beacon Chain rules.
- **Operator diversity:** independent organizations, infrastructure, and network paths.
- **Version diversity:** different releases, which can reduce some correlated defects but can also create compatibility and upgrade risks.

A healthy deployment should use compatible, supported EL and CL releases and follow their documented pairing requirements. Do not assume any arbitrary combination of versions is safe.

## Protocol rules versus client behavior

The execution specifications define the protocol-level transition rules. A client's txpool pricing, replacement thresholds, database schema, caching, synchronization strategy, command-line flags, and metrics are implementation or operational details unless a specification explicitly standardizes them.

When studying source code, pin a release tag or commit. Do not cite a moving branch if the claim depends on an exact internal implementation.

## Suggested implementation study

Start with one client, then compare another implementation:
1. Locate transaction admission and txpool lifecycle.
2. Trace payload validation from the Engine API handler into execution.
3. Locate EVM execution and state transition.
4. Find how the client persists state and handles pruning.
5. Trace execution P2P negotiation and the ETH / SNAP capabilities.
6. Compare the observed behavior with the relevant fork-specific execution spec.

## References

- [Execution Specifications](https://github.com/ethereum/execution-specs)
- [Geth](https://github.com/ethereum/go-ethereum)
- [Reth](https://github.com/paradigmxyz/reth)
- [Nethermind](https://github.com/NethermindEth/nethermind)
- [Besu](https://github.com/hyperledger/besu)
- [Erigon](https://github.com/erigontech/erigon)
