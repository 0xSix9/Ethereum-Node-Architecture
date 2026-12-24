# What Is an Ethereum Node?

## Node, client, and validator are different terms

An **Ethereum node** is a running deployment of Ethereum client software that participates in the network. A **client** is an implementation of Ethereum's protocol rules. A **validator** is a participant in Proof of Stake that signs protocol messages and has stake represented in the consensus state.

These terms are related, but they are not interchangeable:
- a client is software;
- a node is a running instance or deployment of that software;
- a validator is a protocol role that requires validator keys and duties.

## The post-Merge two-client model

A standard post-Merge node combines two client types:

### Execution Client (EL)

The EL handles execution-layer data and rules. It receives signed transactions, maintains a local transaction pool, executes the EVM, maintains execution state, and validates or builds execution payloads.

### Consensus Client (CL)

The CL follows the Beacon Chain and implements Proof of Stake consensus. It processes Beacon blocks and validator messages, runs fork choice, tracks justified and finalized checkpoints, and coordinates with the EL.

### Validator Client (optional)

Validator software manages validator signing keys and duties. It is required for an operator who wants to run validators, but not for a node that only follows the chain or serves RPC data.

## Why two clients?

The separation allows execution and consensus responsibilities to evolve independently while still coordinating through a specified interface. The EL determines whether an execution payload is valid. The CL determines the consensus head and finality. A complete post-Merge node needs both types of client to follow Ethereum as intended.

## Interfaces

- **Execution JSON-RPC:** application-facing execution API.
- **Beacon API:** HTTP interface for consensus data and validator-related operations.
- **Engine API:** authenticated local interface between the EL and CL.

The Engine API must not be confused with the two clients' P2P networks.

## Further reading

- [Node Architecture](node-architecture.md)
- [Node Types](node-types.md)
- [Ethereum official documentation: Nodes and Clients](https://ethereum.org/en/developers/docs/nodes-and-clients/)
