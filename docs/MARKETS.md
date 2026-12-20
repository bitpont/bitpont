# Four market checks with Bitpont MCP

[Connect to hosted Bitpont MCP](https://www.bitpont.com/help/ai-agents/connect-bitpont-mcp/) or [try a public request in your browser](https://www.bitpont.com/help/ai-agents/#agent-try). The examples use public data. None needs a wallet, API key or workspace.

[BTC perpetuals](#btc-perpetuals) · [Aave USDC](#aave-usdc) · [SOL swap](#sol-swap) · [USDC bridge](#usdc-bridge)

**Before you start** — Use Streamable HTTP at `https://www.bitpont.com/api/v1/mcp`. Keep approvals enabled. Use `bitpont_searchTools` to find a capability, `bitpont_getTool` to inspect it and `bitpont_callTool` to run it. This last tool can also change state. Review the inner name and arguments on every call. If the capability, permissions or inputs differ, stop.

## BTC perpetuals

[Open BTC/USD on Hyperliquid](https://www.bitpont.com/perps/hyperliquid/btc/). The ticker alone cannot distinguish a spot market from a perpetual. Check the market ID and observation time before comparing figures.

```text
On Bitpont, inspect the tool
bitpont_read_hyperliquid_snapshot.
Only if public and read-only, request
kind "perp" and market "perp:0".
Confirm BTC/USD, show the observation
time and stale flag. If stale or
unavailable, stop. Otherwise show mark,
funding and open interest as returned.
Do not place or prepare an order.
```

Look for `data.market` equal to `perp:0`, `data.kind` equal to `perp` and `data.coin` equal to `BTC`. The mark is a reference price. A market order can fill at a different price. Keep the funding interval visible when comparing venues.

## Aave USDC

[USDC on Ethereum](https://www.bitpont.com/earn/ethereum/aave/usdc/) and [USDC on Base](https://www.bitpont.com/earn/base/aave/usdc/) are separate Aave V3 reserves. The same symbol maps to a different contract on each network.

```text
Inspect bitpont_read_aave_reserve.
If public and read-only, run it once
with network "ethereum" and once with
network "base". Require available USDC
data for each. Show chain ID, asset
address, observation time, supply APY
and the active, paused and frozen flags.
Do not prepare a deposit or transfer.
```

Check chain IDs `1` and `8453`. Use `apy` for supply. The `variableBorrowApr` field covers borrowing. A rate difference may be smaller than the cost of moving funds. [Model entry and exit costs](https://www.bitpont.com/help/ai-agents/compare-earn-yield-and-costs/) using the same holding period for both options. Rates and withdrawal conditions can change.

## SOL swap

[Open SOL to USDC on Solana](https://www.bitpont.com/swap/sol/usdc/#swap-workspace). Enter `0.01` SOL in the app. For the API, the same amount is `10000000` lamports. The example uses 50 basis points of slippage, or 0.5%.

**For both quotes below** — Bitpont reports `quotes:read` and `readOnlyHint: false`. These are POST requests. If your client permits only read-only tools, use the market links. Keep your existing permissions. Review the arguments in your client before approving a single estimate.

```text
Inspect bitpont_solQuote on Bitpont.
Require public access and quotes:read.
Show the four inputs below for approval.
Only with approval, request one quote.
inputMint
So11111111111111111111111111111111111111112
outputMint
EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v
amount "10000000"
slippageBps 50
Show outAmount and minOut in USDC,
fee mint, fee amount and feeReady.
Stop after the quote. No wallet actions.
```

USDC has six decimals. For example, `minOut` of `591632` means **0.591632 USDC**. This illustrates the units. Request a fresh quote for current prices. Check the fee mint before converting its units. A missing fee amount is unknown. A quote cannot prove that a fee was collected.

[Check the documented request](https://www.bitpont.com/help/ai-agents/swaps-and-limit-orders/#field-example) · [Review route fees](https://www.bitpont.com/fees/)

### Need USDC on Base instead?

[Bridge SOL on Solana to USDC on Base](https://www.bitpont.com/bridge/solana/sol/base/usdc/?utm_source=github&utm_medium=repository&utm_campaign=sol_to_base&utm_content=markets#bridgeTicket). Enter the same SOL amount and check that the receiving wallet accepts USDC on Base. The swap above leaves the USDC on Solana.

The two quotes can charge fees in different assets. A Jupiter quote can show a fee in USDC. A supported direct deBridge quote for 1 SOL includes a Bitpont fee of 0.004 SOL in its estimate. Check the selected provider, [route fees](https://www.bitpont.com/fees/), minimum USDC and any extra source costs. Compare only routes that deliver to the network you need.

## USDC bridge

[Compare Ethereum to Base routes](https://www.bitpont.com/bridge/ethereum/usdc/base/usdc/#bridgeTicket). Enter `100` USDC and compare the estimated delivery amount with any extra cost on Ethereum. The MCP example checks a direct deBridge quote. The app can show other routes.

```text
Inspect bitpont_bridgeQuote on Bitpont.
Require public access and quotes:read.
Show these six inputs for approval.
Only with approval, request one quote.
sourceChain "evm:1"
from "0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48"
destinationChain "evm:8453"
to "0x833589fcd6edb6e08f4c7c32d4f71b54bda02913"
amount "100000000"
slippageBps 50
Show provider, USDC estimate and minimum,
fees by asset, expiry and submitted flag.
Stop. No wallet, recipient or workspace.
Do not prepare or submit a transfer.
```

`from` and `to` identify token contracts. In this example both have six decimals. Check `data.submitted` is `false`. Keep `additionalSourceFee` in its own currency. The direct deBridge estimate already includes the Bitpont fee, so do not deduct it again. Discard expired estimates.

[Check the bridge example](https://www.bitpont.com/help/ai-agents/cross-chain-bridge/) · [Track a transfer you already sent](https://www.bitpont.com/bridge/#bridgeHistory)
