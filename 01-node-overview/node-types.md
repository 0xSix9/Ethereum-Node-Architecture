# Ethereum Node Types

The term "node type" can refer to two different concepts: how much blockchain data a node stores and what operational role its operator performs.

## Categories Based on Data and Synchronization

### Full Node

A Full Node stores the data needed to validate the chain and follow the current state. The amount of historical data retained, and the use of pruning, depend on the client and its configuration.

### Archive Node

An Archive Node retains extensive historical state in addition to the current state, enabling deeper queries against past blockchain states. Its storage requirements are substantially higher.

### Light Client

A Light Client reduces resource requirements by relying on summarized data and cryptographic proofs instead of storing and executing all network data. Its guarantees and capabilities depend on the implementation.

## Categories Based on Operational Role

- **Non-validator node:** Follows the chain and may provide APIs or network services, but does not perform validator duties.
- **Validator setup:** Runs an Execution Client, a Consensus Client, and a Validator Client with validator keys, allowing it to perform consensus duties when active.

## These Categories Are Not Equivalent

Full / Archive / Light describes data retention and synchronization. Validator describes an operational role. For example, an operator can run a Full Node and operate validators using the same underlying node infrastructure.

## References

- [Ethereum Nodes and Clients](https://ethereum.org/en/developers/docs/nodes-and-clients/)
