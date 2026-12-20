# windlass-rs

Local-first developer tools in Rust, built so that people and coding agents
can use the same capabilities under the same rules.

**Windlass** is the kernel these tools share: a foundation for local-first
apps in which every capability is a typed action that the desktop app, the CLI
and coding agents (through MCP) all call the same way, with approvals, an
audit log, secrets in the OS keychain and a background daemon.

## Principles

- **Local-first, plain files.** Your data lives in readable files you commit
  to git next to your code. No account, no cloud sync required.
- **Every capability is an action.** Anything you can do in the app, you can
  do from the CLI, and an agent can do through MCP: one implementation, one
  set of rules.
- **Safe for coding agents.** Agents work through approvals you answer, never
  see your secrets, and can't grant themselves access.
- **Open source.** Dual-licensed MIT OR Apache-2.0. Local features are never
  gated behind payment.

## Projects

| Project | What it is | Status |
| --- | --- | --- |
| [Dispatcher](https://github.com/windlass-rs/dispatcher) | A native API workbench: HTTP client, CLI, MCP server and browser bridge. Let your coding agent call your real APIs without handing it your credentials. [dispatche.rs](https://dispatche.rs) | Released (0.1.x) |
| [Windlass](https://github.com/windlass-rs/dispatcher/tree/main/crates/windlass-core) | The kernel: actions, approvals, audit, secrets, daemon and MCP, being extracted from Dispatcher into `windlass-*` crates ([plan](https://github.com/windlass-rs/dispatcher/blob/main/docs/plans/windlass.md)). | In extraction |
| [Quarry](https://github.com/windlass-rs/dispatcher/tree/main/crates/quarry-core) | A database client built on Windlass. | In progress |
| [Capstan](https://github.com/windlass-rs/dispatcher/blob/main/docs/plans/capstan.md) | A Kubernetes console your coding agent can't hurt prod with: every call names its context, reads are free, changes show a diff and ask, prod asks every time, Secret values never reach the model. Built on Windlass. | Wave 1 |

Install Dispatcher with Homebrew: `brew install windlass-rs/tap/dispatch`
(the [tap](https://github.com/windlass-rs/homebrew-tap)), or see
[dispatche.rs/install](https://dispatche.rs/install).

## Contributing

Issues and pull requests are welcome. Each repository has its own
`CONTRIBUTING.md` with setup and checks; the
[org-wide guidelines](https://github.com/windlass-rs/.github/blob/main/CONTRIBUTING.md)
cover the rest. Please follow the
[code of conduct](https://github.com/windlass-rs/.github/blob/main/CODE_OF_CONDUCT.md).

## Security

Please don't open public issues for vulnerabilities. Report them privately
through the affected repository's **Security** tab ("Report a vulnerability").
See the [security policy](https://github.com/windlass-rs/.github/blob/main/SECURITY.md).
