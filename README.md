<a name="try-bitpont"></a>
<p align="center">
<a href="https://www.bitpont.com/?utm_source=github&amp;utm_medium=profile&amp;utm_campaign=cover"><picture><source media="(max-width: 980px)" srcset="https://raw.githubusercontent.com/bitpont/bitpont/main/assets/markets-v2/masthead-compact.webp"><img src="https://raw.githubusercontent.com/bitpont/bitpont/main/assets/markets-v2/masthead.webp" width="100%" alt="Open Bitpont to swap, bridge, trade and earn."></picture></a>
</p>

<p align="center">
  <a href="https://www.bitpont.com/swap/networks/?utm_source=github&amp;utm_medium=profile&amp;utm_campaign=networks"><strong>Swap</strong></a> &nbsp;·&nbsp;
  <a href="https://www.bitpont.com/bridge/?utm_source=github&amp;utm_medium=profile&amp;utm_campaign=bridge"><strong>Bridge</strong></a> &nbsp;·&nbsp;
  <a href="https://www.bitpont.com/earn/explore/?utm_source=github&amp;utm_medium=profile&amp;utm_campaign=earn_compare"><strong>Earn</strong></a> &nbsp;·&nbsp;
  <a href="https://www.bitpont.com/derivatives/?utm_source=github&amp;utm_medium=profile&amp;utm_campaign=derivatives"><strong>Derivatives</strong></a>
</p>

<p align="center">
<a href="https://www.bitpont.com/help/ai-agents/connect-bitpont-mcp/?utm_source=github&amp;utm_medium=profile&amp;utm_campaign=mcp"><picture><source media="(max-width: 980px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/bitpont/bitpont/main/assets/markets-v2/agents-compact-dark.webp"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/bitpont/bitpont/main/assets/markets-v2/agents-dark.webp"><source media="(max-width: 980px)" srcset="https://raw.githubusercontent.com/bitpont/bitpont/main/assets/markets-v2/agents-compact.webp"><img src="https://raw.githubusercontent.com/bitpont/bitpont/main/assets/markets-v2/agents.webp" width="49%" alt="Connect to hosted Bitpont MCP over Streamable HTTP"></picture></a> <a href="https://www.bitpont.com/developers/quickstart/?utm_source=github&amp;utm_medium=profile&amp;utm_campaign=api_start"><picture><source media="(max-width: 980px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/bitpont/bitpont/main/assets/markets-v2/api-compact-dark.webp"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/bitpont/bitpont/main/assets/markets-v2/api-dark.webp"><source media="(max-width: 980px)" srcset="https://raw.githubusercontent.com/bitpont/bitpont/main/assets/markets-v2/api-compact.webp"><img src="https://raw.githubusercontent.com/bitpont/bitpont/main/assets/markets-v2/api.webp" width="49%" alt="Bitpont REST API quickstart. Make your first request."></picture></a>
</p>

## Build with Bitpont

