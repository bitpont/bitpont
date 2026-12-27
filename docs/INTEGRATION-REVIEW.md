# Reviewing a Bitpont integration

Use these checks before enabling an integration in a wallet, market dashboard or checkout. Record the client version, network, token contract or mint, time of the check and result. Keep private wallet data and credentials out of GitHub.

## Choose access for the feature

| Feature | Suggested entry point | Check before enabling |
| --- | --- | --- |
| Public market dashboard | [GMX markets](https://www.bitpont.com/api/v1/read/gmx.markets) | Check the response state, freshness, timestamp and market address. Show missing data as unavailable. |
| Reporting assistant | [Read-only MCP](https://www.bitpont.com/developers/mcp-endpoints/) | Enable just the selected read endpoint. Verify the advertised tools and review each requested operation. |
| General MCP client | [Hosted client settings](https://github.com/bitpont/mcp-server) | Keep the full catalogue query, follow every cursor and check for duplicate names. A full catalogue includes transaction capabilities. |
| USDC checkout | [Base simulator](https://github.com/bitpont/integrations/tree/main/examples/usdc-funding#simulate-a-base-checkout) | Confirm a shortfall before showing a route. Require a new balance and payment review when the customer returns. |

Hiding a tool in a client only changes what that client offers. If the task requires a read-only boundary, use a server endpoint that enforces it and disable other connections for that task. Never include a seed phrase or signing key in requests.

## Exercise a checkout without a payment

Run the [sample checkout tests](https://github.com/bitpont/integrations/blob/main/tests/checkout.test.mjs) with the simulator. The order and balances are synthetic. No wallet or funds are required.

| Case | Expected result |
| --- | --- |
| Order for 25 USDC on Base, 18 available | Optional route for a 7 USDC shortfall. The required swap input depends on the quote. |
| Missing balance, wrong network or mismatched asset | No funding links. Check the asset and refresh the balance. |
| New balance covers the order | Remove the links. Leave payment authorization to the merchant flow. |
| Cancellation or late response | Discard old results. Never retry a payment automatically. |

## Check fees and recovery

1. Confirm the destination, exact token, wallet, amount, minimum output and quote expiry. Check the [route-specific fees](https://www.bitpont.com/fees/), fee token and recipient. Distinguish network gas and provider costs from the interface fee. Do not subtract fees already included in output a second time.
2. Before asking the wallet owner to sign, compare the proposed transaction to the approved quote. Stop if terms changed, the quote expired or expected fee details are missing.
3. After a timeout, [recover the original operation](https://www.bitpont.com/developers/agent-recovery/) before considering a retry. Verify source inclusion, destination credit and fee collection separately. A return to the checkout tab proves none of them.
4. Refresh the payer’s spendable balance for the correct account, network and token. Obtain fresh payment terms and separate approval.

## Inspect a released integration

[FinanceMCP v5.3.0](https://github.com/guangxiangdebizi/FinanceMCP/releases/tag/v5.3.0) includes a [Bitpont provider](https://github.com/guangxiangdebizi/FinanceMCP/blob/v5.3.0/src/providers/bitpont/index.ts) that reads Aave V3 USDC reserves on Ethereum and Base. Bitpont contributed the provider. Review the asset, pool and timestamp checks before adapting the example.

These are integration checks. They do not establish an independent audit or endorsement. Report sensitive findings through the [private reporting instructions](../SECURITY.md).
