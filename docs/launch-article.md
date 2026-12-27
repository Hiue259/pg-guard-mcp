# pg-guard-mcp: a PostgreSQL MCP server that says no

Every database tool for AI agents starts with the same promise: let the model query your data.
Most of them stop there. `pg-guard-mcp` starts where those tools stop: **what happens when the model
asks for something it should not see, or something it should not do?**

`pg-guard-mcp` is an open-source Model Context Protocol (MCP) server for PostgreSQL. It lets an LLM
read a database through three small tools, and it refuses everything else by default. The package is
on npm as [`@rpchost/pg-guard-mcp`](https://www.npmjs.com/package/@rpchost/pg-guard-mcp) (version
0.1.2) and the code is on
[GitHub](https://github.com/rpchost/pg-guard-mcp) under Apache-2.0.

![The demo: attack cases are rejected by layer and with a reason code, allowed rows come back masked, and the audit chain verifies](demo.gif)

## The problem

Give an LLM a connection string and a SQL tool, and you have given it your database. Prompt
injection, a confused model, a curious insider: the result is the same. The model can read the
columns you wanted to hide, dump a table, or run a write statement. "Read-only" is a good start,
but read-only access to the wrong column is still a leak.

## The answer: deny by default, and prove it at every layer

`pg-guard-mcp` does not trust the prompt or the model. Each query passes six layers, and each layer
has a job it can do on its own:

| Layer | What it does                                                                                                                              |
| ----- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| L0    | Database role. No writes, column-level grants, limits. The primary boundary wherever the database can express the rule.                   |
| L1    | SQL validator. Parses the statement and walks the syntax tree with default-deny rules: allowlisted tables, columns, functions, operators. |
| L2    | Executor. One new connection per request, forced extended protocol, `BEGIN READ ONLY`, Node deadline, byte counter, row cap.             |
| L3    | Results. Origin check, masked cells, sanitised text, untrusted-data framing.                                                             |
| L4    | Audit. Append-only JSONL with a keyed HMAC chain, checkpoints, `audit verify` and `audit summary`.                                       |
| L5    | Transport. Local stdio only; logs go to stderr; fail closed on an unhandled error.                                                       |

A few properties that follow from this design:

- **Read-only, with no write path.** Not behind a flag. There is no code path that writes data.
- **One `SELECT` statement.** Stacked statements, `SELECT *`, recursive CTEs, locking clauses,
  data-modifying CTEs and dangerous functions are rejected with a reason code.
- **Masked columns stay masked.** A masked column cannot be used in a filter, sort, group, join or
  comparison. The result check catches a mismatch between the plan and what PostgreSQL returned.
- **Hard limits.** Rows, bytes, time and concurrency all have caps. The database role gets the same
  limits, so the database enforces them even if the server has a bug.
- **Tamper-evident audit.** The audit writer is write-ahead, so a request that cannot be recorded
  does not run. `pg-guard-mcp audit verify` detects edits and reordering.
- **Grants from the same policy.** `pg-guard-mcp generate-grants` prints one SQL script that creates
  the restricted role from the same config the validator uses. The config is the single source of
  truth.

## Seeing it work

The repository has a demo that starts a synthetic PostgreSQL 18 database in Docker, replays all
200 attack cases, runs every must-pass query through the real pipeline and verifies the audit
chain. The last run: 153 cases rejected by the validator, 47 allowed, and 17 of 17 L0-provable
attacks stopped with the validator bypassed. Allowed rows came back with masked emails:

```text
columns: id | country | email
1 | NL | ***@example.com
2 | DE | ***@example.com
3 | FR | ***@example.com
```

Then the audit log verifies: 96 records, chain intact (keyed).

## What the project does to earn trust

Security claims are easy to make, so this project backs each one with a test and writes down what
it cannot do:

- 200 attack cases in the catalogue, written before the validator code, each with its expected
  decision, reason code and layer.
- 525 unit tests (3 skipped on Windows for POSIX-only checks) and 217 integration tests on real
  PostgreSQL 16, 17 and 18.
- Coverage gate of 90% in CI with every validator branch covered, and mutation testing on the
  validator (last score 80.23%).
- A security review checklist per sensitive module, with the findings found and fixed, and a
  test for each fix that can be tested.
- An honest list of limits in the README: prompt injection cannot be prevented, the server is
  local stdio only, `jsonb` columns cannot be masked per key, and the demo and metadata calls use
  the policy snapshot from startup.
- Signed releases from GitHub Actions with npm provenance through trusted publishing (OIDC), no
  long-lived npm token.

## Try it

```sh
npm install -g @rpchost/pg-guard-mcp
```

Then write `pg-guard.config.yaml` with only the tables and columns the model may read, run
`pg-guard-mcp generate-grants > grants.sql` as a database administrator, and add the server to
your MCP client. The [README](https://github.com/rpchost/pg-guard-mcp#readme) walks through it in
about five minutes. Requirements: Node.js 24 or later and PostgreSQL 16 to 18.

## What is not in v0.1.x

The first line is a local stdio server only. There is no HTTP transport, no OAuth, no write
access, no `SELECT *`, no recursive CTEs, no `generate_series`, no cost guard and no `hash`
masking. Those are v0.2 ideas, listed in the plan. Saying so is part of the design: a security
tool should be exact about its scope.

## Links

- Code: https://github.com/rpchost/pg-guard-mcp
- npm: https://www.npmjs.com/package/@rpchost/pg-guard-mcp
- Security design: https://github.com/rpchost/pg-guard-mcp/blob/main/docs/security-design.md
- Threat model: https://github.com/rpchost/pg-guard-mcp/blob/main/docs/threat-model.md
- Attack catalogue: https://github.com/rpchost/pg-guard-mcp/blob/main/docs/attack-catalogue.md
- Security policy: https://github.com/rpchost/pg-guard-mcp/blob/main/SECURITY.md

If you find a problem, open an issue or use the private report path in `SECURITY.md`. If the
project is useful to you, a star or a test against your own database helps.
