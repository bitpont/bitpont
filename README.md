<p align="center">
  <a href="https://www.bitpont.com/?utm_source=github&amp;utm_medium=profile&amp;utm_campaign=cover"><img src="https://raw.githubusercontent.com/bitpont/bitpont/main/assets/hero.webp" alt="Bitpont — Onchain finance. On your terms." width="100%"></a>
</p>

<p align="center">
  <strong>Check a swap, look up a market or connect an AI agent to Bitpont.</strong><br>
  <a href="https://www.bitpont.com/swap/sol/usdc/?utm_source=github&amp;utm_medium=profile&amp;utm_campaign=swap"><strong>Try SOL to USDC</strong></a> ·
  <a href="https://www.bitpont.com/help/ai-agents/connect-bitpont-mcp/?utm_source=github&amp;utm_medium=profile&amp;utm_campaign=mcp"><strong>Connect MCP</strong></a> ·
  <a href="https://www.bitpont.com/help/ai-agents/?utm_source=github&amp;utm_medium=profile&amp;utm_campaign=api_try#agent-try"><strong>Run an API request</strong></a> ·
  <a href="https://www.bitpont.com/business/?utm_source=github&amp;utm_medium=profile&amp;utm_campaign=partners#partner-start"><strong>Integrate Bitpont</strong></a>
</p>

## Try Bitpont

