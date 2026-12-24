# Validator Client Overview

A Validator Client is software that manages validator duties and is typically connected to a Consensus Client.

## Responsibilities

- Access validator keys through the configured key-management method.
- Receive block proposal and attestation duties.
- Sign consensus messages.
- Return signed messages to the Consensus Client for publication.

## Interaction with Other Components

The Validator Client relies on the Consensus Client to perform validator duties. The Consensus Client, in turn, communicates with the Execution Client to validate and prepare execution payloads.

## Operational Security

Validator keys are sensitive. Key storage, file permissions, remote signers, backups, and environment separation should be configured according to the official documentation for the selected client.
