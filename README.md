<p align="center">
  <a href="https://www.bitpont.com/?utm_source=github&amp;utm_medium=profile&amp;utm_campaign=cover"><img src="https://raw.githubusercontent.com/bitpont/bitpont/main/assets/hero.webp" alt="Bitpont — Onchain finance. On your terms." width="100%"></a>
</p>

<p align="center">
  <strong>Compare a swap, bridge tokens or connect an AI agent to Bitpont.</strong><br>
  <a href="https://www.bitpont.com/swap/sol/usdc/?utm_source=github&amp;utm_medium=profile&amp;utm_campaign=swap"><strong>Try SOL to USDC</strong></a> ·
  <a href="https://www.bitpont.com/help/ai-agents/connect-bitpont-mcp/?utm_source=github&amp;utm_medium=profile&amp;utm_campaign=mcp"><strong>Connect MCP</strong></a> ·
  <a href="https://www.bitpont.com/help/ai-agents/?utm_source=github&amp;utm_medium=profile&amp;utm_campaign=api_try#agent-try"><strong>Try the API</strong></a> ·
  <a href="https://www.bitpont.com/business/?utm_source=github&amp;utm_medium=profile&amp;utm_campaign=partners#partner-start"><strong>Integrate Bitpont</strong></a>
</p>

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

## Try Bitpont

