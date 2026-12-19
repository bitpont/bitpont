<p align="center">
  <a href="https://www.bitpont.com/?utm_source=github&amp;utm_medium=profile&amp;utm_campaign=cover"><img src="https://raw.githubusercontent.com/bitpont/bitpont/main/assets/hero.webp" alt="Bitpont — Onchain finance. On your terms." width="100%"></a>
</p>

<p align="center">
  <strong>Onchain finance for humans and AI agents</strong><br>
  Compare quotes, move assets across networks and manage positions with your own wallet.
</p>

<p align="center">
  <a href="https://www.bitpont.com/?utm_source=github&amp;utm_medium=profile&amp;utm_campaign=open"><strong>Open Bitpont</strong></a> ·
  <a href="https://bitpont.github.io/bitpont/"><strong>Demos</strong></a> ·
  <a href="https://www.bitpont.com/developers/?utm_source=github&amp;utm_medium=profile&amp;utm_campaign=developers"><strong>Developers</strong></a> ·
  <a href="https://www.bitpont.com/telegram/?utm_source=github&amp;utm_medium=profile&amp;utm_campaign=telegram"><strong>Telegram</strong></a>
</p>

<p align="center">
  <a href="https://www.bitpont.com/swap/?utm_source=github&amp;utm_medium=profile&amp;utm_campaign=swap"><img src="https://raw.githubusercontent.com/bitpont/bitpont/main/assets/swap.webp" alt="Swap tokens" width="32%"></a>
  <a href="https://www.bitpont.com/bridge/?utm_source=github&amp;utm_medium=profile&amp;utm_campaign=bridge"><img src="https://raw.githubusercontent.com/bitpont/bitpont/main/assets/bridge.webp" alt="Bridge assets" width="32%"></a>
  <a href="https://www.bitpont.com/earn/?utm_source=github&amp;utm_medium=profile&amp;utm_campaign=earn"><img src="https://raw.githubusercontent.com/bitpont/bitpont/main/assets/earn.webp" alt="Earn markets" width="32%"></a>
</p>

<p align="center">
  <a href="https://www.bitpont.com/derivatives/">Derivatives</a> ·
  <a href="https://www.bitpont.com/liquidity/">Liquidity</a> ·
  <a href="https://www.bitpont.com/portfolio/">Portfolio</a> ·
  <a href="https://www.bitpont.com/fees/">Fees</a>
</p>

## What actually settled?

[**Try the demos**](https://bitpont.github.io/bitpont/) in your browser. Fill Check replays two public swaps. Route Benchmark and Bridge Monitor use simulated examples. No wallet or API key needed.

<a href="https://bitpont.github.io/bitpont/fill-check/"><picture><source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/bitpont/bitpont/main/assets/fill-check-small.svg"><img src="https://raw.githubusercontent.com/bitpont/bitpont/main/assets/fill-check.svg" width="100%" alt="Fill Check — Compare the Base receipt with the reported USDC output"></picture></a>

<a href="https://bitpont.github.io/bitpont/route-benchmark/"><picture><source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/bitpont/bitpont/main/assets/route-benchmark-small.svg"><img src="https://raw.githubusercontent.com/bitpont/bitpont/main/assets/route-benchmark.svg" width="100%" alt="Route Benchmark — Change costs to compare a quote with the settlement"></picture></a>

<a href="https://bitpont.github.io/bitpont/bridge-monitor/"><picture><source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/bitpont/bitpont/main/assets/bridge-monitor-small.svg"><img src="https://raw.githubusercontent.com/bitpont/bitpont/main/assets/bridge-monitor.svg" width="100%" alt="Bridge Monitor — Follow a partial transfer through delivery or refund"></picture></a>

**Code and offline downloads**  ·  [Fill Check](https://github.com/bitpont/fill-check)  ·  [Route Benchmark](https://github.com/bitpont/route-benchmark)  ·  [Bridge Monitor](https://github.com/bitpont/bridge-monitor)

[Reproduce the two receipts](https://github.com/bitpont/defi-datasets) or [inspect a live SOL to USDC quote and its fee](https://github.com/bitpont/bitpont/blob/main/docs/DEVELOPERS.md#inspect-a-swap-quote-and-its-fee).

## Build with Bitpont

**What happens if a trade goes through but the response never arrives?** Run the [sandbox demo](https://github.com/bitpont/sandbox#recover-a-lost-response) to recover the original receipt without sending a second transaction. All six scenarios run locally over REST and MCP with simulated funds.

| Start with | What you can build |
| :--- | :--- |
| [JavaScript & TypeScript](https://github.com/bitpont/sdk-js) · [Python](https://github.com/bitpont/sdk-python) | Build a market browser using public data and precise asset identifiers. |
| [Partner Kit](https://github.com/bitpont/integrations/releases/latest) · [Integration guide](https://github.com/bitpont/integrations/blob/main/PARTNERS.md) | Embed swap and bridge widgets and run the quote relay on your own server. |
| [Hermes Agent plugin](https://github.com/bitpont/agent-skills/tree/v0.2.0/plugins/bitpont) | Ask for a SOL or USDC swap estimate, see the minimum and fee, then open the pair for wallet review. |
| [MCP server](https://github.com/bitpont/mcp-server) · [Agent skills](https://github.com/bitpont/agent-skills) | Let an agent inspect bridge requirements or compare GMX open interest. |
| [Solana starter](https://github.com/bitpont/bitpont/blob/main/docs/DEVELOPERS.md#check-a-solana-swap-receipt) | Compare a USDC account balance change with the swap minimum in a new `create-solana-dapp` project. |
| [Pipedream & CSV](https://github.com/bitpont/examples) | Schedule snapshots and preserve every digit when exporting amounts. |
| [Hummingbot](https://github.com/bitpont/hummingbot-quote-comparison) | Compare a swap estimate with bids for 1 SOL and 10 SOL, including fees. |
| [Token identity](https://github.com/bitpont/token-identity) | Resolve duplicate symbols by network and contract. |
| [Transaction recovery](https://github.com/bitpont/transaction-recovery) | Reconcile an interrupted operation with the original receipt. |
| [Agent benchmark](https://github.com/bitpont/agent-benchmark) | Test recorded agent decisions against 12 failure scenarios. |

**Building a wallet or trading app?** [Explore partner integrations](https://www.bitpont.com/business/?utm_source=github&utm_medium=profile&utm_campaign=partners) for quotes, wallet approvals and settlement updates. Check [fees by route](https://www.bitpont.com/fees/) before you transact.

## Try Bitpont

Start without an API key or wallet. [Review a SOL to USDC quote](https://www.bitpont.com/swap/sol/usdc/?utm_source=github&utm_medium=profile&utm_campaign=profile&utm_content=sol-usdc), [open live GMX markets](https://www.bitpont.com/api/v1/read/gmx.markets) or choose a walkthrough.

<details>
<summary><strong>Read market data with curl</strong></summary>

Run this public request.

```sh
curl -fsS https://www.bitpont.com/api/v1/read/gmx.markets
```

Check `state` and `observedAt` before using the data. Identify markets by network and address. The [walkthrough](https://github.com/bitpont/bitpont/blob/main/docs/DEVELOPERS.md#read-the-gmx-market-list) shows how to keep large amounts precise.

</details>

<details>
<summary><strong>Install the JavaScript or Python SDK</strong></summary>

Use Node.js 24+ or Python 3.10+.

```sh
npm install https://github.com/bitpont/sdk-js/releases/download/v0.1.0/bitpont-sdk-0.1.0.tgz
```

```sh
python -m pip install https://github.com/bitpont/sdk-python/releases/download/v0.1.0/bitpont_sdk-0.1.0-py3-none-any.whl
```

</details>

<details>
<summary><strong>Connect an AI agent over MCP</strong></summary>

For clients that accept a remote MCP URL in `mcpServers`, use this Streamable HTTP configuration.

```json
{
  "mcpServers": {
    "bitpont": { "url": "https://www.bitpont.com/api/v1/mcp" }
  }
}
```

Ask your agent to [inspect the bridge quote schema](https://github.com/bitpont/bitpont/blob/main/docs/DEVELOPERS.md#inspect-bridge-tools-with-mcp) and stop before requesting a quote. Review permissions before enabling actions.

</details>

<details>
<summary><strong>Run all six sandbox scenarios</strong></summary>

Run the [sandbox](https://github.com/bitpont/sandbox) locally with Node.js 24.2+. No blockchain connection or real funds are involved.

```sh
git clone https://github.com/bitpont/sandbox.git
cd sandbox
node examples/lost-response.mjs
node bitpont-practice.mjs --check
```

The demo simulates a dropped acknowledgement. Watch the client find the original request and match its transaction hash without submitting again. The self-test runs all six scenarios over REST and MCP.

</details>

[API reference](https://www.bitpont.com/developers/api-reference/) · [Free access and limits](https://www.bitpont.com/developers/free-access/) · [Partner guide](https://github.com/bitpont/bitpont/blob/main/docs/PARTNERSHIPS.md)

## Contribute and get help

Choose a first issue in [bridge recovery](https://github.com/bitpont/sandbox/issues/1), [market snapshots](https://github.com/bitpont/examples/issues/1) or [Python pagination](https://github.com/bitpont/sdk-python/issues/1).

[Documentation feedback](https://github.com/bitpont/bitpont/issues/new/choose) · [Support](https://github.com/bitpont/bitpont/blob/main/SUPPORT.md) · [Private security reporting](https://github.com/bitpont/bitpont/blob/main/SECURITY.md)

Review [risks](https://www.bitpont.com/risks/) before using a wallet. Keep keys, seed phrases and private transaction details out of GitHub. Each public integration has its own license. Bitpont's application and backend remain proprietary.

---

<p align="center">
  <a href="https://www.bitpont.com/">bitpont.com</a> ·
  <a href="https://x.com/bitpont">X</a> ·
  <a href="https://t.me/bitpont">Community</a> ·
  <a href="https://www.bitpont.com/business/?utm_source=github&amp;utm_medium=profile&amp;utm_campaign=partners">For business</a>
</p>
