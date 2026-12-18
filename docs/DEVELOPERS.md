# Bitpont for developers

## Try Bitpont without a wallet

Both examples work without an API key. They stop before transaction preparation or signing.

### Read the GMX market list

```sh
curl -fsS -D - https://www.bitpont.com/api/v1/read/gmx.markets
```

The command prints the HTTP status and headers above the JSON response. If you see `429`, wait for the interval in `Retry-After` before trying again.

On HTTP 200, check `state`. When it is `available`, look for `data.network` and `data.markets`. For example, an Arbitrum market can have the symbol `ETH/USD [WETH-USDC]`. Use the network and market `address` to distinguish markets that share a symbol.

Use `observedAt` to judge freshness. `cachedAt`, when present, records when Bitpont cached the result. `servedAt` records when Bitpont sent the response. Label `partial` or `stale` results and keep missing values distinct from zero.

See [public access and limits](https://www.bitpont.com/developers/free-access/) and [response states](https://www.bitpont.com/developers/errors/).

### Inspect bridge tools with MCP

Connect a remote MCP client to `https://www.bitpont.com/api/v1/mcp` using Streamable HTTP. After initialization, run `tools/list` and look for the discovery tools.

1. Call `bitpont_searchTools` with `{"query":"bridge quote"}`.
2. Pass an exact result name to `bitpont_getTool`. For example, if the results include `bitpont_bridgeQuote`, use `{"name":"bitpont_bridgeQuote"}`.
3. Inspect `inputSchema.required`, `scope` and `publicAccess`. For `bitpont_bridgeQuote`, the required inputs include `sourceChain` and `destinationChain`. Stop before calling `bitpont_callTool`.

This check shows what the server offers. A live route still needs a fresh quote, and transactions require wallet authorization.

To try discovery in a browser, open the [bridge tool search example](https://www.bitpont.com/help/ai-agents/connect-bitpont-mcp/#field-example) and select **Run this public read**. Compare the returned MCP names and REST paths. The [client setup guide](https://www.bitpont.com/developers/agent-connections/) also covers local stdio and product-specific tool lists.

## Start with one user outcome

| Integration goal | Official starting point |
| --- | --- |
| Discover supported markets and data resources | [Developer overview](https://www.bitpont.com/developers/) |
| Make a first public-data request | [Free public access](https://www.bitpont.com/developers/free-access/) and [quickstart](https://www.bitpont.com/developers/quickstart/) |
| Inspect the machine-readable API contract | [OpenAPI specification](https://www.bitpont.com/assets/docs/bitpont-openapi.json) |
| Inspect documented operations and parameters | [API reference](https://www.bitpont.com/developers/api-reference/) |
| Check protocol-specific coverage | [Protocol coverage](https://www.bitpont.com/developers/protocol-adapters/) |
| Handle incomplete data and failed requests | [Errors and recovery](https://www.bitpont.com/developers/errors/) |
| Discuss access for a business use case | [Business integrations](https://www.bitpont.com/business/) |

## Evaluate the integration

1. Define the user action, network and exact assets.
2. Check the current documentation for supported operations and access requirements.
3. Distinguish reading data, preparing an unsigned action and authorizing execution.
4. Preserve source timestamps, pagination and partial or unavailable states.
5. Test error handling and account changes before introducing a flow to users.

The published documentation describes public data access and separately scoped partner capabilities. Availability is operation-specific. A configured integration is not a guarantee of fresh data or successful execution.

## Keep access deliberate

Store partner credentials on your server, restrict them to the required scope and keep them out of browser bundles, issue reports and logs. A developer integration should never ask a user to submit a seed phrase or wallet private key.

Use the official reference for access conditions and current limits. This repository does not distribute the application implementation, internal adapters or operational configuration.

For an integration enquiry, see [Partnerships](PARTNERSHIPS.md). For a documentation correction, use the repository's documentation issue form. Report sensitive findings through [Security](../SECURITY.md).
