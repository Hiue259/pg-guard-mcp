# Contributor issues (ready to paste)

This file holds the text for the GitHub About box and five drafts for `good first issue`.
A maintainer pastes them into the GitHub web UI. The file is a record, not a live list.

## GitHub About box

Description (GitHub allows 350 characters):

```
Security-first MCP server for PostgreSQL. An LLM reads your data only through read-only, allowlisted SELECT queries with column masking, hard limits and a tamper-evident audit log. On npm and the MCP Registry.
```

Topics:

```
mcp
model-context-protocol
postgresql
security
llm
ai-agents
typescript
audit-log
database-security
data-masking
```

## How to use these drafts

1. Open https://github.com/rpchost/pg-guard-mcp/issues/new for each draft.
2. Use the title and the body as written.
3. Add the labels `good first issue` and `documentation` (or `enhancement`).
4. Keep the scope small. A pull request that does more than the draft says gets a review request,
   not a merge.

Every draft follows the project rules in `CONTRIBUTING.md`: a test for a code change, docs in
simple English, and no new scope (the v0.1.x line is a local stdio server).

---

## 1. Add a Cursor setup section to the client documents

**Labels:** `good first issue`, `documentation`

**Body:**

The project documents how to start the server in Claude Desktop and Claude Code
(`docs/manual-client-test.md`, README quick start). Cursor is the third client named in `PLAN.md`
(section Q6), but it has no setup steps.

Add a short section with the Cursor config. Check the current Cursor documentation first and say on
which date you checked it. If Cursor uses a file (`mcp.json`) instead of the Claude Desktop file,
give the full path for Windows, macOS and Linux, and a JSON example with the same `pg-guard` entry.
Say which parts of the manual test still apply and which do not.

**Done when:**

- The README or `docs/manual-client-test.md` has a Cursor section with a config example and paths.
- A reader can start the server in Cursor and see the three tools.
- `pnpm format:check` and `pnpm docs:check` pass.

**Not in scope:** changes to the server, a new client test in CI.

---

## 2. Show `passwordFile` and `keyFile` with a full example

**Labels:** `good first issue`, `documentation`

**Body:**

The README quick start puts `PG_GUARD_PASSWORD` and `PG_GUARD_AUDIT_KEY` in the MCP client `env`
block, and then says "Prefer files over `env` values? Use `passwordFile` and `keyFile`". There is
no example of that safer setup, and the manual test document has only a one-line note.

Add a complete example to the README: the config lines, how to create the two files, which file
permissions the loader accepts, and the matching `env` block with no secrets in it. Link to
`docs/policy-reference.md` for the field rules. Test the example on your computer with
`pg-guard-mcp config check` and say what you saw.

**Done when:**

- The README has a working example with `passwordFile` and `keyFile`.
- `pnpm format:check` and `pnpm docs:check` pass.
- The pull request says which platform you checked and the result of `config check`.

**Not in scope:** changes to the loader, new secret sources.

---

## 3. Add `--json` output to `audit summary`

**Labels:** `good first issue`, `enhancement`

**Body:**

`pg-guard-mcp audit summary <file>` prints a text summary. A script or a CI job cannot read it
without parsing text. Add an optional `--json` flag that prints one JSON object on stdout.

Keep the text output as it is when the flag is absent. Keep the exit codes: 0 when the chain is
intact, 1 when a record is bad. Do not put the audit key or SQL text in the JSON output.

Files: `src/cli/main.ts` (`runAuditSummary`), the summary formatter next to `summarizeAudit`, the
unit tests in `tests/unit/cli/main.test.ts`, and the CLI section of `docs/policy-reference.md`.
Follow the existing test style: pass a fake `stdout` writer through `CliContext`.

**Done when:**

- `pg-guard-mcp audit summary ./audit.jsonl --json` prints valid JSON with the record count, the
  per-phase counts and the reason-code counts.
- Text output with no flag is unchanged.
- A test fails without your change and passes with it.
- `pnpm check` passes.

**Not in scope:** new commands, a JSON schema file, changes to `audit verify`.

---

## 4. Add a `version` command

**Labels:** `good first issue`, `enhancement`

**Body:**

There is no quick way to ask the CLI which version is installed. `pg-guard-mcp --version` and
`pg-guard-mcp version` both print "not available".

Add both forms. Print `pg-guard-mcp <version>` on one line and exit 0. The version must come from
one source, so the package version and `SERVER_INFO` in `src/mcp/server.ts` cannot drift: either
read the value that `SERVER_INFO` uses, or add a test that compares the two values. Add the line to
the usage text, and document the command in `docs/policy-reference.md`.

Files: `src/cli/main.ts` (`USAGE`, `main`), `src/mcp/server.ts` (`SERVER_INFO`), tests in
`tests/unit/cli/main.test.ts`, `docs/policy-reference.md`.

**Done when:**

- `pg-guard-mcp version` and `pg-guard-mcp --version` print the same value as `package.json`.
- `pg-guard-mcp help` lists the command.
- A test fails if the two version values differ.
- `pnpm check` passes.

**Not in scope:** a version command in the MCP tools, release automation changes.

---

## 5. Add a minimal example config

**Labels:** `good first issue`, `documentation`

**Body:**

The demo config (`demo/pg-guard.config.yaml`) is the only complete example, and it points at the
demo database on port 55432. A new user has no small file to start from.

Add `examples/minimal.config.yaml`: one schema, one table, one allowed column, one masked column,
one denied column, a short audit section with `passwordFile` and `keyFile` commented out, and a
comment for every field that a beginner must change. Add a README section "Start from the minimal
example" with the three commands to copy it, edit it and run `config check`. Use placeholders only:
no real host, user or secret.

**Done when:**

- `examples/minimal.config.yaml` is valid for the schema in `src/config/schema.ts`. Show the
  `config check` result on a copy, with your own local values.
- The README points to it from the quick start.
- `pnpm format:check` and `pnpm docs:check` pass.

**Not in scope:** a new sample database, changes to the config schema, an example with write access.

---

## After you paste

- Keep this file as the record of the drafts. Do not edit it for each new issue.
- Check the issues after two weeks. If nobody takes one, add the `help wanted` label and post the
  issue in the project discussion or the list pull request thread.
