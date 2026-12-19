# Security policy

This is the default policy for every repository in windlass-rs. A repository
with its own `SECURITY.md` (Dispatcher has one) adds details on what it
treats as sensitive.

## Reporting a vulnerability

Please **do not open a public issue** for security problems.

Report them privately through GitHub's security advisories on the affected
repository: open its "Security" tab, then "Report a vulnerability". For
Dispatcher:
[Report a vulnerability](https://github.com/windlass-rs/dispatcher/security/advisories/new).

Include what you found, how to reproduce it, the affected version or commit,
and your platform. You'll get an acknowledgement within a few days. Once a fix
is ready, we publish an advisory and credit you unless you'd rather stay
anonymous.

## Supported versions

Our projects are pre-1.0. Security fixes go to the `main` branch and ship in
the next release; only the latest release is supported.

## What we treat as sensitive

These tools handle credentials and act on your behalf, so the following count
as security issues, not ordinary bugs:

- **Secrets are credentials.** Any path where a secret value ends up in a
  project file, a log, `Debug` output, an action output, stored history or an
  error message is a vulnerability.
- **The daemon socket** must only be reachable by the same OS user. Anything
  that lets another user or a web page invoke actions is a vulnerability.
- **Callers are not interchangeable.** An MCP client or agent must never be
  treated as the user, or bypass the approval policy and audit log.
- **Only the user grants access.** Any path that lets an agent or MCP client
  store a secret, answer an approval or change the policy is a vulnerability.
