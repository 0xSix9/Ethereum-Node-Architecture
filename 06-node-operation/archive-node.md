# Archive Node

An Archive Node is designed to provide broader access to historical blockchain data and state.

Some applications need to inspect account and contract state at older block heights. A node that retains only the current state may not be able to answer all of these historical queries.

## Considerations

- Requires more storage than a typical Full Node configuration.
- Takes more time to synchronize and maintain.
- The exact definition of archive mode differs between clients.
- Historical API capabilities should be checked in the client documentation.

Running an Archive Node does not make an operator a validator.
