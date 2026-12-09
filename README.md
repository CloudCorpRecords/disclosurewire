# disclosurewire

Public disclosure feeds: Congress trades, SEC insider filings, ETF flows, options IV, launches. disclosurewire is a local forwarding client for the hosted MCP service at insidercable.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`congress_trades`** — US Congress stock transactions from official Senate ePTR and House Clerk disclosures (public domain).
- **`etf_flows`** — Spot bitcoin ETF creation/redemption flows, computed as change in shares outstanding times NAV so price moves are removed and only genuine creations/redemptions remain.
- **`insider_buys`** — SEC Form 4 open-market insider BUYS (public domain).
- **`insider_sells`** — SEC Form 4 open-market insider SELLS (public domain).
- **`launch_ledger`** — Robinhood Chain (chain id 4663) token launches that cleared a first-hour activity floor, with the early-buyer cohort: the first ~25 distinct wallets that bought (transaction sender, never the router), each with block delta from launch and quote spent.
- **`launch_wallets`** — Wallet book derived from launch_ledger: every address seen in an early-buyer cohort, with how many launches it was early in, its 24h hit rate (launch traded at 2x or more vs its first buy), dead rate (no trades or below 0.2x), average block delta, launchpads used, tokens, and whether it also depl...
- **`options_iv`** — Daily US equity option-chain structure per ticker, recorded forward from 2026-06-27 (~230 names, weekday close).

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/disclosurewire mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "disclosurewire": {
      "command": "npx",
      "args": ["-y", "@reneturcios/disclosurewire", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/disclosurewire
docker run --rm ghcr.io/cloudcorprecords/disclosurewire congress_trades '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
disclosurewire congress_trades '{}'
disclosurewire etf_flows '{}'
disclosurewire --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://insidercable.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so disclosurewire sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `disclosurewire error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 7 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
