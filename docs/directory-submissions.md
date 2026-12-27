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
| 1   | Official MCP Registry | https://modelcontextprotocol.io/registry/quickstart           | `mcp-publisher` CLI with GitHub login (see step 1 below)             | Free                      | not submitted |
| 2   | Glama                 | https://glama.ai/mcp/servers                                  | "Add MCP Server" with the GitHub repository URL                      | Free (paid boost exists)  | submitted 2026-12-27: https://glama.ai/mcp/servers/rpchost/pg-guard-mcp |
| 3   | mcpservers.org        | https://mcpservers.org/submit                                 | Web form: name, category, description, link, email                   | Free review (up to 2 wk)  | submitted 2026-12-27 |
| 4   | mcp.so                | https://mcp.so/submit                                         | Web form with the repository URL                                     | Check page (paid options) | submitted 2026-12-27 |
| 5   | mcp.directory         | https://mcp.directory/submit                                  | Paste the repository URL                                             | Free                      | submitted 2026-12-27 |
| 6   | Awesome MCP Servers   | https://github.com/punkpeye/awesome-mcp-servers               | Pull request that adds one line in the Database category             | Free                      | not submitted |
| 7   | Stormproof            | https://stormproofmcp.com/submit                              | Web form                                                             | Free                      | submitted 2026-12-27 |
| 8   | Developers Digest     | https://mcp.developersdigest.tech/submit                      | GitHub issue or pull request                                         | Free                      | submitted 2026-12-27 |
| 9   | MCP Server Hub        | https://mcpserverhub.com/submit                               | Web form                                                             | Free                      | submitted 2026-12-27 |
| 10  | MCP Server Spot       | https://mcpserverspot.com/submit                              | Web form                                                             | Free                      | submitted 2026-12-27 |

Notes:

- **PulseMCP** paused new submissions (December 2026). **Smithery** is now part of Arcade and no
  longer takes new stdio servers through the old form. Do not spend time on them now.
- Awesome MCP Servers asks for a link to the Glama listing in the README or on the site. Do
  **Glama first** (row 2), then add the link to the README if the list asks for it.
- Do not pay for a listing. All rows above have a free route.

## Step 1: Official MCP Registry

This one needs a small code change before it works. The registry checks that the published npm
package contains the same server name, through a new `mcpName` field in `package.json`. The value
must match the `name` in `server.json` and use the GitHub namespace `io.github.rpchost/<name>`.

1. Add `"mcpName": "io.github.rpchost/pg-guard-mcp"` to `package.json`.
2. Bump the version and publish it to npm through the normal release flow (signed tag `v*`). The
   registry reads `mcpName` from the published package, not from GitHub.
3. Install `mcp-publisher` from the
   [registry releases](https://github.com/modelcontextprotocol/registry/releases) (brew on macOS:
   `brew install mcp-publisher`).
4. Create `server.json` in the repository root. `mcp-publisher init` writes a draft; the result
   should look like this:

   ```json
   {
     "$schema": "https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json",
     "name": "io.github.rpchost/pg-guard-mcp",
     "title": "pg-guard-mcp",
     "description": "Security-first PostgreSQL MCP server: read-only validated queries, column masking, resource limits and a tamper-evident audit log.",
     "repository": {
       "url": "https://github.com/rpchost/pg-guard-mcp",
       "source": "github"
     },
     "version": "0.1.2",
     "packages": [
       {
         "registryType": "npm",
         "identifier": "@rpchost/pg-guard-mcp",
         "version": "0.1.2",
         "transport": { "type": "stdio" }
       }
     ]
   }
   ```

5. Run `mcp-publisher validate`, then `mcp-publisher login github`, then `mcp-publisher publish`.
   `publish` opens a browser login and needs the GitHub account that owns `rpchost`.
6. Commit `server.json` and add it to the next release. Glama and other directories sync from the
   official registry, so later updates flow from there.

The version in `server.json` must be a version that is on npm, and it must be unique for each
publish. A version already published to the registry cannot be changed.

## After each submission

- Record the date and the listing URL in `docs/verify-log.md` and in the table above.
- If a directory asks for a change to the README (for example a listing link), open it as a small
  PR against `main`.
