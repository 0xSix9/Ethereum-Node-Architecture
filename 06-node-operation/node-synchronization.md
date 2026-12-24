# Node Synchronization

Synchronization is the process through which a node obtains the data it needs to reach a valid, up-to-date network state.

## Synchronizing the Two Layers

- The Execution Client synchronizes execution blocks and execution state.
- The Consensus Client synchronizes Beacon Chain data and consensus state.

Synchronization methods differ between clients. Names and behaviors of modes such as snap sync or checkpoint sync should be verified in the documentation for the specific client.

## Factors That Affect Synchronization

- CPU, RAM, and storage device performance
- Network quality and connection stability
- Data volume and required historical range
- Client version and pruning configuration

## Reference

- [Ethereum Nodes and Clients](https://ethereum.org/en/developers/docs/nodes-and-clients/)
