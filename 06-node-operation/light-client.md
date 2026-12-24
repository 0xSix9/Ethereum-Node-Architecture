# Light Client

A Light Client is designed to access network information with lower computational and storage requirements.

Instead of downloading and executing all network data, it uses summarized information and cryptographic proofs to verify selected parts of the network state.

## Considerations

- Capabilities depend on the type of Light Client and the protocol it supports.
- A Light Client is not the same thing as an ordinary RPC provider.
- Its security guarantees depend on proof verification and the implementation's security assumptions.

## Reference

- [Ethereum Nodes and Clients](https://ethereum.org/en/developers/docs/nodes-and-clients/)
