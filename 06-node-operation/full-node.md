# Full Node

A Full Node stores the data required to validate the chain and follow its current state.

## Characteristics

- Participates in the P2P network and receives blocks.
- Validates data according to protocol rules.
- Maintains the current state and other data required by the client.
- Can expose APIs when the relevant endpoints are enabled.

A Full Node does not necessarily retain every historical state. Pruning behavior depends on the client and its configuration. A Full Node can also run without a Validator Client.
