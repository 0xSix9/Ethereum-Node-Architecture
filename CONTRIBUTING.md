# Documentation and Technical Review Standard

This repository aims to be a reliable learning reference, not a collection of unsourced summaries. New and revised documents should follow this standard.

## 1. Source hierarchy

Prefer sources in this order:

1. Fork-specific protocol specifications and API specifications.
2. EIPs and official Ethereum protocol repositories.
3. Official client documentation and release notes.
4. Source code pinned to a release tag or commit.
5. Research papers and recognized technical analyses.
6. Secondary articles, forums, and discussions for context only.

A secondary source must not be the sole authority for a consensus or execution rule.

## 2. Label the kind of statement

Make clear whether a paragraph describes:
- **Protocol requirement:** normative behavior in a specification.
- **Implementation detail:** behavior of a named client and version.
- **Operational guidance:** a recommended deployment or security practice.
- **Research/ecosystem design:** optional or evolving infrastructure.

Never turn one client's policy into a protocol rule.

## 3. Version every changing claim

For fork-dependent behavior, identify the relevant fork or specification document. For client-specific behavior, identify the client release or commit. Use stable source links where possible. A link to main is a navigation aid, not a reproducible version pin.

Every article that describes a fork-sensitive feature must answer:
- Which execution and/or consensus fork introduced it?
- Is it active on Mainnet, a named testnet, a development network, or only a proposal?
- What is the date of the status statement?
- Which exact spec, commit, release, or chain configuration supports the claim?

Update [Protocol and Fork Status](protocol-status.md) when a network activation, schedule, or fork scope changes. Distinguish testnet activation from Mainnet activation. An expected date must never be written as a confirmed date.

Do not put fixed API method versions, networking constants, retention windows, or hardware figures in a timeless statement without a source and scope.

## 4. Explain from first principles

Each substantive article should include:
- purpose and scope;
- prerequisites;
- definitions of new terms and acronyms;
- component responsibilities and boundaries;
- data or message flow;
- relevant state transitions or validation conditions;
- failure cases and security/trust assumptions;
- a short summary and links to prerequisites / deeper topics.

Explain why a component exists, not only what it is called. Separate the conceptual model from exact wire formats and normative transition rules.

## 5. Diagrams and visual assets

Diagrams must:
- match the text and cited specification;
- distinguish local RPC from P2P networking;
- distinguish payload construction from payload validation;
- distinguish current Mainnet behavior from testnet / future-fork overlays;
- label optional middleware as optional;
- state when a flow is simplified or fork-dependent;
- avoid presenting independent workflows as one universal linear sequence.

Prefer editable Mermaid source in Markdown for protocol flows. Use SVG only when a visual layout materially improves comprehension beyond Mermaid, and keep the source editable. Do not add decorative stock images when an exact architecture or state-flow diagram would be more useful.

Update diagrams whenever their underlying explanation changes. Check Mermaid syntax and references before committing.

## 6. Code examples and labs

For code-level explanations:
- pin the repository, release/tag or commit;
- cite exact file paths and symbols;
- explain whether the code is protocol logic, API glue, caching, persistence, or operational behavior;
- do not assume that one implementation's internal function names exist in another client.

A reproducible lab must state its network, client versions, prerequisites, setup, commands, expected response shape, verification steps, cleanup, and troubleshooting. Do not fabricate observed output. Never expose private keys, JWT secrets, or privileged endpoints.

## 7. Security and trust

Include a security note when a topic concerns:
- validator keys, signing, slashing, or remote signers;
- RPC endpoints, JWT, secrets, or network exposure;
- proof verification, bootstrap trust, or weak subjectivity;
- P2P DoS protection, peer scoring, message validation, or data availability sampling;
- builders, relays, payload timeliness, or censorship;
- client diversity, state access, and execution correctness.

A useful threat-model section identifies the asset, trust boundary, attacker capability, preconditions, validation point, failure mode, impact, detection, and mitigation.

## 8. Editorial checks

Before merging a document:
- [ ] It is written in professional technical English.
- [ ] Acronyms are expanded on first use.
- [ ] No protocol rule is inferred from one client implementation.
- [ ] Non-trivial technical claims have primary-source links.
- [ ] Fork- and client-version-dependent claims are scoped.
- [ ] Mainnet, testnet, and proposal status are not conflated.
- [ ] Diagrams and text agree.
- [ ] Internal links resolve.
- [ ] Security and trust assumptions are explicit.
- [ ] Unresolved questions are marked rather than guessed.
- [ ] The reader is pointed to the next prerequisite or deeper topic.

## 9. Change process

Keep changes focused enough to review. A structural change should update the README, learning path, protocol-status page when relevant, and internal links. A protocol correction should update all affected diagrams and related explanations. When uncertain, open an issue with the exact question and sources rather than embedding speculation.
