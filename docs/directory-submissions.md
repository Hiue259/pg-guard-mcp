# Directory Submissions

Ready-to-use text and steps for listing `pg-guard-mcp` in MCP server directories. The list was
checked in December 2026. Rules and prices change: read each page before you submit.

Sending a submission needs your account (GitHub login, email, or a form). The status column shows
what was sent. "Submitted" means the form was sent, not that the listing is live.

## Listing text (copy and paste)

- **Name:** pg-guard-mcp
- **Package:** `@rpchost/pg-guard-mcp`
- **Repository:** https://github.com/rpchost/pg-guard-mcp
- **License:** Apache-2.0
- **Category:** Database / PostgreSQL
- **Tags:** postgresql, sql, database, security, read-only, audit-log, masking, stdio
- **Install:** `npm install -g @rpchost/pg-guard-mcp`
- **Run:** `pg-guard-mcp start` (stdio; config in `pg-guard.config.yaml`)
- **Requirements:** Node.js 24 or later, PostgreSQL 16 to 18

**Short description (one line):**

> Security-first MCP server for PostgreSQL: read-only validated queries, column masking, resource limits and a tamper-evident audit log.

**Long description:**

> pg-guard-mcp lets an LLM read a PostgreSQL database through three tools (`list_tables`,
> `describe_table`, `query`) and refuses everything else by default. It parses each query and
> allows only one `SELECT` on allowlisted tables, columns, functions and operators. Sensitive
> columns are masked and cannot be used in filters, sorts or joins. Rows, bytes, time and
> concurrency have hard limits, and the generated grants script gives the database role the same
> limits. Every request is written to a JSONL audit log with a keyed HMAC chain that detects edits.
> The v0.1.x line is a local stdio server only (no HTTP transport, no write access, no `SELECT *`).
> Every claim in the README is backed by a test, including a 200-case attack catalogue replayed
> against real PostgreSQL 16, 17 and 18.

**Demo:** `docs/demo.gif` in the repository (15 s recording of `pnpm demo`).

## Where to submit

| #   | Directory             | Where to submit                                                | How                                                                  | Cost                      | Status        |
| --- | --------------------- | ------------------------------------------------------------- | -------------------------------------------------------------------- | ------------------------- | ------------- |
| 1   | Official MCP Registry | https://modelcontextprotocol.io/registry/quickstart           | `mcp-publisher` CLI with GitHub login (see step 1 below)             | Free                      | submitted 2026-12-27: live as `io.github.rpchost/pg-guard-mcp` 0.1.2 |
| 2   | Glama                 | https://glama.ai/mcp/servers                                  | "Add MCP Server" with the GitHub repository URL                      | Free (paid boost exists)  | submitted 2026-12-27: https://glama.ai/mcp/servers/rpchost/pg-guard-mcp |
| 3   | mcpservers.org        | https://mcpservers.org/submit                                 | Web form: name, category, description, link, email                   | Free review (up to 2 wk)  | submitted 2026-12-27 |
| 4   | mcp.so                | https://mcp.so/submit                                         | Web form with the repository URL                                     | Check page (paid options) | submitted 2026-12-27 |
| 5   | mcp.directory         | https://mcp.directory/submit                                  | Paste the repository URL                                             | Free                      | submitted 2026-12-27 |
| 6   | Awesome MCP Servers   | https://github.com/punkpeye/awesome-mcp-servers               | Pull request that adds one line in the Database category             | Free                      | submitted 2026-12-28: https://github.com/punkpeye/awesome-mcp-servers/pull/25320 |
| 7   | Stormproof            | https://stormproofmcp.com/submit                              | Web form                                                             | Free                      | submitted 2026-12-27 |
| 8   | Developers Digest     | https://mcp.developersdigest.tech/submit                      | GitHub issue or pull request                                         | Free                      | submitted 2026-12-27 |
| 9   | MCP Server Hub        | https://mcpserverhub.com/submit                               | Web form                                                             | Free                      | submitted 2026-12-27 |
| 10  | MCP Server Spot       | https://mcpserverspot.com/submit                              | Web form                                                             | Free                      | submitted 2026-12-27 |

