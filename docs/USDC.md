# The $5 question before moving USDC

Would you spend $5 to earn one extra percentage point on $500? At a constant rate difference, it takes about a year just to recover the move. On $5,000 the same cost takes about 37 days.

All numbers below are hypothetical. You can compare the public pages without a wallet.

## What do you already hold?

| Starting point | First page to open | What to check |
| --- | --- | --- |
| USDC on Ethereum | [Earn on Ethereum](https://www.bitpont.com/earn/ethereum/) | Compare the same asset and strategy. Record the protocol, rate timestamp, rewards and withdrawal terms. |
| USDC on Solana, considering Ethereum | [Bridge USDC from Solana to Ethereum](https://www.bitpont.com/bridge/solana/usdc/ethereum/usdc/) | Match the destination contract to the market. Check minimum received, time estimate and ETH needed for gas. |
| USDC on Polygon, comparing Avalanche | [Bridge USDC from Polygon to Avalanche](https://www.bitpont.com/bridge/polygon/usdc/avalanche/usdc/?utm_source=github&utm_medium=guide&utm_campaign=usdc_bridge&utm_content=cost_polygon_avalanche#bridgeTicket) | Check whether the market accepts native USDC. Include the cost of the return trip. |
| ETH on Base, looking for USDC | [Swap ETH for USDC on Base](https://www.bitpont.com/swap/base/eth/usdc/?utm_source=github&utm_medium=guide&utm_campaign=usdc_swap&utm_content=cost_base_eth_usdc#swap-workspace) | Check the minimum received and how much ETH will remain for gas. |
| SOL on Solana, looking for USDC | [Swap SOL for USDC](https://www.bitpont.com/swap/sol/usdc/) | Check minimum USDC output and leave SOL for fees. Selling SOL changes your exposure. The simple USDC comparison below no longer covers the whole decision. |

## How much could you spend moving?

Suppose you hold $500 of USDC for 90 days. One lending market shows 4% APY and another shows 5%. The extra return is roughly $500 × (0.05 − 0.04) × 90 / 365, or **$1.23**. That is the most the round trip can cost before the difference disappears.

| USDC value | Extra return over 90 days | After $5 costs |
| ---: | ---: | ---: |
| $500 | $1.23 | −$3.77 |
| $2,000 | $4.93 | −$0.07 |
| $5,000 | $12.33 | +$7.33 |

This estimate prorates the APY difference and ignores compounding. It assumes stable rates, equal invested balances and a stable token price. Rates can reverse, withdrawals can be delayed and bridge, protocol or stablecoin failures can cause losses.

**Count each cost once.** Compare input and expected output in the same currency. Add fees paid separately, including network costs, approval, deposit, withdrawal and any return trip. If the output already reflects a service fee, leave it out of the separate charges. Keep unknown costs visible. Refresh quotes before deciding.

## Copy this into an AI assistant

[Connect Bitpont MCP](https://www.bitpont.com/help/ai-agents/connect-bitpont-mcp/) using Streamable HTTP at `https://www.bitpont.com/api/v1/mcp`. Limit permissions to public reads for this exercise.

> Compare keeping 500 USDC on Solana with moving USDC to Ethereum for 90 days. Use Bitpont public pages only. Find comparable lending markets on both networks. Cite each page and its observation time. Separate base APY from incentives. Show the difference in dollars over 90 days and the maximum round-trip cost that difference could cover. Repeat with the destination APY one percentage point lower. List missing inputs and stop if markets are incomparable. Do not connect a wallet, request a signature or prepare a transaction.

## Share a comparison someone else can check

- Asset and network → destination asset and network
- Amount, holding period, markets, source links and observation time in UTC
- Base APYs, incentives, estimated extra return and costs already in output
- Separate costs, missing costs, net difference and downside scenario

Leave wallet addresses and transaction identifiers out of public examples.