**Run a live request in your browser.** [Open Bitpont’s API example](https://www.bitpont.com/help/ai-agents/#agent-try), select **Find USDC and ETH swap pairs on Base** and click **Run example**. No install, key or wallet is needed.

Look for `/swap/base/usdc/eth/` in the response. [Open that market on Bitpont.com](https://www.bitpont.com/swap/base/usdc/eth/) and enter an amount to check the current quote, minimum received and fees. The first request only looks up the pair.

**Open a market on mobile.** Tap [SOL to USDC in Phantom](https://phantom.com/ul/browse/https%3A%2F%2Fwww.bitpont.com%2Fswap%2Fsol%2Fusdc%2F%3Futm_source%3Dgithub%26utm_medium%3Dprofile%26utm_campaign%3Dphantom?ref=https%3A%2F%2Fgithub.com%2Fbitpont) or [ETH to USDC in MetaMask](https://link.metamask.io/dapp/www.bitpont.com/swap/ethereum/eth/usdc/) with the app installed. In a regular browser, use [Solana](https://www.bitpont.com/swap/sol/usdc/) or [Ethereum](https://www.bitpont.com/swap/ethereum/eth/usdc/).

<details>
<summary>Scan a market link with your phone</summary>

**Phantom · SOL to USDC on Solana**

<img src="https://raw.githubusercontent.com/bitpont/bitpont/main/assets/phantom-sol-usdc.png" width="195" alt="Open SOL to USDC in Phantom">

**MetaMask · ETH to USDC on Ethereum**

<img src="https://raw.githubusercontent.com/bitpont/bitpont/main/assets/metamask-eth-usdc.png" width="180" alt="Open ETH to USDC in MetaMask">

Check that the page opens on `www.bitpont.com` and shows your intended network and pair. These links only open the market. They carry no amount, recipient or transaction. If an app download page appears, use the browser links above.

</details>

**Try the same lookup with an AI agent.** Follow the [Bitpont setup guide](https://www.bitpont.com/help/ai-agents/connect-bitpont-mcp/), choose Streamable HTTP in your MCP client and paste this URL.

```text
https://www.bitpont.com/api/v1/mcp
```

> Use Bitpont’s read-only `spotPairSearch` to find USDC to ETH on Base. Show the network, both token addresses and the pair path. Stop before requesting a quote.

Keep tool approvals enabled. Compare the returned path with the [browser result](https://www.bitpont.com/help/ai-agents/#agent-try). The [request example](https://github.com/bitpont/mcp-server#try-a-read-only-request) shows the exact arguments.

**Using Gemini CLI?** If you already configured Bitpont, keep your existing connection. Otherwise, review the [connection settings](gemini-extension.json) and install the extension from this public profile.

```sh
gemini extensions install https://github.com/bitpont/bitpont
gemini extensions list
```

Restart Gemini CLI and run `/mcp` to check the connection. Try the Base lookup above and compare the result with [Bitpont’s API example](https://www.bitpont.com/help/ai-agents/#agent-try). The extension connects directly to Bitpont.com. It runs no local server and grants no automatic tool approvals. Review each tool call and keep wallet secrets out of prompts. To remove the extension, run `gemini extensions uninstall bitpont`.

**Use an API client.** [Open the GMX request in Insomnia](https://app.insomnia.rest/run?curl=curl%20https%3A%2F%2Fwww.bitpont.com%2Fapi%2Fv1%2Fread%2Fgmx.markets) · [Fetch in Bruno](https://fetch.usebruno.com/?url=https%3A%2F%2Fraw.githubusercontent.com%2Fbitpont%2Fbitpont%2Fmain%2Fdocs%2FGMX.openapi.json&type=openapi) · [Connect MCP in Insomnia](https://app.insomnia.rest/run?mcp=https%3A%2F%2Fwww.bitpont.com%2Fapi%2Fv1%2Fmcp)

[Review the setup](https://github.com/bitpont/bitpont/blob/main/docs/DEVELOPERS.md#open-bitpont-in-an-api-client) before sending. Insomnia requires sign-in. The public Bitpont read needs no credentials.

**Read market data.** [Open the GMX market list](https://www.bitpont.com/api/v1/read/gmx.markets) or make the same request from a terminal. No API key, SDK or wallet is needed for this read.

```sh
curl -fsS https://www.bitpont.com/api/v1/read/gmx.markets
```

Check `state` and `observedAt` first. When the result is available, look in `data.markets` for each symbol and its contract address. Use the address with `data.network` to distinguish markets that share a symbol.

[API quickstart](https://www.bitpont.com/developers/quickstart/) · [API reference](https://www.bitpont.com/developers/api-reference/) · [Request limits](https://www.bitpont.com/developers/free-access/) · [Read open interest without rounding](https://github.com/bitpont/bitpont/blob/main/docs/DEVELOPERS.md#read-the-gmx-market-list)

**Adding Bitpont to your product?** [Discuss an integration or higher limits](https://www.bitpont.com/business/?utm_source=github&utm_medium=profile&utm_campaign=api_capacity#partner-start). Include the networks, the action your users need and your expected peak requests per minute.

## Use Bitpont.com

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

[Open Bitpont](https://www.bitpont.com/?utm_source=github&utm_medium=profile&utm_campaign=open) · [Telegram](https://www.bitpont.com/telegram/) · [Fees](https://www.bitpont.com/fees/)

## Build with Bitpont

[Developer guide](https://github.com/bitpont/bitpont/blob/main/docs/DEVELOPERS.md) · [Integration options](https://www.bitpont.com/business/) · [Partner guide](https://github.com/bitpont/bitpont/blob/main/docs/PARTNERSHIPS.md)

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
<summary><strong>Browse client libraries and examples</strong></summary>

| Start with | What you can build |
| :--- | :--- |
| [JavaScript & TypeScript](https://github.com/bitpont/sdk-js) · [Python](https://github.com/bitpont/sdk-python) | Build a market browser using public data and precise asset identifiers. |
| [Partner Kit](https://github.com/bitpont/integrations/releases/latest) · [Integration guide](https://github.com/bitpont/integrations/blob/main/PARTNERS.md) | Embed swap and bridge widgets and run the quote relay on your own server. |
| [Hermes Agent plugin](https://github.com/bitpont/agent-skills/tree/v0.2.0/plugins/bitpont) | Ask for a SOL or USDC swap estimate, see the minimum and fee, then open the pair for wallet review. |
| [Connect hosted MCP](https://www.bitpont.com/help/ai-agents/connect-bitpont-mcp/) · [Agent skills](https://github.com/bitpont/agent-skills) | Let an agent inspect bridge requirements or compare GMX open interest. |
| [Solana starter](https://github.com/bitpont/bitpont/blob/main/docs/DEVELOPERS.md#check-a-solana-swap-receipt) | Compare a USDC account balance change with the swap minimum in a new `create-solana-dapp` project. |
| [Pipedream & CSV](https://github.com/bitpont/examples) | Schedule snapshots and preserve every digit when exporting amounts. |
| [Hummingbot](https://github.com/bitpont/hummingbot-quote-comparison) | Compare a swap estimate with bids for 1 SOL and 10 SOL, including fees. |
| [Token identity](https://github.com/bitpont/token-identity) | Resolve duplicate symbols by network and contract. |
| [Transaction recovery](https://github.com/bitpont/transaction-recovery) | Reconcile an interrupted operation with the original receipt. |
| [Agent benchmark](https://github.com/bitpont/agent-benchmark) | Test recorded agent decisions against 12 failure scenarios. |

</details>

## What actually settled?

[Explore three browser demos](https://bitpont.github.io/bitpont/). Fill Check replays historical swaps. Route Benchmark and Bridge Monitor use simulated examples. For current terms, [check a new swap](https://www.bitpont.com/swap/) or [look up a bridge route](https://www.bitpont.com/bridge/).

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

## Contribute and get help

[Documentation feedback](https://github.com/bitpont/bitpont/issues/new/choose) · [Support](https://github.com/bitpont/bitpont/blob/main/SUPPORT.md) · [Private security reporting](https://github.com/bitpont/bitpont/blob/main/SECURITY.md)

Review [risks](https://www.bitpont.com/risks/) before using a wallet. Keep keys, seed phrases and private transaction details out of GitHub. Each public integration has its own license. Bitpont's application and backend remain proprietary.

---

<p align="center">
  <a href="https://www.bitpont.com/">bitpont.com</a> ·
  <a href="https://x.com/bitpont">X</a> ·
  <a href="https://t.me/bitpont">Community</a> ·
  <a href="https://www.bitpont.com/business/?utm_source=github&amp;utm_medium=profile&amp;utm_campaign=partners">For business</a>
</p>