Notes:

- **PulseMCP** paused new submissions (December 2026). **Smithery** is now part of Arcade and no
  longer takes new stdio servers through the old form. Do not spend time on them now.
- Awesome MCP Servers asks for a backlink to the Glama listing in the README and a note about
  it in the PR description. The README now has the Glama badge and a "Glama listing" section.
  The pull request was sent on 2026-12-28 (see step 2).
- Do not pay for a listing. All rows above have a free route.

## Step 1: Official MCP Registry

Published on 2026-12-27 as `io.github.rpchost/pg-guard-mcp` version 0.1.2 (status `active`,
latest). The steps below are kept for the next version. `package.json` has
`"mcpName": "io.github.rpchost/pg-guard-mcp"` and `server.json` is in the repository root. The
registry reads `mcpName` from the published npm package, not from GitHub, so the npm version must
be published first.

1. Publish version 0.1.2 to npm through the normal release flow: merge the PR, create the signed
   `v0.1.2` tag on `main`, create the GitHub release and publish it. The `Release` workflow
   publishes to npm with trusted publishing. Wait until npm shows 0.1.2 as `latest`.
2. Install `mcp-publisher` from the
   [registry releases](https://github.com/modelcontextprotocol/registry/releases) (brew on macOS:
   `brew install mcp-publisher`).
3. In the repository root, run `mcp-publisher validate`, then `mcp-publisher login github`, then
   `mcp-publisher publish`. `publish` opens a browser login and needs the GitHub account that owns
   `rpchost`.
4. For each new version: change `version` in `server.json` (top level and in `packages`), in
   `package.json` and in `SERVER_INFO` (`src/mcp/server.ts`), publish the npm version, then run
   `mcp-publisher publish` again. A version already published to the registry cannot be changed.
   Glama and other directories sync from the official registry, so later updates flow from there.

The `description` in `server.json` must be 100 characters or less. The file uses the
`2025-12-11` schema URL from the registry quickstart.

## Step 2: Awesome MCP Servers

The pull request was sent on 2026-12-28: https://github.com/punkpeye/awesome-mcp-servers/pull/25320.
It adds one line and has the Glama note in the description. The README has the Glama backlink that
the list requires (badge in the header and a "Glama listing" section). `CONTRIBUTING.md` in that
repository was checked on 2026-12-27. The steps below are kept for a later change:

1. Fork https://github.com/punkpeye/awesome-mcp-servers on GitHub. In this repository the fork is
   `rpchost/awesome-mcp-servers` and the pull request comes from its `main` branch.
2. In your fork, edit `README.md` in the `### 🗄️ Databases` section. Add the line below after the
   `Rheopyrin/db-access-mcp` line (the list is in alphabetical order).
3. Commit with the message `Add rpchost/pg-guard-mcp server` and open a pull request to
   `punkpeye/awesome-mcp-servers`.
4. In the PR description, include this note: "Glama backlink: the badge in the README header and
   the 'Glama listing' section link to https://glama.ai/mcp/servers/rpchost/pg-guard-mcp".

Line to add:

```markdown
- [rpchost/pg-guard-mcp](https://github.com/rpchost/pg-guard-mcp) [![rpchost/pg-guard-mcp MCP server](https://glama.ai/mcp/servers/rpchost/pg-guard-mcp/badges/score.svg)](https://glama.ai/mcp/servers/rpchost/pg-guard-mcp) 📇 🏠 🍎 🪟 🐧 - Security-first PostgreSQL server: read-only validated SELECT queries on allowlisted tables and columns, masked sensitive columns, hard limits and a tamper-evident audit log.
```

## After each submission

- Record the date and the listing URL in `docs/verify-log.md` and in the table above.
- If a directory asks for a change to the README (for example a listing link), open it as a small
  PR against `main`.
