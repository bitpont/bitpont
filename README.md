# Bitpont · Onchain finance for humans and AI agents

Build applications that discover markets, compare quotes, prepare transactions and manage positions across networks. **Start without an API key or wallet.**

[Open Bitpont](https://www.bitpont.com/) · [Developer docs](https://www.bitpont.com/developers/) · [@BitpontBot on Telegram](https://www.bitpont.com/telegram/) · [For businesses](https://www.bitpont.com/business/) · [Help](https://www.bitpont.com/help/)

## Try Bitpont

**Read live GMX markets** · [Open the response](https://www.bitpont.com/api/v1/read/gmx.markets) or run this public request.

```sh
curl -fsS https://www.bitpont.com/api/v1/read/gmx.markets
```

Check `state` and `observedAt` before using the data. Identify markets by network and address. The [walkthrough](https://github.com/bitpont/bitpont/blob/main/docs/DEVELOPERS.md#read-the-gmx-market-list) shows how to keep large amounts precise.

**Install an SDK** · Use Node.js 24+ or Python 3.10+.

```sh
npm install https://github.com/bitpont/sdk-js/releases/download/v0.1.0/bitpont-sdk-0.1.0.tgz
```

```sh
python -m pip install https://github.com/bitpont/sdk-python/releases/download/v0.1.0/bitpont_sdk-0.1.0-py3-none-any.whl
```

**Connect an agent** · For clients that accept a remote MCP URL in `mcpServers`, use this Streamable HTTP configuration.

```json
{
  "mcpServers": {
    "bitpont": { "url": "https://www.bitpont.com/api/v1/mcp" }
  }
}
```

Ask your agent to [inspect the bridge quote schema](https://github.com/bitpont/bitpont/blob/main/docs/DEVELOPERS.md#inspect-bridge-tools-with-mcp) and stop before requesting a quote. Review permissions before enabling actions.

**Recover a lost response** · Run the [sandbox](https://github.com/bitpont/sandbox) locally with Node.js 24.2+. No blockchain connection or real funds are involved.

```sh
git clone https://github.com/bitpont/sandbox.git
cd sandbox
node examples/lost-response.mjs
node bitpont-practice.mjs --check
```

The demo simulates a dropped acknowledgement. Watch the client find the original request and match its transaction hash without submitting again. The self-test runs all six scenarios over REST and MCP.

## Build with Bitpont

| Project | Start here |
| --- | --- |
| [Sandbox](https://github.com/bitpont/sandbox) | Test expiry, insufficient gas, partial fills, missing responses and refunds alongside a successful swap. |
| [JavaScript and TypeScript](https://github.com/bitpont/sdk-js) | Use the server-side client with matching type declarations. |
| [Python](https://github.com/bitpont/sdk-python) | Read public market data and page through directory results. |
| [MCP server](https://github.com/bitpont/mcp-server) | Start a local stdio server and explore the tool catalogue offline. |
| [Agent skills](https://github.com/bitpont/agent-skills) | Inspect a bridge schema or compare GMX open interest. |
| [Integration examples](https://github.com/bitpont/examples) | Schedule a Pipedream read and export precise amounts to CSV. |
| [Hummingbot comparison](https://github.com/bitpont/hummingbot-quote-comparison) | Replay 1 SOL and 10 SOL against a synthetic order book in Python. |

[API reference](https://www.bitpont.com/developers/api-reference/) · [Free access and limits](https://www.bitpont.com/developers/free-access/) · [Partner guide](https://github.com/bitpont/bitpont/blob/main/docs/PARTNERSHIPS.md)

## Use Bitpont

[Swap](https://www.bitpont.com/swap/) · [Bridge](https://www.bitpont.com/bridge/) · [Derivatives](https://www.bitpont.com/derivatives/) · [Earn](https://www.bitpont.com/earn/) · [Liquidity](https://www.bitpont.com/liquidity/) · [Portfolio](https://www.bitpont.com/portfolio/)

Review the network, asset, permissions and costs before authorizing an operation in your wallet. Check the original order or transaction if its outcome is uncertain. [Fees](https://www.bitpont.com/fees/) · [Risks](https://www.bitpont.com/risks/)

## Contribute and get help

Try a first contribution. [Explain a simulated bridge refund](https://github.com/bitpont/sandbox/issues/1), [compare two market snapshots](https://github.com/bitpont/examples/issues/1) or [show how to page through Pendle markets](https://github.com/bitpont/sdk-python/issues/1).

[Report a documentation issue](https://github.com/bitpont/bitpont/issues/new/choose) · [Contact support](https://github.com/bitpont/bitpont/blob/main/SUPPORT.md) · [Report a security issue privately](https://github.com/bitpont/bitpont/blob/main/SECURITY.md)

Keep keys, seed phrases, private transaction details and credentials out of GitHub. Each public integration has its own license and contribution guide. The Bitpont application and backend remain proprietary.

[Website](https://www.bitpont.com/) · [X](https://x.com/bitpont) · [Telegram](https://t.me/bitpont)
