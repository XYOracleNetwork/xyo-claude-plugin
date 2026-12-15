# xyo-claude-plugin

Claude Code marketplace mirror for [`XYOracleNetwork/xyo-skills`](https://github.com/XYOracleNetwork/xyo-skills) — XL1 / XYO development skills for AI coding assistants.

This repository is **auto-generated** from the source repo on each release. Do not open PRs against this repo; file issues and contribute at [xyo-skills](https://github.com/XYOracleNetwork/xyo-skills) instead.

## Plugins

`xyo-skills` installs the whole set. Each plugin below can also be installed on its own; installing one also installs the plugins its skills refer to.

| Plugin | Skills | Covers |
|---|---|---|
| [XYO XL1 Knowledge](plugins/xyo-xl1-knowledge) (`xyo-xl1-knowledge`) | `xyo-knowledge`, `xl1-knowledge` | XYO protocol and XL1 blockchain knowledge: payloads, bound witnesses, schemas, modules, accounts and protocol test vectors, plus the XL1 chain, gateway (generic, browser and Node), FinalizedBlockStream, datalakes, published indexes, identity and the browser wallet. |
| [XL1 Patterns](plugins/xl1-patterns) (`xl1-patterns`) | `xl1-patterns` | Prescriptive design patterns for XL1 dApps: multi-party architecture principles, wallet connection, chain data indexing, commit-reveal, in-page datalakes, prediction markets, atomic exchange, inscriptions, fungible tokens, Statement Graph and Event Kit wakes. |
| [XL1 dApp Workflow](plugins/xl1-dapp-workflow) (`xl1-dapp-workflow`) | `xl1-build`, `xl1-dapp-kit`, `xl1-testing`, `xyo-sub-protocol` | The XL1 dApp workflow: a planning wizard that turns a vague request into a spec, headless dApp contracts with @xyo-network/dapp-kit, testing against local chains and the Sequence testnet with a dApp Definition of Done, and the structure of XYO sub-protocol repositories. |
| [XL1 Scaffold](plugins/xl1-scaffold) (`xl1-scaffold`) | `xl1-scaffold` | Scaffolds a new XL1 app: a React dApp, an xl1-service backend, a plain Node service or CLI, or a full-stack pnpm monorepo, with dependencies, TypeScript, ESLint and a smoke test wired up. Ships the scaffold runtime (Node.js). |

## Install

### Claude Code CLI

```shell
/plugin marketplace add XYOracleNetwork/xyo-claude-plugin
/plugin install xyo-skills
```

### Claude Desktop app

Open **Customize → Personal plugins → + → Create plugin → Add marketplace**, paste `https://github.com/XYOracleNetwork/xyo-claude-plugin`, and install **xyo-skills** from the directory.

### Team setup (`.claude/settings.json`)

```json
{
  "extraKnownMarketplaces": {
    "xyo-skills": {
      "source": {
        "source": "github",
        "repo": "XYOracleNetwork/xyo-claude-plugin"
      }
    }
  }
}
```

## Other distributions

| Tool | Repo |
|---|---|
| Codex | [`XYOracleNetwork/xyo-codex-plugin`](https://github.com/XYOracleNetwork/xyo-codex-plugin) |
| Skills.sh | [`XYOracleNetwork/xyo-skills`](https://github.com/XYOracleNetwork/xyo-skills) |

## License

[LGPL-3.0-only](./LICENSE) — same as the source repo.
