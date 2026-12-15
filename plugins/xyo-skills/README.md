# xyo-skills

XYO and XL1 agent skills for building dApps on the XL1 blockchain: a planning wizard, project scaffolding (React + indexer service, or the dapp-kit headless runtime), prescriptive design patterns, XL1 chain and gateway knowledge, XYO primitives, and testing with a dApp Definition of Done. Requires companion ariestools-skills for xy-development and xy-toolchain.

This plugin ships no skills of its own. Installing it from this marketplace installs every plugin in the XYO skill set:

- `xyo-xl1-knowledge` — XYO protocol and XL1 blockchain knowledge: payloads, bound witnesses, schemas, modules, accounts and protocol test vectors, plus the XL1 chain, gateway (generic, browser and Node), FinalizedBlockStream, datalakes, published indexes, identity and the browser wallet.
- `xl1-patterns` — Prescriptive design patterns for XL1 dApps: multi-party architecture principles, wallet connection, chain data indexing, commit-reveal, in-page datalakes, prediction markets, atomic exchange, inscriptions, fungible tokens, Statement Graph and Event Kit wakes.
- `xl1-dapp-workflow` — The XL1 dApp workflow: a planning wizard that turns a vague request into a spec, headless dApp contracts with @xyo-network/dapp-kit, testing against local chains and the Sequence testnet with a dApp Definition of Done, and the structure of XYO sub-protocol repositories.
- `xl1-scaffold` — Scaffolds a new XL1 app: a React dApp, an xl1-service backend, a plain Node service or CLI, or a full-stack pnpm monorepo, with dependencies, TypeScript, ESLint and a smoke test wired up. Ships the scaffold runtime (Node.js).

## Install

In Claude Code:

```text
/plugin marketplace add XYOracleNetwork/xyo-claude-plugin
/plugin install xyo-skills@xyo-skills
```

The XYO skills build on the companion `ariestools-skills` plugin (`xy-development`, `xy-toolchain`) from `ariestools/ariestools-claude-plugin`.

## Source

Rendered from https://github.com/XYOracleNetwork/xyo-skills on every release; changes made here are overwritten. Report issues and propose changes there.

Licensed under LGPL-3.0-only; see [LICENSE](LICENSE).
