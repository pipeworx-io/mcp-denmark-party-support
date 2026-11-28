# @pipeworx/denmark-party-support

What the Danish state pays each political party every year (partistøtte), as the Ministry of Economic Affairs and the Interior (Økonomi- og Indenrigsministeriet) publishes it: for every party that took part in a Folketing election, the vote count, the per-vote rate, the amount it is entitled to, and what was paid and on which date. Covers Denmark, the Faroe Islands and Greenland.

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 2060+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

## Tools

- `dk_party_support(year?, party?, region?)` — one year's overview. Defaults to the newest year. Returns each party line plus the published total and a check that the Denmark lines add up to it.
- `dk_party_support_history(party)` — one party across every published year, with the total paid.

A year or party that matches nothing returns `found: false` with the years or parties that exist, never an empty success.

## Auth

Keyless. Public web pages, no login.

## Data sources

Økonomi- og Indenrigsministeriet, party support overview (partistøtte). The pack reads the yearly overview on each call, one request at a time with an identifying User-Agent, and keeps a page for an hour in memory. Nothing is stored. Years before 2019 are published only as PDF and are not served.

## Not covered, and why

Private donations to parties (donor names above the disclosure threshold) and the parties' own accounts are published by the Folketing only as scanned images of paper (no text layer), so they cannot be read without character recognition, and the donor lists name private individuals. Neither is served. The Folketing's parliamentary group support (gruppestøtte) accounts are scanned the same way.

## Personal data

Organisations only: parties, with their election vote totals and the state payment. No individuals.

## Notes

Amounts are DKK, dates are ISO. Text is Danish as published. A payment can differ slightly from the entitlement (the page's own figure is passed through); a party with no payment on the page has `paid_kr: null`.

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "denmark-party-support": {
      "url": "https://gateway.pipeworx.io/denmark-party-support/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/denmark-party-support/mcp` returns the tools in the table
above **plus the shared Pipeworx meta-tools** — `ask_pipeworx`,
`discover_tools`, `search_within`, `remember`/`recall` and the rest of the
gateway-wide set. So the tool count you see is larger than this table: a
single-pack endpoint currently lists roughly 30 shared tools alongside the
pack's own. The connection's `initialize` response states its exact scope, and
is the authoritative answer for a given day.

This is deliberate, not multiplexing by accident. The meta-tools are what let a
scoped connection answer a question this pack does not cover — via
`ask_pipeworx`, which routes across the whole catalog — without you adding a
second MCP server. There is currently no way to mount a pack endpoint without
them; if the extra schemas cost you more context than the routing is worth,
connect to the full gateway once rather than to several pack endpoints.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 2060+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one.

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/dk_party_support \
  -H 'Content-Type: application/json' \
  -d '{"year":2025,"party":"Venstre"}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/dk_party_support`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-denmark-party-support` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/denmark-party-support/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "denmark-party-support": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-denmark-party-support"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about Denmark Party Support data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT
