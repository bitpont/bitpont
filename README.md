<p align="center">
  <a href="https://www.bitpont.com/"><img src="https://raw.githubusercontent.com/bitpont/bitpont/main/assets/hero.webp" alt="Bitpont — Onchain finance. On your terms." width="100%"></a>
</p>

<p align="center">
  <strong>Onchain finance for humans and AI agents</strong><br>
  Trade, borrow and manage positions across networks with your own wallet.
</p>

<p align="center">
  <a href="https://www.bitpont.com/"><strong>Open Bitpont</strong></a> ·
  <a href="https://www.bitpont.com/developers/"><strong>Developers</strong></a> ·
  <a href="https://www.bitpont.com/telegram/"><strong>Telegram</strong></a>
</p>

<p align="center">
  <a href="https://www.bitpont.com/swap/"><img src="https://raw.githubusercontent.com/bitpont/bitpont/main/assets/swap.webp" alt="Swap tokens" width="32%"></a>
  <a href="https://www.bitpont.com/bridge/"><img src="https://raw.githubusercontent.com/bitpont/bitpont/main/assets/bridge.webp" alt="Bridge assets" width="32%"></a>
  <a href="https://www.bitpont.com/earn/"><img src="https://raw.githubusercontent.com/bitpont/bitpont/main/assets/earn.webp" alt="Earn markets" width="32%"></a>
</p>

<p align="center">
  <a href="https://www.bitpont.com/derivatives/">Derivatives</a> ·
  <a href="https://www.bitpont.com/liquidity/">Liquidity</a> ·
  <a href="https://www.bitpont.com/portfolio/">Portfolio</a> ·
  <a href="https://www.bitpont.com/fees/">Fees</a>
</p>

## Build with Bitpont

**What happens if a trade goes through but the response never arrives?** Run the [sandbox demo](https://github.com/bitpont/sandbox#recover-a-lost-response) to recover the original receipt without sending a second transaction. All six scenarios run locally over REST and MCP with simulated funds.

| Start with | What you can build |
| :--- | :--- |
| [JavaScript & TypeScript](https://github.com/bitpont/sdk-js) · [Python](https://github.com/bitpont/sdk-python) | Build a market browser using public data and precise asset identifiers. |
| [MCP server](https://github.com/bitpont/mcp-server) · [Agent skills](https://github.com/bitpont/agent-skills) | Let an agent inspect bridge requirements or compare GMX open interest. |
| [Pipedream & CSV](https://github.com/bitpont/examples) | Schedule snapshots and preserve every digit when exporting amounts. |
| [Hummingbot](https://github.com/bitpont/hummingbot-quote-comparison) | Compare a swap estimate with bids for 1 SOL and 10 SOL, including fees. |

## Try Bitpont

No API key or wallet needed. [Open live GMX markets](https://www.bitpont.com/api/v1/read/gmx.markets) or choose a walkthrough.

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
  <a href="https://www.bitpont.com/business/">For business</a>
</p>
