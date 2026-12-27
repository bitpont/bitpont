# Bitpont for developers

## Try Bitpont without a wallet

[Browse GET requests and AI client setup](API-GET.md) to choose a Bitpont.com endpoint, check its inputs and open a public example.

[Run a public request on Bitpont.com](https://www.bitpont.com/help/ai-agents/#agent-try) or use the same inputs from your code. The examples below work without an API key or wallet.

| Task | Start here | What to check |
| --- | --- | --- |
| Preview a swap | [SOL to USDC on Solana](https://www.bitpont.com/swap/sol/usdc/#swap-workspace) | Enter an amount to see estimated output, the minimum and fees. |
| Swap across networks | [SOL on Solana to USDC on Base](https://www.bitpont.com/bridge/solana/sol/base/usdc/?utm_source=github&utm_medium=repository&utm_campaign=sol_to_base&utm_content=developers#bridgeTicket) | Verify both networks and the destination token. Check which asset covers the fee. |
| Compare a bridge route | [USDC from Ethereum to Base](https://www.bitpont.com/bridge/ethereum/usdc/base/usdc/#bridgeTicket) | Check the destination contract, minimum received and any fees paid separately. |
| Compare Earn markets | [Filter by network and asset](https://www.bitpont.com/earn/explore/) | Match the underlying token, separate base yield from incentives and [model costs](https://www.bitpont.com/help/ai-agents/compare-earn-yield-and-costs/). |
| Read market data | [Open the GMX response](https://www.bitpont.com/api/v1/read/gmx.markets) | Check the response state, observation time and market addresses. |
| Connect an AI agent | [Set up hosted MCP](https://www.bitpont.com/help/ai-agents/connect-bitpont-mcp/) | Inspect the required inputs for a bridge quote before calling any action. |

Already connected to hosted MCP? [Copy a market prompt](MARKETS.md) to compare Aave USDC reserves, inspect a BTC perpetual or review a swap or bridge estimate.

For a wallet, bot or trading app, [review access limits](https://www.bitpont.com/developers/free-access/) and [discuss capacity with Bitpont](https://www.bitpont.com/business/#partner-start). Include your use case, networks and expected peak requests per minute.

### How long would it take to recover transfer costs?

On [Try a request](https://www.bitpont.com/help/ai-agents/#agent-try), select **Estimate yield after entry and exit costs** and click **Run example**. The example uses 100 USDC, a constant assumed 4.50% APY, 90 days and 0.20 USDC in total costs.

Look for `breakEvenDayWithinYear` of `17` and `netChange` of `891259`. USDC has six decimals, so the modeled change is **0.891259 USDC**. To compare a different route, count each fee once and convert separately paid gas to the same units. If you already hold the asset on the destination network, leave out the inbound transfer cost. The example uses an assumed rate. Actual rates and withdrawal terms can change.

### Open a Sui market in Nightly

[Check the Sui pair by its full asset identifiers](https://www.bitpont.com/api/v1/agent/discovery/swap-integration?network=sui&from=0x0000000000000000000000000000000000000000000000000000000000000002%3A%3Asui%3A%3ASUI&to=0xdba34672e30cb065b1f93e3ab55318768fd6fef66c15942c9f7cb846e2f900e7%3A%3Ausdc%3A%3AUSDC). Look for `network: sui`, nine decimals for SUI, six for USDC and `workspace: /swap/sui/sui/usdc/`. This response describes a pair. Obtain a fresh quote before reviewing any transaction.

[Open the market in Nightly](https://nightly.app/v1?network=sui&cluster=mainnet&url=https%3A%2F%2Fwww.bitpont.com%2Fswap%2Fsui%2Fsui%2Fusdc%2F) or [use the Bitpont page](https://www.bitpont.com/swap/sui/sui/usdc/). The [Nightly link](https://docs.nightly.app/docs/deeplinks/) specifies Sui mainnet and the public Bitpont URL. It sends no account, amount, recipient or transaction.

### Look up a swap pair on Base

On [Try a request](https://www.bitpont.com/help/ai-agents/#agent-try), choose **Find USDC and ETH swap pairs on Base** and click **Run example**. To repeat the request in a terminal, run this command.

```sh
curl -fsS https://www.bitpont.com/api/v1/agent/research/spot-pairs \
  -H 'Content-Type: application/json' \
  -d '{"network":"base","from":"USDC","to":"ETH","limit":3}'
```

Check `state` before using `data.items`. Match the network, direction and token addresses. A matching item carries a relative `path`, such as `/swap/base/usdc/eth/`. A symbol can match more than one asset. If the result is incomplete or empty, check the exact addresses before choosing a market.

The directory identifies a pair. To check liquidity and pricing, [open USDC to ETH on Base](https://www.bitpont.com/swap/base/usdc/eth/) and enter an amount. For the same lookup in an agent, [connect to Bitpont’s hosted MCP server](https://www.bitpont.com/help/ai-agents/connect-bitpont-mcp/) and ask for USDC to ETH on Base.

### Public GET requests by task

Open a response below or download the [Postman collection](Bitpont-public-reads.postman_collection.json) with **Download raw file** and import the JSON. Pick a single request and choose **Send**. All 15 examples use the hosted API with no scripts, wallet, environment variables or API key.

Check `resource` and `state` before reading `data`. An HTTP 200 response can still be partial or stale. For time-sensitive data, check `freshness`, the age of `observedAt` and any row-level flags. An unknown observation time cannot establish a current price.

| Open a response on Bitpont.com | What to inspect inside `data` |
| --- | --- |
| [Aave · Ethereum reserve](https://www.bitpont.com/api/v1/read/aave.reserve?network=ethereum) | Check symbol, asset and apy together with active, paused and frozen. |
| [Morpho · Base markets](https://www.bitpont.com/api/v1/read/morpho.markets?network=base) | Match markets[].id to the loan and collateral tokens in params. Check failures and nextCursor. |
| [Jupiter Lend · Solana vaults](https://www.bitpont.com/api/v1/read/jupiter-lending.vaults) | Identify each vault by vaults[].vaultAddress and inspect collateral and debt separately. |
| [SparkLend · Supply rates](https://www.bitpont.com/api/v1/read/sparklend.markets) | Read rows[].supplyRate alongside asset and block. Check unavailable for missing rows. |
| [Fluid · Credit vaults](https://www.bitpont.com/api/v1/read/fluid-credit.markets) | Check rows[].supported and reason for each vault. Follow nextCursor for more results. |
| [LlamaLend · Collateral pairs](https://www.bitpont.com/api/v1/read/llamalend.markets) | Group rows by controller and compare asset and collateral at the reported block. |
| [Pendle · Ethereum maturities](https://www.bitpont.com/api/v1/read/pendle.markets?network=ethereum&expired=0) | Compare markets[].expiry and underlyingAddress. Keep impliedApy separate from underlyingApy. |
| [Solana Earn · Providers](https://www.bitpont.com/api/v1/read/solana-earn.providers) | Find providers[].id and name. This directory contains no yield estimates. |
| [Boros · Rate markets](https://www.bitpont.com/api/v1/read/boros.markets) | Check markets[].marketId, maturity and status before comparing markApr and floatingApr. |
| [Base · Swap pairs](https://www.bitpont.com/api/v1/agent/discovery/swap-pairs?network=base) | Inspect items[].from, to and workspace. Follow nextPage for more pairs. Obtain a live quote for pricing. |
| [Bridges · Network coverage](https://www.bitpont.com/api/v1/read/bridge.networks) | Match chains[].id and family. Check isPartial and unavailableProviders before reporting coverage. |
| [Hyperliquid · Perpetuals](https://www.bitpont.com/api/v1/read/hyperliquid.markets?kind=perp) | Use markets[].key and dex to distinguish venues with the same coin. Check stale. |
| [Solana · Perpetual markets](https://www.bitpont.com/api/v1/read/solana-perps.markets) | Inspect markets[].marketIndex, oracleFresh and tradable. Read reason when a market is unavailable. |
| [Ostium · Bid and ask](https://www.bitpont.com/api/v1/read/ostium.prices) | Inspect rows[].feed, time and stale individually. A partial response can include out-of-date prices. |
| [GMX · Arbitrum markets](https://www.bitpont.com/api/v1/read/gmx.markets) | Compare markets[].address and available. Several markets can share a symbol. |

See the [resource catalog](https://www.bitpont.com/api/v1/resources) for parameters, [full OpenAPI definition](https://www.bitpont.com/api/v1/openapi.json) for schemas and [usage limits](https://www.bitpont.com/developers/free-access/) before automating reads. For an AI client, [connect to hosted MCP](https://www.bitpont.com/help/ai-agents/connect-bitpont-mcp/) over Streamable HTTP at `https://www.bitpont.com/api/v1/mcp?catalog=full`.

### Open Bitpont in an API client

Choose one method. Reuse an existing connection or request if it already points to the same URL. Keep authentication off for this public read. Do not send wallet addresses or credentials.

| Client | Start here | Check before continuing |
| --- | --- | --- |
| Hoppscotch | [Try the public GET](https://hoppscotch.io/?v=1&method=GET&endpoint=https%3A%2F%2Fwww.bitpont.com%2Fapi%2Fv1%2Fread%2Fgmx.markets) | Use a fresh private window. Confirm the URL below, no auth, no scripts and no extra parameters. Choose **Send**. |
| Glama Inspector | [Search Bitpont’s tools](https://glama.ai/mcp/inspector?servers=%5B%7B%22id%22%3A%22https%3A%2F%2Fwww.bitpont.com%2Fapi%2Fv1%2Fmcp%3Fcatalog%3Dcompact%22%2C%22name%22%3A%22Bitpont%22%2C%22url%22%3A%22https%3A%2F%2Fwww.bitpont.com%2Fapi%2Fv1%2Fmcp%3Fcatalog%3Dcompact%22%7D%5D&tab=tools&tool=bitpont_searchTools) | Verify the Bitpont endpoint and `bitpont_searchTools`. Use `{"query":"gmx.markets","limit":1}`. Look for `bitpont_read_gmx_markets`. This search only returns metadata. |
| Insomnia Desktop | [Import the GMX request](https://app.insomnia.rest/run?curl=curl%20https%3A%2F%2Fwww.bitpont.com%2Fapi%2Fv1%2Fread%2Fgmx.markets) | Sign in to Insomnia, review the cURL import and confirm the GET URL below before choosing **Send**. |
| Bruno | [Fetch one request](https://fetch.usebruno.com/?url=https%3A%2F%2Fraw.githubusercontent.com%2Fbitpont%2Fbitpont%2Fmain%2Fdocs%2FGMX.openapi.json&type=openapi) | Import the [read-only OpenAPI file](GMX.openapi.json). If prompted for a server, use `https://www.bitpont.com/api/v1`. Inspect the resolved URL before sending. |
| Insomnia MCP | [Open the hosted endpoint](https://app.insomnia.rest/run?mcp=https%3A%2F%2Fwww.bitpont.com%2Fapi%2Fv1%2Fmcp%3Fcatalog%3Dfull) | Confirm `https://www.bitpont.com/api/v1/mcp?catalog=full` and Streamable HTTP. Choose **Connect** and inspect the tools. |

The REST request is `GET https://www.bitpont.com/api/v1/read/gmx.markets`. The [single-operation specification](https://raw.githubusercontent.com/bitpont/bitpont/main/docs/GMX.openapi.json) includes only this public request. Review [the complete API](https://www.bitpont.com/api/v1/openapi.json) for other operations. The import links pass the public request, file URL or server address to the selected client’s website.

Glama may relay inputs to the server through its proxy. For a live metadata check on the compact connection (`https://www.bitpont.com/api/v1/mcp?catalog=compact`), select `bitpont_getTool` and supply `{"name":"bitpont_read_gmx_markets"}`. Expect `gmx.markets`, method `GET`, scope `discovery:read` and public read-only access. Stop if those checks fail. For a live lookup, approve only this call to `bitpont_callTool`.

```json
{"name":"bitpont_read_gmx_markets","arguments":{}}
```

Look for the same Arbitrum market addresses as the REST response. Timestamps and amounts can change between calls. Keep approvals enabled for any further operations.

[Insomnia import guide](https://developer.konghq.com/insomnia/run-in-insomnia/) · [Bruno import guide](https://docs.usebruno.com/git-integration/embed-bruno-collection) · [Bitpont MCP setup](https://www.bitpont.com/help/ai-agents/connect-bitpont-mcp/)

### Chart GMX open interest

[Open the chart in Vega](https://vega.github.io/editor/#/url/vega/N4IgJAzgxgFgpgWwIYgFwhgF0wBwqgegIDc4BzJAOjIEtMYBXAI0poHsDp5kTykSAbJQBWENgDsQAGhAB3GgBN6aAMwBOAAwz4NMljQBGA1pA4kChTXFlDAVhmY6AGzhpQmOAA9MaEAHEAWQANAAI2HDhxEKsPACc4CEwwqIBBWKY6WIYEaRAAMwlMAGUaAC9XVAMADhkkcVg2WN9EpFifGQhmR0wXADFCkvLDFQ6u5wrQCF1xJCdfF2t6AAoFJEwkJYByJlaITYBKfYB+AG1NlJwcWLZPGmQPEIgYVoSQgHaQorgXKCSkEJ2sRCmDYYQiUQAQnQcIVNlIGJgoP1YvcVmsNpt4uYDicNABdShsJgQOCxUgKFKYKSbADyxNJ5JCAFIAJoAWiZCA5CmZAAlUEyAiEAKoAFQAwgc8agzkV1i4wkCGDNiEgaE4kEwFat1iEYIoFJFKCEAErfNjmYGgzCxACeISQFCslE2eJAAF93TIdSgZaAZggKiAsQpcgxYnN0FhcPgiLJ45QMrhCpQoGwEAQkDgaCQDAQQwQyAhPJRkLEANZwTAQD1Sf1IQO+QE1jpscNQIMh3I2uoQAootAndy2iK+PLquK5LxXXw67KUFoeAC8K82SFV6s1Lk2ADId3OEJQ8vEnuIEhAV0vNkSSWS4ApdzuaBAAHLZJiktGYec3hn3yn7HuB6EvSd4UpgAB8GhAWs84+jB36Hj6lBnpgsiNOWl5rukmTZI+z5pLESC2l+cHoqWrSVtW+y1sOo7oHkGrYJEuTjt8Cg1jKIDIWWVE1nitScScIA5HiXp0UG45OJOMjTk06DAQgCHzoe65qhqWpwJeNoMHAe6kYeh6KFhVYwJsAA+5mKawChYUwiIHLRICYCOkmNAgDAalOngzugIJvggH6xAZpaUE4EhkAAkuIcQJJgNGCfMTkufR+TuZ5KCyT58nOWwAVBSFh5PI0mDRbFiQJSASCcSANbic5rljhOpLeb5IDPgAarMighU4gFPhAXVOD1wEQP1wFOBBS7QfusFFVNM3Pr0Vh0HAvUANSjeNc1hZtO0QFByWNQx6VeVlbUMJcn7WYo+zrZsBDCkUAAimy5NVvhmDQTT1SlbkohlrU5Zs0Z4IQBDxrIibQimaYZhEsR4JmOE6Rmmx7YhoWKPdBBvYl6DhnMv3HWlTihjIbFk0JIBzB0IBiXWDWpf2HlnSAcmzjtqpOLpBAbVt701U8LxHczp2Zez2W+CFla2lhTibEcmwADIRSEmyoJsRQwCV6t3SzawhcL8TUpQBhMo5+M05q3wemJAm1VAswJIO9aNugvFVt2JM7OI5PcemaqSKgoA+k2uysTQ7GfWqP0yER1hBjoejtKY5iWNYaAaJQABMBjug7SCeC7fogI0UcxfMcB5Kn0DO74nupwogdWGgeSzCSDg0FA5ace3Tid9bH5OP0MWDBUBgjEP3wAArp1YNioFUBcyLxQkSb48S-Kx1w5CH3HouHsR1bJ9RsIabggJdOoTCAniX1MZAzJGB+Y7L8ubCERwhBoISoCE8glAwAAFRLAMGyUazx4g0S9HIRQyh96P2fr4QB9BgGQJFrA20D8nYuAbpRL2FMo5kxjt9WsGA4C6H0Ig3BQZG65F9qGSosCpKRkmNMWYnM35wDlquBWSsADEGgNACGegAdjERrTYAixHPQACxyKqL0N6sCoDhjEPJUA3NdKfTYDEFqsCYDxDyJfSmTCr4RnISCNg0kaA4FMcQ8xGlbaek9IzP6vgPDeFyPooivwaCkDbh3OAFNd6XzDugZs5DIhpgvvva+axb730QRwl+qCQEyx4R-L+IQMHxAIDnP+IRwF5LgAUmBMhsE0Prh7AhqczGkKaDIRhWdKC2FgV4nwKSn6cIUvtKBcAAA82cc5yJyZsT+-8Jo2yJkQpwbCQDaKDLIfUHhyEFDHmUW+SzhiwJ2CSYaZ5L47I9gaPBsDupP2ObMHR6AOwxQMa4sSQA/view) or load [GMX.vega.json](GMX.vega.json) into a Vega 6 client. The chart requests one public snapshot on load. Check the UTC observation time and reload to refresh.

For each BTC or ETH market on Arbitrum, the chart divides each side’s open interest by the sum of both sides. Percentages are approximate. Use the original decimal strings for exact calculations. The chart hides incomplete or stale responses and skips unavailable markets and zero totals. Select a bar to open [BTC](https://www.bitpont.com/perps/arbitrum/btc/) or [ETH](https://www.bitpont.com/perps/arbitrum/eth/) on Bitpont.

### Read the GMX market list

Open the [public GMX response](https://www.bitpont.com/api/v1/read/gmx.markets) in a browser or run this command to include the HTTP headers.

```sh
curl -fsS -D - https://www.bitpont.com/api/v1/read/gmx.markets
```

If the server returns HTTP 429, curl exits with an error. Read `Retry-After` in the printed headers and wait before trying again.

On HTTP 200, check `state` before reading the market list. This excerpt shows one market from an available response. The list and its order can change.

```json
{
  "state": "available",
  "data": {
    "network": "arbitrum",
    "markets": [
      {
        "symbol": "ETH/USD [WETH-USDC]",
        "address": "0x70d95587d40a2caf56bd97485ab3eec10bee6336"
      }
    ]
  }
}
```

Use `data.network` and the market's `address` together to distinguish markets that share a symbol.

Use `observedAt` to judge freshness. `cachedAt`, when present, records when Bitpont cached the result. `servedAt` records when Bitpont sent the response. Label `partial` or `stale` results and keep missing values distinct from zero.

See [public access and limits](https://www.bitpont.com/developers/free-access/) and [response states](https://www.bitpont.com/developers/errors/).

<details>
<summary>Use a Pipedream workflow to save a GMX snapshot without rounding</summary>

Add a [Node.js step](https://pipedream.com/docs/workflows/building-workflows/code/nodejs) named `gmx` after a schedule trigger. Paste the following code and test the step once. It makes one public request and returns available markets with their raw open-interest values.

```js
export default defineComponent({
  async run() {
    const response = await fetch("https://www.bitpont.com/api/v1/read/gmx.markets", {
      signal: AbortSignal.timeout(15000)
    });
    if (response.status === 429) {
      const wait = response.headers.get("Retry-After") ?? "unspecified";
      throw new Error("Rate limited. Retry-After: " + wait);
    }
    if (!response.ok) throw new Error("HTTP " + response.status);

    const { state, observedAt, data } = await response.json();
    if (state !== "available" || !Number.isSafeInteger(observedAt) ||
        !data?.network || !Array.isArray(data.markets)) {
      throw new Error("No usable GMX snapshot. State: " + state);
    }
    const rows = data.markets.filter(m => m.available === true).map(m => {
      const amounts = [m.longInterest, m.shortInterest];
      if (!m.address || !amounts.every(v => typeof v === "string" && /^\d+$/.test(v))) {
        throw new Error("Missing market address or invalid open interest");
      }
      return {
        network: data.network, address: m.address, symbol: m.symbol,
        longInterest: m.longInterest, shortInterest: m.shortInterest
      };
    });
    return { observedAt, rows };
  }
});
```

Read `steps.gmx.$return_value.rows` in the next step. For each row, use the network, address and the snapshot’s `observedAt` as a unique key. Store both interest fields as text. Converting a 37-digit integer to a JavaScript `Number` can silently change its last digits.

A partial or stale snapshot stops the step. An empty `rows` array means no markets passed the availability check. Keep the last good snapshot and its timestamp in either case. On HTTP 429, respect `Retry-After` before running again.

</details>

### Inspect bridge tools with MCP

[Connect your MCP client to Bitpont.com](https://www.bitpont.com/help/ai-agents/connect-bitpont-mcp/) using Streamable HTTP. The full catalogue uses `https://www.bitpont.com/api/v1/mcp?catalog=full` with `bitpont_findTools` and `bitpont_describeTool`. For this compact example set the URL to `https://www.bitpont.com/api/v1/mcp?catalog=compact` and run `tools/list` after initialization. The two discovery tools below inspect bridge permissions without requesting a quote. Keep approval enabled for dispatch.

**1. Find the tool.** Send the following request through the connected client. The client supplies the JSON-RPC envelope. If it has a tool picker, select the tool in `params.name` and paste only the `arguments` object.

```json
{
  "method": "tools/call",
  "params": {
    "name": "bitpont_searchTools",
    "arguments": { "query": "bridgeQuote" }
  }
}
```

**2. Check the exact name.** Look for `bitpont_bridgeQuote` in the returned `tools` array. If it appears, use that name to request its schema.

```json
{
  "method": "tools/call",
  "params": {
    "name": "bitpont_getTool",
    "arguments": { "name": "bitpont_bridgeQuote" }
  }
}
```

**3. Inspect the result.** In the raw MCP response, look under `result.structuredContent`. Some clients display the tool result directly.

| Field | What to check |
| --- | --- |
| `inputSchema.required` | Read the full list of required inputs, including `sourceChain` and `destinationChain`. |
| `scope` | The bridge quote tool reports `quotes:read`. |
| `publicAccess` | Check whether the tool currently allows public access. |

Stop here. These calls only retrieve metadata. They do not request a quote or call `bitpont_callTool`.

**Using a browser?** Open the [bridge tools demo](https://www.bitpont.com/help/ai-agents/connect-bitpont-mcp/#field-example) and select **Run this public read**. This separate REST search shows up to five matches. Compare `mcp` and `path` on the same entry in `data.items`. The specific bridge quote tool may fall outside those five results.

To list bridge operations, connect to `https://www.bitpont.com/api/v1/mcp?product=bridge` over Streamable HTTP. See the [hosted MCP guide](https://www.bitpont.com/help/ai-agents/connect-bitpont-mcp/) for other products.

## Work with quotes and receipts

### Review a payment with hosted MCP

Connect over Streamable HTTP to `https://www.bitpont.com/api/v1/mcp?catalog=full` without a product filter. After initialization, use `prompts/list` to see the hosted prompts. For [field guidance](https://www.bitpont.com/help/ai-agents/#hosted-finance), send only the prompt name.

```json
{"jsonrpc":"2.0","id":1,"method":"prompts/get","params":{"name":"bitpont_check_funding"}}
```

| If you need to | Choose this prompt | Review |
| --- | --- | --- |
| Check a deposit | `bitpont_check_funding` | Compare native USDC, its network and contract or mint with the receiver’s instructions. |
| Compare costs | `bitpont_compare_costs` | Match the inputs, minimum received and costs paid separately. Count each fee once. |
| Check available funds | `bitpont_payment_readiness` | Allow for reserves, unsettled obligations and gas in the native token. |
| Recover an interrupted attempt | `bitpont_transaction_recovery` | Use the original execution record. A missing receipt never authorizes a retry. |

These four prompts require the hosted connection. They return guidance and cannot authorize a trade or establish a payment. Keep secrets, wallet details and private records out of prompts. Stop if a prompt is missing or the server is unavailable.

For a supported swap, [verify the receipt](https://www.bitpont.com/help/ai-agents/verified-swap-receipts/) in the original workspace. Match the fee recipient and asset. Count revenue only when `fee.state` is `verified` and `fee.receivedAmount` is present. For bridges, verify fee collection separately from delivery.

### Check fees before wallet approval

1. Request a fresh quote through the [Bitpont API](https://www.bitpont.com/developers/api-reference/) or [hosted MCP](https://www.bitpont.com/help/ai-agents/connect-bitpont-mcp/). Use the [terms for the selected route](https://www.bitpont.com/fees/). Fee rates and the asset charged can vary by product, network and provider.
2. Show the minimum received, any Bitpont fee and separate network or provider costs. A direct deBridge quote already includes the Bitpont fee in its output estimate. Subtracting the fee again would count it twice.
3. Compare the prepared action with the quote before asking the wallet owner to sign. If the quote expires, required fee details are missing, or the route, recipient or fees change, stop and review a fresh quote.
4. After submission, [recover the original execution](https://www.bitpont.com/developers/agent-recovery/). Check the actual outcome and fee separately.

### Check the original execution on Bitpont

Inspect the capability using `bitpont_describeTool` in full mode or `bitpont_getTool` in compact mode. Keep approvals enabled for direct calls and compact dispatch. Use a trusted client in the original workspace for private lookups. Keep workspace credentials out of prompts and URLs.

| Task | On Bitpont.com | Hosted MCP |
| --- | --- | --- |
| Check a proposed workflow | [Validate inputs](https://www.bitpont.com/help/ai-agents/validate-agent-workflows/) | Inspect `bitpont_checkWorkflow`. Require `executed: false` and check each step. |
| Read an execution receipt | [Portfolio Activity](https://www.bitpont.com/portfolio/activity/#portfolioSwapReceipt) | Use `bitpont_tradeReceipt` with the original execution ID. |
| Check a Jupiter or fee-bearing KyberSwap fill | [Verify the swap receipt](https://www.bitpont.com/help/ai-agents/verified-swap-receipts/) | Use `bitpont_swapReceipt`. Compare attributable `actualOutput` and `minimumOutput` in the same asset and units. |
| Track a direct deBridge transfer | [Bridge activity](https://www.bitpont.com/bridge/#bridgeHistory) | Use `bitpont_bridgeStatus` for the original order and source transaction. Check fee progress separately with `bitpont_bridgeFeeFollow`. |

For a swap, verify the fee token and recipient. Record the received fee only if `fee.state` is `verified` and `fee.receivedAmount` is present. For bridges, destination delivery can precede fee collection. If evidence is missing, keep the status unresolved and refresh the original receipt.

### Preview a swap in Hermes Agent

Review the [current Bitpont plugin](https://github.com/bitpont/agent-skills/tree/main/plugins/bitpont) and its [network permissions](https://github.com/bitpont/agent-skills/tree/main/plugins/bitpont#network-and-permissions). Follow the install instructions for the revision you reviewed. Enable the plugin if desired and start a new chat.

> Quote 10 USDC to SOL using Bitpont. Show the estimated output, minimum, fee source and review link.

The request shares the token pair, amount and 50 basis point slippage setting with Bitpont. The link opens the pair only. Re-enter the amount and review a fresh quote and [fees](https://www.bitpont.com/fees/) before any wallet approval. The plugin cannot sign or submit a transaction.

### Inspect a swap quote and its fee

[Open SOL to USDC on Bitpont](https://www.bitpont.com/swap/sol/usdc/?utm_source=github&utm_medium=guide&utm_campaign=guide&utm_content=sol-usdc) and enter `0.01` SOL. To inspect the fields directly, request one estimate from the hosted API. This example needs curl and a POSIX shell. It sends no wallet details and does not place an order.

```sh
curl -fsS https://www.bitpont.com/api/v1/agent/swap/solana/quote \
  -H 'Content-Type: application/json' \
  --data '{
    "inputMint": "So11111111111111111111111111111111111111112",
    "outputMint": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
    "amount": "10000000",
    "slippageBps": 50
  }'
```

The input uses lamports. `10000000` is 0.01 SOL and `50` basis points is 0.5% slippage. These are sample inputs.

- Check `state` is `available`, `data.submitted` is `false` and the returned mints match the request. Stop on an error or missing data.
- Divide `data.outAmount` and `data.minOut` by 1,000,000 to display USDC. The first is an estimate. The second is the minimum for that quote.
- Read `data.fee.mint` before converting `data.fee.amount`. Check `data.fee.side`, `data.fee.amountSource` and `data.feeReady` against the [fee guide](https://www.bitpont.com/fees/). A missing amount is unknown. A ready collection account cannot prove settlement.

[Compare the same inputs over hosted MCP](MARKETS.md#sol-swap) or [review the public request fields](https://www.bitpont.com/help/ai-agents/swaps-and-limit-orders/#field-example). Two estimates requested at different times can differ. For a public sample, inspect [Base route observations](https://www.bitpont.com/api/v1/agent/discovery/swap-observations?network=base). Check the observation window and `coverage`. Zero attempts give no success rate. Missing settlement coverage leaves delivered amounts and fee collection unknown.

For a production integration, [discuss access and settlement requirements with Bitpont](https://www.bitpont.com/business/?utm_source=github&utm_medium=guide&utm_campaign=partners).

### Check a Solana swap receipt

Open [Portfolio Activity](https://www.bitpont.com/portfolio/activity/#portfolioSwapReceipt) in the original Bitpont workspace. In **Trade receipt**, enter the execution ID for the Jupiter swap and choose **Check receipt**. If the response was interrupted, use the [recovery guide](https://www.bitpont.com/developers/agent-recovery/#next-action) before considering another submission.

Match the transaction, wallet and token accounts to the reviewed order. Check finality and compare attributable `actualOutput` with `minimumOutput` in the same token’s base units. A balance change can include other movements. Leave missing output unknown.

Inspect `bitpont_swapReceipt` with `bitpont_describeTool` in full mode or `bitpont_getTool` in compact mode before using an authorized client. Keep identifiers, workspace secrets and receipts out of public prompts. Follow the [verification guide](https://www.bitpont.com/help/ai-agents/verified-swap-receipts/) to check the fee recipient, token, verified status and received amount separately.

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

## Try an example in your browser

[Compare a live swap](https://www.bitpont.com/swap/sol/usdc/) or [track a bridge transfer](https://www.bitpont.com/bridge/#bridgeHistory) on Bitpont.com. To send users to an exact market from a website, copy the pair URL, such as [USDC to ETH on Base](https://www.bitpont.com/swap/base/usdc/eth/). Keep amounts, wallet addresses and private workspace identifiers out of that link.

[Check an execution receipt](https://www.bitpont.com/portfolio/activity/#portfolioSwapReceipt) or [review a direct bridge transfer](https://www.bitpont.com/help/ai-agents/cross-chain-bridge/). For a public coverage check, inspect `bitpont_swapRouteObservations` with `bitpont_getTool`. Aggregate statistics cannot verify an individual trade.

<a name="run-a-project-locally"></a>

## Test an integration

| Goal | Start here |
| --- | --- |
| Check client behavior before a live trade | [Bitpont Sandbox](https://github.com/bitpont/sandbox) · [Recover a live operation](https://www.bitpont.com/developers/agent-recovery/) |
| Read GMX market identities | [JavaScript and TypeScript](https://github.com/bitpont/sdk-js) or [Python](https://github.com/bitpont/sdk-python) |
| Embed a swap or bridge on a website | [Try Widget Studio on Bitpont.com](https://www.bitpont.com/developers/widgets/) · [Widget and relay setup](https://github.com/bitpont/integrations/blob/main/PARTNERS.md) · [Reuse terms](https://github.com/bitpont/integrations/blob/main/LICENSE) |
| Request SOL and USDC quotes in a chat | [Hermes Agent plugin](#preview-a-swap-in-hermes-agent) |
| Inspect a tool's access requirements | [Check a tool on Bitpont.com](https://www.bitpont.com/help/ai-agents/connect-bitpont-mcp/#field-example) · [Hosted MCP setup](https://www.bitpont.com/help/ai-agents/connect-bitpont-mcp/) |
| Compare a verified output with the swap minimum | [Solana receipt](#check-a-solana-swap-receipt) |
| Export market observations | [Pipedream and CSV examples](https://github.com/bitpont/examples) |
| Compare order-book depth with a swap estimate | [Hummingbot replay](https://github.com/bitpont/hummingbot-quote-comparison) |
| Compare reported and received swap amounts | [Hosted receipt guide](https://github.com/bitpont/fill-check) · [Check a receipt](https://www.bitpont.com/portfolio/activity/#portfolioSwapReceipt) |
| Resolve ambiguous token symbols | [Bitpont network catalogue](https://www.bitpont.com/swap/networks/) |
| Check a quote against the original execution | [Portfolio Activity](https://www.bitpont.com/portfolio/activity/#portfolioSwapReceipt) |
| Investigate an incomplete transfer | [Bridge Monitor](https://github.com/bitpont/bridge-monitor) · [Recover an operation](https://www.bitpont.com/developers/agent-recovery/#next-action) |
| Check proposed inputs without executing the plan | [Workflow validation](https://www.bitpont.com/help/ai-agents/validate-agent-workflows/) |

Use the [GitHub profile](https://github.com/bitpont#try-bitpont) for client setup. Keep sandbox checks separate from live operations. A test result cannot authorize a trade or prove fee collection.
