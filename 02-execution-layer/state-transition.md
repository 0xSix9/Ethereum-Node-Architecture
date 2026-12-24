# Execution State Transition

## The central idea

Execution is a deterministic state transition. Given the same valid parent state, ordered transactions, block context, and fork rules, conforming execution clients must derive the same protocol-visible result.

A useful abstraction is:

`post_state = state_transition(parent_state, execution_payload)`

This is a conceptual function signature, not a literal client API.

## Transaction-level transition

For each transaction, the execution client:
1. decodes the transaction and checks fork-dependent validity conditions;
2. validates the sender, nonce, fee constraints, and intrinsic gas under the relevant rules;
3. applies transaction-level effects such as nonce and fee accounting;
4. creates the EVM execution context;
5. executes bytecode and message calls, consuming gas;
6. commits or reverts frame-level state changes according to EVM semantics;
7. produces the transaction receipt and updates cumulative block gas accounting.

A reverted EVM call does not mean the transaction never happened. It can still consume gas and affect the sender's nonce and fee balances, while the reverted call's state changes are rolled back.

## Block-level transition

A block transition applies protocol-defined processing around the ordered transactions. The execution client checks the block context and transactions, executes them sequentially, derives receipts, and computes commitments including the post-state root, receipts root, and gas accounting values.

The exact block fields and transition steps are fork-dependent. For example, transaction types and execution payload fields have been extended by network upgrades. Consult the relevant fork-specific specification rather than treating a single historical schema as permanent.

## Fees and gas accounting

Under EIP-1559-style fee mechanics, the base fee is burned and the effective priority fee is credited to the block's fee recipient. The transaction's fee cap, priority-fee cap, base fee, and gas used constrain the effective payment. Blob transactions have additional blob-gas accounting distinct from ordinary EVM execution gas; do not merge the two accounting systems into one number.

## State commitments

After execution, the EL computes the state root and other roots/fields required by the execution payload. The resulting payload is committed into the Beacon block. A peer can independently re-execute the payload and compare the commitments to validate the execution result.

## Execution validity is not consensus finality

The EL answers whether an execution payload is valid relative to execution rules and parent state. The CL decides how the corresponding Beacon block fits into consensus fork choice and checkpoint finality. A valid execution payload does not, by itself, prove that its containing block is finalized.

## Sources

- [Execution Specifications](https://github.com/ethereum/execution-specs)
- [Ethereum Yellow Paper](https://ethereum.github.io/yellowpaper/paper.pdf)
- [EIP-1559](https://eips.ethereum.org/EIPS/eip-1559)
- [EIP-4844](https://eips.ethereum.org/EIPS/eip-4844)