1. [Find USDC and ETH on Base](https://www.bitpont.com/help/ai-agents/#agent-try). Select **Find USDC and ETH swap pairs on Base** and click **Run example**. The public lookup needs no wallet or key.
2. Check the network and token addresses. The result links to [USDC → ETH on Base](https://www.bitpont.com/swap/base/usdc/eth/). Enter the amount you want to compare.
3. Review the estimated output, minimum received and [route fees](https://www.bitpont.com/fees/). Opening a pair does not authorize a trade.

**Comparing USDC yields on Base?** Open [Earn](https://www.bitpont.com/earn/explore/?utm_source=github&utm_medium=profile&utm_campaign=earn_compare), select **Base** and search for **USDC**. If your USDC is on Ethereum, [check how much would arrive on Base](https://www.bitpont.com/bridge/ethereum/usdc/base/usdc/?utm_source=github&utm_medium=profile&utm_campaign=usdc_to_base) and include the transfer cost in your comparison.

<details>
<summary>Open a market in Phantom, MetaMask or Nightly</summary>

**Open a market on mobile.** Pick your wallet or open the same pair on Bitpont.com.

| Network | Open in wallet | Open in browser |
| --- | --- | --- |
| Solana | [Phantom](https://phantom.com/ul/browse/https%3A%2F%2Fwww.bitpont.com%2Fswap%2Fsol%2Fusdc%2F%3Futm_source%3Dgithub%26utm_medium%3Dprofile%26utm_campaign%3Dphantom?ref=https%3A%2F%2Fgithub.com%2Fbitpont) | [SOL to USDC](https://www.bitpont.com/swap/sol/usdc/) |
| Ethereum | [MetaMask](https://link.metamask.io/dapp/www.bitpont.com/swap/ethereum/eth/usdc/) | [ETH to USDC](https://www.bitpont.com/swap/ethereum/eth/usdc/) |
| Sui | [Nightly](https://nightly.app/v1?network=sui&cluster=mainnet&url=https%3A%2F%2Fwww.bitpont.com%2Fswap%2Fsui%2Fsui%2Fusdc%2F) | [SUI to USDC](https://www.bitpont.com/swap/sui/sui/usdc/) |

<details>
<summary>Scan a market link with your phone</summary>

**Phantom · SOL to USDC on Solana**

<img src="https://raw.githubusercontent.com/bitpont/bitpont/main/assets/phantom-sol-usdc.png" width="195" alt="Open SOL to USDC in Phantom">

**MetaMask · ETH to USDC on Ethereum**

<img src="https://raw.githubusercontent.com/bitpont/bitpont/main/assets/metamask-eth-usdc.png" width="180" alt="Open ETH to USDC in MetaMask">

**Nightly · SUI to USDC on Sui**

<img src="https://raw.githubusercontent.com/bitpont/bitpont/main/assets/nightly-sui-usdc.png" width="180" alt="Open SUI to USDC in Nightly">

Check that the page opens on `www.bitpont.com` and shows your intended network and pair. These links only open the market. They carry no amount, recipient or transaction. If an app download page appears, use the browser links above.

</details>

</details>

## Connect an AI agent

[Connect to hosted Bitpont MCP](https://www.bitpont.com/help/ai-agents/connect-bitpont-mcp/) with **Streamable HTTP**. Name the connection `bitpont` and use this server URL.

```text
https://www.bitpont.com/api/v1/mcp
```

Try the same lookup with your agent.

> Find the USDC to ETH pair on Base using Bitpont’s public spotPairSearch. Show the network, both token addresses and the Bitpont link. Stop before requesting a quote.

Keep tool approvals enabled. The lookup is read-only. Other tools can change state or submit transactions. [Check access and limits](https://www.bitpont.com/developers/free-access/) before connecting a wallet.

<details>
<summary>Connect Antigravity CLI or Gemini CLI without the network lookup skill</summary>

**Antigravity CLI.** Check both `agy plugin list` and `agy mcp list`. If neither contains Bitpont, add the hosted endpoint once.

```sh
agy mcp add --type http bitpont https://www.bitpont.com/api/v1/mcp
agy mcp list
```

Check for an enabled HTTP entry. In an Antigravity session, use `/mcp` to check the connection, then try the Base lookup above. The public lookup requires no Bitpont credentials.

**Gemini CLI.** Use this option if you have [supported Gemini CLI access](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/). If you already configured Bitpont, keep your existing connection. Otherwise, review the [connection settings](gemini-extension.json) and install the extension from this public profile.

```sh
gemini extensions install https://github.com/bitpont/bitpont
gemini extensions list
```

Restart Gemini CLI and run `/mcp` to check the connection. Try the Base lookup above and compare the result with [Bitpont’s API example](https://www.bitpont.com/help/ai-agents/#agent-try). The extension connects directly to Bitpont.com. It runs no local server and grants no automatic tool approvals. Review each tool call and keep wallet secrets out of prompts. To remove the extension, run `gemini extensions uninstall bitpont`.

</details>

## Build with Bitpont

[API quickstart](https://www.bitpont.com/developers/quickstart/) · [API reference](https://www.bitpont.com/developers/api-reference/) · [Preview a swap or bridge widget](https://www.bitpont.com/developers/widgets/) · [Discuss a partner integration](https://www.bitpont.com/business/#partner-start)

For a market data example, [open GMX markets on Arbitrum](https://www.bitpont.com/perps/arbitrum/) and compare the market addresses with the [public API response](https://www.bitpont.com/api/v1/read/gmx.markets). The [developer examples](https://github.com/bitpont/bitpont/blob/main/docs/DEVELOPERS.md) cover API clients, quotes and receipts.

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

If a swap appears to time out, [check the original operation](https://www.bitpont.com/developers/agent-recovery/#next-action) before trying again. For Jupiter and KyberSwap, [compare the receipt with the quote](https://www.bitpont.com/help/ai-agents/verified-swap-receipts/). The receipt shows what reached the wallet and which fees were verified.

## Contribute and get help

[Contact Bitpont](https://www.bitpont.com/contact/) · [Documentation feedback](https://github.com/bitpont/bitpont/issues/new/choose) · [Private security reporting](https://github.com/bitpont/bitpont/blob/main/SECURITY.md)

Review [risks](https://www.bitpont.com/risks/) before using a wallet. Keep keys, seed phrases and private transaction details out of GitHub. Each public integration has its own license. Bitpont's application and backend remain proprietary.

---

<p align="center">
  <a href="https://www.bitpont.com/">bitpont.com</a> ·
  <a href="https://x.com/bitpont">X</a> ·
  <a href="https://t.me/bitpont">Community</a> ·
  <a href="https://www.bitpont.com/business/?utm_source=github&amp;utm_medium=profile&amp;utm_campaign=partners">For business</a>
</p>
