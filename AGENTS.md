# AGENTS.md

The entry point for any AI agent (Claude Code, Codex, Cursor and others) working in this repository.

## What this is

One React and TypeScript draft file of a personal finance dashboard called FinTrack, with mock data. There is no package.json, build or tests yet.

## Start here

1. [README.md](README.md)
2. [llms.txt](llms.txt)
3. [CAsh code FINAL.ts](CAsh%20code%20FINAL.ts)

## MCP server

There is no MCP server yet, because there is no runnable app in this repository. The pull request that adds the first runnable app code also adds `mcp/` (a small read only server using the official MCP SDK, with tests and a CI workflow), a root `.mcp.json` so agents can connect to it, and links to both here and in `llms.txt`.

## Rule: every change keeps the AI links and MCP server current

1. Any feature that adds data or an action people use adds or updates an MCP tool in the same pull request, with a test.
2. MCP tools are read only by default. A write tool needs the app's own auth, is off unless an environment flag turns it on, and never moves money, sends messages outside the company or deletes data.
3. The MCP server calls the app through its normal API or code paths, so the app's permissions apply. It never holds its own copy of secrets and never logs tokens or personal information.
4. When docs, APIs or commands move, update llms.txt and AGENTS.md in the same pull request.