<a name="connect-an-ai-agent"></a><a name="hosted-mcp"></a>**Hosted MCP** &nbsp; [VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522bitpont%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fwww.bitpont.com%252Fapi%252Fv1%252Fmcp%2522%257D) · [Cursor](https://cursor.com/install-mcp?config=eyJ1cmwiOiJodHRwczovL3d3dy5iaXRwb250LmNvbS9hcGkvdjEvbWNwIn0%3D&name=bitpont) · [More&nbsp;clients](https://github.com/bitpont/bitpont/blob/main/docs/API-GET.md#connect-an-ai-client)

```text
https://www.bitpont.com/api/v1/mcp
```

<a name="rest-api"></a>**REST API** &nbsp; [163&nbsp;GET&nbsp;routes](https://github.com/bitpont/bitpont/blob/main/docs/API-GET.md#all-get-requests) · [OpenAPI](https://www.bitpont.com/api/v1/openapi.json) · [Postman](https://github.com/bitpont/bitpont/blob/main/docs/DEVELOPERS.md#public-get-requests-by-task)

**SDKs** &nbsp; [JS&nbsp;/&nbsp;TS](https://github.com/bitpont/sdk-js) · [Python](https://github.com/bitpont/sdk-python) · [Examples](https://github.com/bitpont/examples) · [Widgets](https://www.bitpont.com/developers/widgets/)

<details>
<summary><strong>Test the MCP connection</strong></summary>

Follow the [hosted MCP guide](https://www.bitpont.com/help/ai-agents/connect-bitpont-mcp/). Choose **Streamable HTTP**, name the connection `bitpont` and paste `https://www.bitpont.com/api/v1/mcp`.

Keep tool approvals on. Try this prompt without a wallet or API key.

```text
Find USDC to ETH on Base with Bitpont.
Inspect bitpont_spotPairSearch first.
If public and read-only, show both
token addresses and the market link.
Stop before requesting a quote.
```

[Check the Base pair](https://www.bitpont.com/swap/base/usdc/eth/) · [Open SOL to USDC](https://www.bitpont.com/swap/sol/usdc/?utm_source=github&utm_medium=profile&utm_campaign=verify_quote) · [More market prompts](https://github.com/bitpont/bitpont/blob/main/docs/MARKETS.md)

[Run the example](https://www.bitpont.com/help/ai-agents/#agent-try). Select **Find USDC and ETH swap pairs on Base**, then **Run example**. Keep tool approvals on. Other tools can prepare or submit transactions.

[Connection settings](https://github.com/bitpont/mcp-server) · [Cursor, OpenAI and GitHub Copilot](https://github.com/bitpont/mcp-server/blob/main/guides/api/README.md) · [REST routes and MCP tools](https://github.com/bitpont/mcp-server/blob/main/guides/api/get.md)

[Agent guides](https://www.bitpont.com/help/ai-agents/) · [AI assistants](https://www.bitpont.com/ai/) · [Payment checks](https://www.bitpont.com/help/ai-agents/#hosted-finance) · [Payment example without wallet data](https://github.com/bitpont/bitpont/blob/main/docs/DEVELOPERS.md#review-a-payment-with-hosted-mcp)

Confirm delivery and any fee credit on the original receipt.

</details>

<details>
<summary><strong>Set up MCP from the command line</strong></summary>

Use one connection per client. [Check client settings](https://www.bitpont.com/developers/ai-clients/) if your client already has a Bitpont entry.

**Codex CLI**

```sh
codex mcp add bitpont --url https://www.bitpont.com/api/v1/mcp
codex mcp get bitpont
```

**Claude Code** · Use the current project’s local settings.

```sh
claude mcp add --transport http --scope local bitpont https://www.bitpont.com/api/v1/mcp
claude mcp get bitpont
```

**Antigravity CLI.** Check both `agy plugin list` and `agy mcp list`. If neither contains Bitpont, add the hosted endpoint once.

```sh
agy mcp add --type http bitpont https://www.bitpont.com/api/v1/mcp
agy mcp list
```

Check for an enabled HTTP entry. In an Antigravity session, use `/mcp` to check the connection, then try the [Base pair lookup](https://github.com/bitpont/bitpont/blob/main/docs/DEVELOPERS.md#look-up-a-swap-pair-on-base). The public lookup requires no Bitpont credentials.

**Gemini CLI.** Use this option if you have [supported Gemini CLI access](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/). If you already configured Bitpont, keep your existing connection. Otherwise, review the [connection settings](https://github.com/bitpont/bitpont/blob/main/gemini-extension.json) and install the extension from this public profile.

```sh
gemini extensions install https://github.com/bitpont/bitpont
gemini extensions list
```

Restart Gemini CLI and run `/mcp` to check the connection. Try a Base pair lookup using [Bitpont’s API example](https://www.bitpont.com/help/ai-agents/#agent-try). The extension connects directly to Bitpont.com. It runs no local server and grants no automatic tool approvals. Review each tool call and keep wallet secrets out of prompts. To remove the extension, run `gemini extensions uninstall bitpont`.

</details>

<details>
<summary><strong>Try 15 public API requests</strong></summary>

[Open the GMX market list](https://www.bitpont.com/api/v1/read/gmx.markets) or run this request without a wallet or API key.

```sh
api=https://www.bitpont.com
route=/api/v1/read/gmx.markets
curl -fsS "$api$route"
```

Check that `state` is `available` and inspect `observedAt`. For [GMX on Arbitrum](https://www.bitpont.com/perps/arbitrum/), match the address and index token in `data.markets`. Several markets can share a symbol.

- **Lending** · [Aave on Ethereum](https://www.bitpont.com/api/v1/read/aave.reserve?network=ethereum) · [Morpho on Base](https://www.bitpont.com/api/v1/read/morpho.markets?network=base) · [Jupiter Lend on Solana](https://www.bitpont.com/api/v1/read/jupiter-lending.vaults)
- **Maturities** · [Pendle on Ethereum](https://www.bitpont.com/api/v1/read/pendle.markets?network=ethereum&expired=0) · [Boros](https://www.bitpont.com/api/v1/read/boros.markets)
- **Perpetuals** · [Hyperliquid](https://www.bitpont.com/api/v1/read/hyperliquid.markets?kind=perp) · [Solana](https://www.bitpont.com/api/v1/read/solana-perps.markets)

[15 public GET examples and Postman instructions](https://github.com/bitpont/bitpont/blob/main/docs/DEVELOPERS.md#public-get-requests-by-task) · [GET directory](https://github.com/bitpont/bitpont/blob/main/docs/API-GET.md)

[API home](https://www.bitpont.com/developers/) · [Quickstart](https://www.bitpont.com/developers/quickstart/) · [API reference](https://www.bitpont.com/developers/api-reference/) · [Resource catalog](https://www.bitpont.com/api/v1/resources) · [Access limits](https://www.bitpont.com/developers/free-access/) · [Changelog](https://www.bitpont.com/developers/changelog/) · [Errors](https://www.bitpont.com/developers/errors/)

</details>

<details>
<summary><strong>Add a widget, bot or agent skill</strong></summary>

[Preview a swap or bridge widget](https://www.bitpont.com/developers/widgets/) for your site or [discuss an integration](https://www.bitpont.com/business/?utm_source=github&utm_medium=profile&utm_campaign=partners#partner-start) for your wallet, trading app or AI platform.

Use the [JavaScript and TypeScript SDK](https://github.com/bitpont/sdk-js) with Node.js or [read public markets in Python](https://github.com/bitpont/sdk-python). [SDK documentation](https://www.bitpont.com/developers/sdk/)

- **Websites** · [Integrations](https://github.com/bitpont/integrations) · [Partner Kit setup](https://github.com/bitpont/integrations/blob/main/PARTNERS.md) · [Protocol adapters](https://www.bitpont.com/developers/protocol-adapters/)
- **AI agents** · [Agent skills](https://github.com/bitpont/agent-skills) · [Hermes plugin](https://github.com/bitpont/agent-skills/tree/main/plugins/bitpont) · [Workflow guide](https://www.bitpont.com/developers/agent-workflows/)
- **Automation** · [n8n swap quotes](https://github.com/bitpont/n8n-nodes-bitpont) · [Pipedream and CSV](https://github.com/bitpont/examples) · [Hummingbot comparison](https://github.com/bitpont/hummingbot-quote-comparison)
- **Quotes** · [Check a SOL quote with curl](https://github.com/bitpont/bitpont/blob/main/docs/DEVELOPERS.md#inspect-a-swap-quote-and-its-fee) · [Compare quotes](https://www.bitpont.com/developers/quotes/) · [Check fees before wallet approval](https://github.com/bitpont/bitpont/blob/main/docs/DEVELOPERS.md#check-fees-before-wallet-approval)

[Developer guide](https://github.com/bitpont/bitpont/blob/main/docs/DEVELOPERS.md) · [Validate a workflow](https://www.bitpont.com/help/ai-agents/validate-agent-workflows/)

Try the [hosted sandbox examples](https://github.com/bitpont/sandbox) to check a proposed SOL swap or USDC bridge without running either action. Inspect `bitpont_checkWorkflow` with `bitpont_getTool` before using it. A successful input check provides no quote, authorization or settlement evidence.

[Compare agent inputs](https://github.com/bitpont/agent-benchmark) · [Review route outcomes](https://github.com/bitpont/route-benchmark) · [Check Base route observations](https://www.bitpont.com/api/v1/agent/discovery/swap-observations?network=base)

</details>

## Markets and wallets

Open a market on [Bitpont](https://www.bitpont.com/) and check the data alongside it. The public requests below need no wallet or API key.

| On Bitpont | Public API response |
| :--- | :--- |
| [Swap USDC for ETH on Base](https://www.bitpont.com/swap/base/usdc/eth/) | [Swap pairs on Base](https://www.bitpont.com/api/v1/agent/discovery/swap-pairs?network=base) |
| [Bridge USDC from Ethereum to Base](https://www.bitpont.com/bridge/ethereum/usdc/base/usdc/?utm_source=github&utm_medium=profile&utm_campaign=usdc_to_base) | [Bridge networks](https://www.bitpont.com/api/v1/read/bridge.networks) |
| [Aave V3 USDC on Ethereum](https://www.bitpont.com/earn/ethereum/aave/usdc/?utm_source=github&utm_medium=profile&utm_campaign=aave_ethereum) | [USDC reserve](https://www.bitpont.com/api/v1/read/aave.reserve?network=ethereum) |
| [GMX perpetuals on Arbitrum](https://www.bitpont.com/perps/arbitrum/?utm_source=github&utm_medium=profile&utm_campaign=gmx_arbitrum) | [GMX market list](https://www.bitpont.com/api/v1/read/gmx.markets) |

Before signing, check the [fees](https://www.bitpont.com/fees/) and minimum you’ll receive on a fresh quote. Leveraged positions carry [liquidation risk](https://www.bitpont.com/risks/).

<details>
<summary><strong>Swaps, bridges and limit orders</strong></summary>

[Preview SOL to USDC on Solana](https://www.bitpont.com/swap/sol/usdc/?utm_source=github&utm_medium=profile&utm_campaign=swap) and enter an amount to compare estimated output with the minimum you could receive.

- **Swap** · [USDC to ETH on Base](https://www.bitpont.com/swap/base/usdc/eth/) · [HYPE to USDC on HyperEVM](https://www.bitpont.com/swap/hyperevm/hype/usdc/) · [Solana pairs](https://www.bitpont.com/swap/pairs/) · [Find pairs by network](https://www.bitpont.com/swap/networks/)
- **Bridge** · [Native USDC via Circle CCTP](https://www.bitpont.com/bridge/usdc/) · [ETH to native BTC](https://www.bitpont.com/bridge/bitcoin/) · [All routes](https://www.bitpont.com/bridge/routes/)
- **Manage orders** · [Solver limit orders](https://www.bitpont.com/swap/intents/) · [Solana swaps and limit orders](https://www.bitpont.com/swap/) · [Plan a market-making strategy in MMPro](https://www.bitpont.com/mm/)

[Verify token contracts](https://github.com/bitpont/token-identity) · [Browse protocols](https://www.bitpont.com/protocols/) · [All products](https://www.bitpont.com/sitemap/)

</details>

<a name="compare-usdc-supply-rates-on-bitpont-earn"></a>
<details>
<summary><strong>Compare USDC rates and liquidity</strong></summary>

Open Aave V3 on [Base](https://www.bitpont.com/earn/base/aave/usdc/) and [Ethereum](https://www.bitpont.com/earn/ethereum/aave/usdc/). Check the USDC contract and available liquidity on each network. If you would need to move funds, [compare returns after costs](https://www.bitpont.com/help/ai-agents/compare-earn-yield-and-costs/) for the same amount and holding period.

- **API** · Open the [Base response](https://www.bitpont.com/api/v1/read/aave.reserve?network=base) and [Ethereum response](https://www.bitpont.com/api/v1/read/aave.reserve?network=ethereum). Compare `data.apy` only when both reserves are current, active, unfrozen and unpaused.
- **Hosted MCP** · [Copy the Aave prompt](https://github.com/bitpont/bitpont/blob/main/docs/MARKETS.md#aave-usdc) to check both reserves with `bitpont_read_aave_reserve`. Ask for the observation time with each rate.

[Browse lending and staking markets](https://www.bitpont.com/earn/) · [Manage liquidity positions](https://www.bitpont.com/liquidity/)

Compare [Aave USDC on Ethereum](https://www.bitpont.com/earn/ethereum/aave/usdc/) with [Gauntlet USDC Prime on Base](https://www.bitpont.com/earn/base/morpho/gauntlet-usdc-prime/). Check each product’s underlying token, lending risks, withdrawal terms and incentives.

Working with a fixed maturity? Match the contract and expiry in [Pendle markets on Ethereum](https://www.bitpont.com/earn/pendle/markets/ethereum/). For other strategies, browse [Solana Earn](https://www.bitpont.com/earn/solana/) or [ether.fi restaking](https://www.bitpont.com/earn/etherfi/).

[Compare Earn markets](https://www.bitpont.com/earn/explore/) by network and asset. Rates and withdrawal terms can change.

</details>

<details>
<summary><strong>Perpetuals, options and funding</strong></summary>

[Explore Hyperliquid spot and perpetuals](https://www.bitpont.com/perps/hyperliquid/) or [compare stock perpetuals and tokenized stocks](https://www.bitpont.com/stocks/). Equity-linked perpetuals do not give you shares.

- **BTC** · [Live funding and open interest](https://www.bitpont.com/perps/hyperliquid/btc/) · [BTC calls and puts](https://www.bitpont.com/options/btc/)
- **Rates and volatility** · [Boros funding markets](https://www.bitpont.com/derivatives/boros/) · [Options strategies](https://www.bitpont.com/derivatives/volatility/)
- **Other markets** · [Synthetic futures](https://www.bitpont.com/futures/) · [Ostium on Arbitrum](https://www.bitpont.com/perps/ostium/)

Select **Perpetuals** on [Bitpont Derivatives](https://www.bitpont.com/derivatives/) to compare venues, collateral and execution networks. For Solana, check the [contract specifications](https://www.bitpont.com/perps/markets/) before opening [Solana perps](https://www.bitpont.com/perps/). You can also open [GMX on Arbitrum](https://www.bitpont.com/perps/arbitrum/).

[Browse options](https://www.bitpont.com/options/) · [Boros funding rates and margin](https://www.bitpont.com/help/funding-rates/) · [Check open positions](https://www.bitpont.com/portfolio/perps/)

</details>

<details>
<summary><strong>Wallet links and QR codes</strong></summary>

- **Solana** &nbsp; [SOL to USDC](https://www.bitpont.com/swap/sol/usdc/) · [Open in Phantom](https://phantom.com/ul/browse/https%3A%2F%2Fwww.bitpont.com%2Fswap%2Fsol%2Fusdc%2F%3Futm_source%3Dgithub%26utm_medium%3Dprofile%26utm_campaign%3Dphantom?ref=https%3A%2F%2Fgithub.com%2Fbitpont) · [Open in Backpack](https://backpack.app/ul/v1/browse/https%3A%2F%2Fwww.bitpont.com%2Fswap%2Fsol%2Fusdc%2F%3Futm_source%3Dgithub%26utm_medium%3Dprofile%26utm_campaign%3Dbackpack?ref=https%3A%2F%2Fgithub.com%2Fbitpont)
- **Ethereum** &nbsp; [ETH to USDC](https://www.bitpont.com/swap/ethereum/eth/usdc/) · [Open in MetaMask](https://link.metamask.io/dapp/www.bitpont.com/swap/ethereum/eth/usdc/)
- **Sui** &nbsp; [SUI to USDC](https://www.bitpont.com/swap/sui/sui/usdc/) · [Open in Nightly](https://nightly.app/v1?network=sui&cluster=mainnet&url=https%3A%2F%2Fwww.bitpont.com%2Fswap%2Fsui%2Fsui%2Fusdc%2F)

The wallet links open the selected pair without an amount or recipient. Check the domain and network before proceeding. If you land on an app store, use the market link instead.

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

<details>
<summary><strong>Portfolio, transfers and receipts</strong></summary>

[Track a bridge transfer](https://www.bitpont.com/bridge/#bridgeHistory) in the browser you used to bridge. Choose **Check status** and confirm destination delivery. If a submission timed out, [recover the original operation](https://www.bitpont.com/developers/agent-recovery/#next-action) before trying again.

For an agent swap, open [Trade receipt in Portfolio Activity](https://www.bitpont.com/portfolio/activity/#portfolioSwapReceipt) in the original workspace. Enter the execution ID and select **Check receipt**. For Jupiter and fee-bearing KyberSwap, [compare the wallet output, minimum and verified fee](https://www.bitpont.com/help/ai-agents/verified-swap-receipts/). Keep unknown amounts separate from zero.

[View Earn positions](https://www.bitpont.com/portfolio/earn/) · [Move a portfolio across networks](https://www.bitpont.com/migrate/) · [Troubleshoot a transaction](https://www.bitpont.com/help/transactions/)

Start in [Portfolio](https://www.bitpont.com/portfolio/) to see wallet assets. [Operations](https://www.bitpont.com/operations/) connects funding, lending and recovery steps. [Treasury](https://www.bitpont.com/treasury/) covers Safe payments, streams and distributions.

[DeFi datasets](https://github.com/bitpont/defi-datasets) · [Bridge Monitor](https://github.com/bitpont/bridge-monitor) · [Fill Check](https://github.com/bitpont/fill-check) · [Transaction Recovery](https://github.com/bitpont/transaction-recovery) · [Solana receipt example](https://github.com/bitpont/bitpont/blob/main/docs/DEVELOPERS.md#check-a-solana-swap-receipt)

</details>

<a name="telegram-bot"></a>
<details>
<summary><strong>Request a quote in Telegram</strong></summary>

[Open @BitpontBot](https://t.me/BitpontBot) and tap **Start**. To see how much USDC you could get for 0.1 SOL, paste this in a private chat. You can get a quote without connecting a wallet.

```text
/swap solana SOL USDC 0.1
```

To move 100 USDC from Ethereum to Base, try a bridge quote.

```text
/bridge ethereum USDC base USDC 100
```

Compare the estimate with the minimum you could receive. Check the destination network and fees before you sign. [See a sample quote](https://www.bitpont.com/telegram/) · [All commands](https://www.bitpont.com/help/telegram/)

<details>
<summary><strong>Use the bot in a Telegram group</strong></summary>

[Join the Bitpont group](https://t.me/bitpont) or [add @BitpontBot to your group](https://t.me/BitpontBot?startgroup=bitpont). Other members can see the amount, tokens and reply. Keep wallet links and order details private.

```text
/swap@BitpontBot solana SOL USDC 0.1
```

```text
/bridge@BitpontBot ethereum USDC base USDC 100
```

In private chat, use `/find base USDC` to look up contracts, `/saved` to refresh a route or `/orders` for your orders and receipts.

</details>

</details>

## Community and support

**Support** &nbsp; [Help center](https://www.bitpont.com/help/) · [Status](https://www.bitpont.com/status/) · [Contact](https://www.bitpont.com/contact/)<br>
**Social** &nbsp; [Telegram](https://t.me/bitpont) · [@BitpontBot](https://t.me/BitpontBot) · [X](https://x.com/bitpont)

[Report a security issue privately](https://github.com/bitpont/bitpont/blob/main/SECURITY.md). Keep keys, recovery phrases and private transaction details out of GitHub and Telegram.

<details>
<summary><strong>Guides, feedback and policies</strong></summary>

[First steps](https://www.bitpont.com/help/getting-started/) · [Wallet help](https://www.bitpont.com/help/wallets/) · [Guides](https://www.bitpont.com/learn/) · [Docs feedback](https://github.com/bitpont/bitpont/issues/new/choose)

[Referral program](https://www.bitpont.com/referrals/) · Check which fees qualify before sharing an invitation.

[About Bitpont](https://www.bitpont.com/about/) · [For business](https://www.bitpont.com/business/) · [Security](https://www.bitpont.com/security/) · [Privacy](https://www.bitpont.com/privacy/) · [Terms](https://www.bitpont.com/terms/)

Each public integration has its own license. Bitpont’s application and backend remain proprietary.

</details>
