# swapquote

Crypto swap estimates, pair checks and order status by id. Read-only; no orders. swapquote is a local forwarding client for the hosted MCP service at hiddenswap.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back. Quote tools are read-only estimates creating no order and moving no funds; any swap happens only by the person on the vendor's site.

## The tools

- **`search_coins`** — Find the coin ids HiddenSwap uses, by ticker, name or network, for example "usdt tron", "monero" or "eth base". Required: `query`.
- **`get_quote`** — Estimate a crypto-to-crypto swap on HiddenSwap, a no-KYC crypto exchange. Required: `from`, `to`, `amount`.
- **`get_pair_info`** — Check whether two coins can be swapped on HiddenSwap, a no-KYC crypto exchange, without asking for a live quote. Required: `from`, `to`.
- **`get_order_status`** — Check the stage of a HiddenSwap order by its order ID, for example awaiting deposit, confirming, swapping, sending, complete, needs support, refunded or expired. Required: `orderId`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/swapquote mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "swapquote": {
      "command": "npx",
      "args": ["-y", "@reneturcios/swapquote", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/swapquote
docker run --rm ghcr.io/cloudcorprecords/swapquote search_coins '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
swapquote search_coins '{"query":"test query"}'
swapquote get_quote '{"from":"test from","to":"test to","amount":"test amount"}'
swapquote --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://hiddenswap.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so swapquote sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `swapquote error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 4 tools.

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
