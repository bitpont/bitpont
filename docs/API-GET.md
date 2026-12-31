# Bitpont API GET requests and AI connections

[Open a GMX market response](https://www.bitpont.com/api/v1/read/gmx.markets) · [Browse the API reference](https://www.bitpont.com/developers/api-reference/) · [Get the complete OpenAPI file](https://www.bitpont.com/api/v1/openapi.json)

Bitpont API v1.36.0 documents **163 GET requests and 1,105 POST requests**. This page lists every GET by task. The [full specification](https://www.bitpont.com/assets/docs/bitpont-openapi.json) includes the POST bodies, response schemas and authentication rules. The `/workflows/prepare` path supports both GET and POST.

[Try a request](#try-a-public-request) · [Connect an AI client](#connect-an-ai-client) · [Browse all 163 GET requests](#all-get-requests)

## Try a public request

These examples need no API key or wallet. Open a response to inspect its JSON.

| Task | Example | What to check |
| --- | --- | --- |
| GMX on Arbitrum | [View JSON](https://www.bitpont.com/api/v1/read/gmx.markets) | Match the market address and index token in `data.markets`. |
| Aptos swap pairs | [View JSON](https://www.bitpont.com/api/v1/agent/discovery/swap-pairs?network=aptos) | Use `data.nextPage` and preserve the direction. Execution requires a separate live quote. |
| USDC on Base | [View JSON](https://www.bitpont.com/api/v1/agent/discovery/swap-assets?network=base&query=USDC) | Match by network and contract before using a symbol. |
| USDC on Arc | [View JSON](https://www.bitpont.com/api/v1/read/bridge.tokens?chainId=evm%3A5042&q=USDC) | Keep the native balance separate from contracts. A partial page can omit matches. |
| Aave on Ethereum | [View JSON](https://www.bitpont.com/api/v1/read/aave.reserve?network=ethereum) | Check the underlying asset, decimals and observation time. |
| Pendle markets | [View JSON](https://www.bitpont.com/api/v1/read/pendle.markets?network=ethereum&expired=0) | Check each expiry and follow the returned cursor. |
| Hyperliquid order book depth | [View JSON](https://www.bitpont.com/api/v1/read/hyperliquid.depth?kind=perp&market=perp%3A0&side=buy&size=1&toleranceBps=50) | Compare the visible size and timestamp. Available depth cannot guarantee a fill. |
| Orca pools on Solana | [View JSON](https://www.bitpont.com/api/v1/read/solana-liquidity.pools?provider=orca&token0=So11111111111111111111111111111111111111112&token1=EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v) | This sample returned a partial list. Check the pool address for each market. |

```sh
curl -fsS 'https://www.bitpont.com/api/v1/agent/discovery/swap-pairs?network=aptos'
```

Check `state`, `freshness`, `observedAt` and pagination when present. A successful response may be partial or stale. [Public access](https://www.bitpont.com/developers/free-access/) defaults to 30 request units per minute per IP, with shared limits. Honor `Retry-After` on HTTP 429. Review [fees](https://www.bitpont.com/fees/) before requesting a transaction.

## Connect an AI client

Use the [hosted MCP guide](https://www.bitpont.com/help/ai-agents/connect-bitpont-mcp/) or [Bitpont’s client examples](https://www.bitpont.com/developers/ai-clients/). For remote MCP, choose Streamable HTTP and enter the following URL.

```text
https://www.bitpont.com/api/v1/mcp
```

The default endpoint lists 15 tools. For discovery only, allow just `bitpont_discoverTools` and `bitpont_getToolSchema`. Keep `bitpont_callTool` disabled because it can invoke operations that change state. Keep individual approvals enabled and never put keys or recovery phrases in a prompt.

> Search for `bridgeQuote` with `bitpont_discoverTools` using `{"q":"bridgeQuote"}`. Inspect the result with `bitpont_getToolSchema` using `{"name":"bitpont_bridgeQuote"}`. List the required inputs and stop before requesting a quote.

Check the URL before copying a tool list. The compact profile (`?catalog=compact`) uses `bitpont_searchTools` and `bitpont_getTool` for discovery. The adaptive profile (`/api/v1/mcp/adaptive`) lists 12 tools. For all 1,253 named operations in the [agent tool catalog](https://www.bitpont.com/assets/docs/bitpont-agent-tools.json), use `?catalog=full` and follow the cursors across 32 pages. Wallet permissions and fees stay the same across profiles.

[MCP configuration](https://www.bitpont.com/.well-known/mcp.json) · [Bridge directory agent card](https://www.bitpont.com/.well-known/agent-card.json) · [AI documentation index](https://www.bitpont.com/llms.txt)

Client names below link to provider documentation. These setup paths depend on your account, platform and region. They do not indicate marketplace approval or end-to-end testing in every client. Check existing connections before adding Bitpont.

### Apps and workspaces

| Client or service | Setup | Check |
| --- | --- | --- |
| [ChatGPT web](https://developers.openai.com/api/docs/guides/custom-mcp-server) | In Plugins, select + and Add custom MCP server. Name it Bitpont, enter the endpoint, choose No authentication, create the plugin and install it. | Workspace controls apply. Adding a plugin privately does not publish it in the directory. |
| [Claude](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) | In Connectors, select + Add → Add custom connector. Enter the endpoint and choose No sign-in. | Free accounts have one custom connector. Team and Enterprise owners must enable it first. |
| [Gemini Apps](https://support.google.com/gemini/answer/17209137) | On the web, open Settings → Connected Apps → Custom apps. Enter the MCP URL and follow the prompts. | Google currently requires a personal account in the US, age 18 or older, English and History enabled. Setup is web-only. |
| [Perplexity](https://www.perplexity.ai/help-center/en/articles/13915507-adding-custom-remote-connectors) | Open Plugins → Add custom → Add MCP connector → Remote. Select Streamable HTTP and authentication None. | Organization policy can restrict who adds personal or shared connections. |
| [Mistral Vibe Work (Le Chat)](https://docs.mistral.ai/vibe/work/web/connectors/mcp-connectors) | In Connectors, select Add Connector → Custom MCP Connector. Use the name bitpont and the server URL. | An administrator must add the connector. Vibe detects authentication automatically. |
| [Microsoft Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent) | On the agent’s Tools page, select Add a tool → New tool → Model Context Protocol. Enter the endpoint and select None for public discovery. | This configures a Copilot Studio agent. Consumer Copilot access is unverified. |

### Coding clients

| Client or service | Setup | Check |
| --- | --- | --- |
| [Codex CLI](https://developers.openai.com/codex/mcp) | `codex mcp add bitpont --url https://www.bitpont.com/api/v1/mcp` | Check `codex mcp list`. For discovery only, set `enabled_tools = ["bitpont_discoverTools", "bitpont_getToolSchema"]` under `[mcp_servers.bitpont]`. |
| [Claude Code](https://code.claude.com/docs/en/mcp) | `claude mcp add --transport http --scope local bitpont https://www.bitpont.com/api/v1/mcp` | The local scope is private to the current project. Check claude mcp get bitpont. |
| [Google Antigravity CLI](https://antigravity.google/docs/mcp/) | `agy mcp add --type http bitpont https://www.bitpont.com/api/v1/mcp` | Check agy plugin list and agy mcp list first to avoid a duplicate connection. |
| [Gemini CLI](https://geminicli.com/docs/tools/mcp-server/) | `gemini mcp add --transport http bitpont https://www.bitpont.com/api/v1/mcp` | For accounts that retain Gemini CLI access. Otherwise use Antigravity CLI. |
| [GitHub Copilot in VS Code](https://code.visualstudio.com/docs/agents/reference/mcp-configuration) | In .vscode/mcp.json, add servers.bitpont with type http and url set to the endpoint. | The editor format uses servers. Portable Copilot configuration uses mcpServers. |
| [Cursor / Grok Build editor](https://docs.grok.com/build/agents-window/mcp) | Set mcpServers.bitpont.url in .cursor/mcp.json to the hosted endpoint. | The project file can be shared. Hosted cloud agents use separate settings. |
| [Grok Build terminal](https://docs.grok.com/build/features/mcp-servers) | `grok mcp add --transport http bitpont https://www.bitpont.com/api/v1/mcp` | This guide covers the coding terminal. General Grok chat access is unverified. |
| [Qwen Code](https://qwenlm.github.io/qwen-code-docs/en/users/features/mcp/) | `qwen mcp add --transport http bitpont https://www.bitpont.com/api/v1/mcp` | For JSON configuration, use httpUrl for HTTP streaming. |
| [Kiro](https://kiro.dev/docs/mcp/configuration/) | In .kiro/settings/mcp.json, set mcpServers.bitpont.url to the endpoint. | Leave `autoApprove` empty. Include `bitpont_callTool` in `disabledTools` to block dispatch. Review the remaining tools individually. |
| [Replit Agent](https://docs.replit.com/build/connect-via-mcp) | In Your integrations, select Add custom → Add personal MCP server. Enter the URL, then Test & save. | Availability depends on account and workspace permissions. |
| [Lovable](https://docs.lovable.dev/integrations/custom-mcp) | Open Connectors → Add custom → MCP server. Enter the URL and choose No authentication. | The connection provides chat context while building. Published apps need their own integration. |
| [OpenCode](https://opencode.ai/docs/mcp-servers/) | `opencode mcp add bitpont --url https://www.bitpont.com/api/v1/mcp` | This adds the server to the current project. |
| [Cline](https://docs.cline.bot/mcp/mcp-overview) | In MCP Servers → Remote Servers, enter Bitpont and the endpoint. Choose Streamable HTTP. | For JSON configuration, specify streamableHttp explicitly. Omitting type defaults to legacy SSE. |
| [JetBrains AI Assistant](https://www.jetbrains.com/help/ai-assistant/mcp.html) | Open Settings → Tools → AI Assistant → Model Context Protocol. Add an HTTP server with mcpServers.bitpont.url. | Choose the current project or global scope before saving. |
| [Zed Agent](https://zed.dev/docs/ai/mcp) | Open Settings → AI → MCP Servers → Add Server → Add Remote Server. Enter the endpoint. | External agents can use separate settings. Check the active agent’s tool list. |
| [Devin Local](https://docs.devin.ai/desktop/devin-local/customizations) | In Customize → MCPs, select This computer. Configure a Streamable HTTP server in .devin/mcp_config.local.json. | This file is a local override. Enterprise registry rules can limit available servers. |
| [LM Studio](https://lmstudio.ai/docs/app/mcp) | In the app’s mcp.json, add mcpServers.bitpont.url with the hosted endpoint. | Requires remote MCP support and a model that can call tools. |

### APIs and frameworks

| Client or service | Setup | Check |
| --- | --- | --- |
| [OpenAI Responses API](https://developers.openai.com/api/docs/guides/tools-connectors-mcp) | Add an mcp tool with server_label bitpont and server_url set to the endpoint. Limit allowed_tools to the two discovery tools. | The caller needs OpenAI API access. Keep tool approvals enabled. |
| [Claude Messages API](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector) | Define bitpont in mcp_servers and add a matching mcp_toolset in tools. Disable tools by default and enable discovery in configs. | The documented beta uses mcp-client-2025-11-20 and supports tool calls only. |
| [Google Agent Development Kit](https://adk.dev/tools-custom/mcp-tools/) | Attach an McpToolset to the agent and use Streamable HTTP connection parameters for the endpoint. | This is a developer integration. Gemini Apps eligibility is separate. |
| [Grok API](https://docs.grok.com/developers/tools/remote-mcp) | Add a remote MCP tool with server_label bitpont and server_url set to the endpoint. Restrict allowed_tools to discovery. | An empty allowed_tools list exposes all tools. This API requires its own access. |
| [Perplexity Agent API](https://docs.perplexity.ai/docs/agent-api/tools/connectors) | Register a custom project connector with Streamable HTTP and authentication None. Reference its connector_id in tools. | Requires a project administrator. Set require_approval because calls run automatically by default. |
| [Microsoft Foundry Agent Service](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/model-context-protocol) | Set server_label to bitpont and server_url to the endpoint. Use a nonempty allowed_tools list and require_approval set to always. | The agent runtime must enforce approval, including for toolbox integrations. |
| [Amazon Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/harness-tools.html) | In the harness, add a `remote_mcp` tool named `bitpont`. Set `config.remoteMcp.url` to the hosted endpoint. | For discovery only, set `allowedTools` to `["@bitpont/bitpont_discoverTools", "@bitpont/bitpont_getToolSchema"]`. |
| [Hugging Face smolagents](https://huggingface.co/docs/smolagents/en/tutorials/tools) | Pass the endpoint as url to MCPClient with transport set to streamable-http. | Give the agent only the two discovery tools. This runs in your application. |
| [LangChain Python](https://docs.langchain.com/oss/python/langchain/mcp) | Open MCPAdapter with the endpoint, await list_tools() and select the two discovery tools for create_agent. | The langchain.mcp interface is in beta and requires langchain[mcp] 1.4.0 or later. |

### Fixed GET integrations

For applications with function calling, keep the request URL fixed in application code. The function can read [GMX markets](https://www.bitpont.com/api/v1/read/gmx.markets) without granting access to the dispatcher.

| Client or service | Setup | Check |
| --- | --- | --- |
| [DeepSeek API](https://api-docs.deepseek.com/guides/tool_calls/) | Define get_gmx_markets with no arguments. Your app runs [the GMX GET request](https://www.bitpont.com/api/v1/read/gmx.markets) and returns the result. | Client-side function calling. Keep the URL fixed in code. |
| [Meta Llama via Ollama](https://docs.ollama.com/capabilities/tool-calling) | Give a tool-capable Llama model a local function that runs [the GMX GET request](https://www.bitpont.com/api/v1/read/gmx.markets) and returns data.markets. | The local application makes the request. This does not add a connector to Meta AI. |
| [OpenRouter](https://openrouter.ai/docs/guides/features/tool-calling) | Select a tool-capable model. Implement a no-argument client tool for [the GMX GET request](https://www.bitpont.com/api/v1/read/gmx.markets) and return the JSON. | The client controls the request. Reject model-supplied URLs and extra parameters. |
| [n8n AI Agent](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.httprequest) | Attach an HTTP Request node as a tool. Fix its method and URL to [the GMX GET request](https://www.bitpont.com/api/v1/read/gmx.markets) and disable redirects. | This read-only REST tool needs no Bitpont key. It uses no MCP dispatcher. |

## All GET requests

Use the base URL `https://www.bitpont.com/api/v1`. All 85 linked GET examples returned HTTP 200 on 20 December 2026. Four responses were partial and one was stale. Those five examples are labeled below. Other rows show paths to combine with your own inputs. The OpenAPI file lists optional parameters and additional constraints.

The first 153 routes support anonymous access in the specification. Account or receipt lookups may still require an exact public address, transaction identifier or original ticket. The final 10 compatibility routes require bearer authentication. Never put credentials in the URL.

[Start here (21)](#start-here) · [Swap discovery (11)](#swap-discovery) · [Swaps and orders (20)](#swaps-and-orders) · [Bridges (7)](#bridges) · [Earn and lending (22)](#earn-and-lending) · [Solana Earn (9)](#solana-earn) · [Liquidity (12)](#liquidity) · [GMX, Ostium and Boros (14)](#gmx-ostium-and-boros) · [Hyperliquid (18)](#hyperliquid) · [Solana perpetuals and options (12)](#solana-perpetuals-and-options) · [Portfolio and treasury (7)](#portfolio-and-treasury) · [Compatibility routes (10)](#compatibility-routes)

### Start here

| Task | GET path | Required query fields | MCP tool |
| --- | --- | --- | --- |
| Agent manifest, permissions and usage limits | [`/agent`](https://www.bitpont.com/api/v1/agent) | None | `bitpont_manifest` |
| Network and protocol capabilities | [`/capabilities`](https://www.bitpont.com/api/v1/capabilities) | None | `bitpont_capabilities` |
| Available resources and input schemas | [`/resources`](https://www.bitpont.com/api/v1/resources) | None | `bitpont_readResources` |
| Market views and request costs | [`/views`](https://www.bitpont.com/api/v1/views) | None | `bitpont_listViews` |
| Workflow catalog | [`/workflows`](https://www.bitpont.com/api/v1/workflows) | None | `bitpont_listWorkflows` |
| Supported multi-product steps | [`/compositions`](https://www.bitpont.com/api/v1/compositions) | None | `bitpont_listCompositions` |
| Complete OpenAPI specification | [`/openapi.json`](https://www.bitpont.com/api/v1/openapi.json) | None | `bitpont_openApiSchema` |
| Integration availability for the current connection | [`/integrations/manifest`](https://www.bitpont.com/api/v1/integrations/manifest) | None | `bitpont_integrationManifest` |
| Workflow starters | [`/workflows/starters`](https://www.bitpont.com/api/v1/workflows/starters) | None | `bitpont_workflowStarters` |
| Workflow draft from query parameters | `/workflows/prepare` | `network`, `source`, `destination`, `amount` | `bitpont_workflowQuery` |
| Execution routes and signing requirements | [`/agent/execution/routes`](https://www.bitpont.com/api/v1/agent/execution/routes) | None | `bitpont_executionRoutes` |
| Business integrations | [`/agent/business`](https://www.bitpont.com/api/v1/agent/business) | None | `bitpont_businessIntegrations` |
| Products and supported tasks | [`/agent/products`](https://www.bitpont.com/api/v1/agent/products) | None | `bitpont_products` |
| Operations and supported networks | [`/agent/operations`](https://www.bitpont.com/api/v1/agent/operations) | None | `bitpont_operations` |
| Treasury workspaces and actions | [`/agent/treasury`](https://www.bitpont.com/api/v1/agent/treasury) | None | `bitpont_treasury` |
| Network catalog | [`/agent/networks`](https://www.bitpont.com/api/v1/agent/networks) | None | `bitpont_networks` |
| Execution engine features | [`/execution-engine`](https://www.bitpont.com/api/v1/execution-engine) | None | REST only |
| Access tiers and limits | [`/access-policy`](https://www.bitpont.com/api/v1/access-policy) | None | REST only |
| Business receipt event schema | [`/receipt-events.schema.json`](https://www.bitpont.com/api/v1/receipt-events.schema.json) | None | REST only |
| Current API identity and budget | [`/usage`](https://www.bitpont.com/api/v1/usage) | None | `bitpont_apiUsage` |
| Site search | [`/read/site.search`](https://www.bitpont.com/api/v1/read/site.search?q=bridge&limit=5) | None | `bitpont_read_site_search` |

### Swap discovery

| Task | GET path | Required query fields | MCP tool |
| --- | --- | --- | --- |
| Resolve a network or an exact token pair | [`/agent/discovery/swap-integration`](https://www.bitpont.com/api/v1/agent/discovery/swap-integration?network=eclipse) | `network` | `bitpont_swapIntegration` |
| Search assets by network and identity | [`/agent/discovery/swap-assets`](https://www.bitpont.com/api/v1/agent/discovery/swap-assets?network=base&query=USDC) | `network`, `query` | `bitpont_swapAssetSearch` |
| Indexed pools for an Eclipse or Sonic SVM pair | [`/agent/discovery/swap-pools`](https://www.bitpont.com/api/v1/agent/discovery/swap-pools?network=eclipse&from=So11111111111111111111111111111111111111112&to=AKEWE7Bgh87GPp171b4cJPSSZfmZwQ3KaqYqXoKLNAEE) | `network`, `from`, `to` | `bitpont_swapPoolLookup` |
| Pair precision and quote requirements | [`/agent/discovery/swap-workflow`](https://www.bitpont.com/api/v1/agent/discovery/swap-workflow?network=eclipse&from=So11111111111111111111111111111111111111112&to=AKEWE7Bgh87GPp171b4cJPSSZfmZwQ3KaqYqXoKLNAEE) | `network`, `from`, `to` | `bitpont_swapMarketWorkflow` |
| Network coverage and directional pair counts | [`/agent/discovery/swap-coverage`](https://www.bitpont.com/api/v1/agent/discovery/swap-coverage) | None | `bitpont_swapMarketCoverage` |
| Quote observations by network | [`/agent/discovery/swap-observations`](https://www.bitpont.com/api/v1/agent/discovery/swap-observations?network=base) | `network` | `bitpont_swapRouteObservations` |
| Browse directional markets by network | [`/agent/discovery/swap-pairs`](https://www.bitpont.com/api/v1/agent/discovery/swap-pairs?network=aptos) | `network` | `bitpont_swapPairBrowser` |
| Network capabilities | [`/agent/discovery/network-availability`](https://www.bitpont.com/api/v1/agent/discovery/network-availability?network=eclipse) | None | `bitpont_networkAvailability` |
| Mainnet ledger observation | [`/agent/discovery/network-observation`](https://www.bitpont.com/api/v1/agent/discovery/network-observation?network=eclipse) | `network` | `bitpont_networkObservation` |
| Pool venues by network | [`/agent/discovery/network-pools`](https://www.bitpont.com/api/v1/agent/discovery/network-pools?network=eclipse) | `network` | `bitpont_networkPools` |
| Directional markets by chain ID | [`/agent/swap/pairs`](https://www.bitpont.com/api/v1/agent/swap/pairs?chainId=evm%3A1&limit=5) | `chainId` | `bitpont_swapPairs` |

### Swaps and orders

| Task | GET path | Required query fields | MCP tool |
| --- | --- | --- | --- |
| TRON configuration | [`/agent/swap/tron/config`](https://www.bitpont.com/api/v1/agent/swap/tron/config) | None | `bitpont_tronConfig` |
| TRON token balance | `/agent/swap/tron/balances` | `owner`, `token` | `bitpont_tronBalances` |
| TRON router allowance | `/agent/swap/tron/allowance` | `owner`, `token` | `bitpont_tronAllowance` |
| TRON pair chart | [`/agent/swap/tron/chart`](https://www.bitpont.com/api/v1/agent/swap/tron/chart?from=T9yD14Nj9j7xAB4dbGeiX9h8unkKHxuWwb&to=TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t) | `from`, `to` | `bitpont_tronChart` |
| TRON swap receipt | `/agent/swap/tron/receipt` | `txID` | `bitpont_tronReceipt` |
| TRON route observations | [`/agent/swap/tron/observations`](https://www.bitpont.com/api/v1/agent/swap/tron/observations) | None | `bitpont_tronRouteObservations` |
| Eclipse configuration | [`/agent/swap/eclipse/config`](https://www.bitpont.com/api/v1/agent/swap/eclipse/config) | None | `bitpont_eclipseConfig` |
| Eclipse swap receipt | `/agent/swap/eclipse/receipt` | `signature` | `bitpont_eclipseReceipt` |
| Sonic SVM configuration | [`/agent/swap/sonic-svm/config`](https://www.bitpont.com/api/v1/agent/swap/sonic-svm/config) | None | `bitpont_sonicSvmConfig` |
| Sonic SVM swap receipt | `/agent/swap/sonic-svm/receipt` | `signature` | `bitpont_sonicSvmReceipt` |
| Status of a previous deposit venue ticket | `/agent/swap/deposit-venues/status` | `ticketId` | `bitpont_venueDepositStatus` |
| Aptos swap receipt | `/agent/swap/aptos/receipt` | `hash` | `bitpont_aptosReceipt` |
| Sui tokens and Move coin types | [`/agent/swap/sui/tokens`](https://www.bitpont.com/api/v1/agent/swap/sui/tokens) | None | `bitpont_suiTokens` |
| Sui token balances | `/agent/swap/sui/balances` | `wallet` | `bitpont_suiBalances` |
| Cetus order eligibility | [`/agent/swap/sui/orders/eligibility`](https://www.bitpont.com/api/v1/agent/swap/sui/orders/eligibility) | None | `bitpont_suiOrderEligibility` |
| Cetus orders | `/agent/swap/sui/orders` | `wallet` | `bitpont_suiOrders` |
| Sui transaction effects | `/agent/swap/sui/receipt` | `digest` | `bitpont_suiReceipt` |
| CoW token allowance | `/read/cow.allowance` | `network`, `wallet`, `token` | `bitpont_read_cow_allowance` |
| CoW order status | `/read/cow.status` | `network`, `wallet`, `uid` | `bitpont_read_cow_status` |
| EVM limit orders | `/read/evm-limit.orders` | `network`, `wallet` | `bitpont_read_evm_limit_orders` |

### Bridges

| Task | GET path | Required query fields | MCP tool |
| --- | --- | --- | --- |
| Supported bridge networks | [`/read/bridge.networks`](https://www.bitpont.com/api/v1/read/bridge.networks) | None | `bitpont_read_bridge_networks` |
| Bridge token identities by chain | [`/read/bridge.tokens`](https://www.bitpont.com/api/v1/read/bridge.tokens?chainId=evm%3A5042&q=USDC) (partial) | `chainId` | `bitpont_read_bridge_tokens` |
| Bridge fee terms and recipients | [`/agent/bridge/fees`](https://www.bitpont.com/api/v1/agent/bridge/fees) | None | `bitpont_bridgeFeePolicy` |
| Across transfer progress | `/read/across.progress` | `source`, `destination`, `wallet`, `amount`, `minOut`, `sourceHash` | `bitpont_read_across_progress` |
| Recover an Across transfer | `/read/across.recover` | `wallet`, `source`, `sourceHash` | `bitpont_read_across_recover` |
| Recover a CCTP transfer | `/read/cctp.recover` | `wallet`, `source`, `sourceHash` | `bitpont_read_cctp_recover` |
| THORChain transfer progress | `/read/thorchain.progress` | `wallet`, `sourceHash` | `bitpont_read_thorchain_progress` |

### Earn and lending

| Task | GET path | Required query fields | MCP tool |
| --- | --- | --- | --- |
| Search yield and borrowing opportunities | [`/read/earn.opportunities`](https://www.bitpont.com/api/v1/read/earn.opportunities?network=base&limit=5) (stale) | None | `bitpont_read_earn_opportunities` |
| Aave reserve | [`/read/aave.reserve`](https://www.bitpont.com/api/v1/read/aave.reserve?network=ethereum) | `network` | `bitpont_read_aave_reserve` |
| Aave account | `/read/aave.account` | `network`, `wallet` | `bitpont_read_aave_account` |
| Morpho vault account | `/read/morpho-vault.account` | `network`, `wallet` | `bitpont_read_morpho_vault_account` |
| Morpho markets | [`/read/morpho.markets`](https://www.bitpont.com/api/v1/read/morpho.markets?network=base) | `network` | `bitpont_read_morpho_markets` |
| Morpho market details | [`/read/morpho.market`](https://www.bitpont.com/api/v1/read/morpho.market?network=base&marketId=0x0103cbcd14c690f68a91ec7c84607153311e9954c94ac6eac06c9462db3fabb6) | `network`, `marketId` | `bitpont_read_morpho_market` |
| Morpho positions | `/read/morpho.positions` | `network`, `wallet` | `bitpont_read_morpho_positions` |
| Pendle markets | [`/read/pendle.markets`](https://www.bitpont.com/api/v1/read/pendle.markets?network=ethereum&expired=0) | `network` | `bitpont_read_pendle_markets` |
| Pendle market details | [`/read/pendle.market`](https://www.bitpont.com/api/v1/read/pendle.market?network=ethereum&market=0x00b0d4645233b74fd84f39ea3df52bd0202a1448) | `network`, `market` | `bitpont_read_pendle_market` |
| Protocol vaults by network | [`/read/connected-vaults.markets`](https://www.bitpont.com/api/v1/read/connected-vaults.markets?protocol=euler&network=ethereum) | `protocol`, `network` | `bitpont_read_connected_vaults_markets` |
| Vault details | [`/read/connected-vaults.market`](https://www.bitpont.com/api/v1/read/connected-vaults.market?protocol=euler&network=ethereum&vault=0x32fb208e390d49a0fa70c22d0625bd4b6ba460e5) | `protocol`, `network`, `vault` | `bitpont_read_connected_vaults_market` |
| Vault account | `/read/connected-vaults.account` | `protocol`, `network`, `vault`, `wallet` | `bitpont_read_connected_vaults_account` |
| Protocol positions | `/read/connected.positions` | `protocol`, `network`, `wallet` | `bitpont_read_connected_positions` |
| SparkLend markets | [`/read/sparklend.markets`](https://www.bitpont.com/api/v1/read/sparklend.markets) | None | `bitpont_read_sparklend_markets` |
| SparkLend account | `/read/sparklend.account` | `asset`, `wallet` | `bitpont_read_sparklend_account` |
| Fluid credit markets | [`/read/fluid-credit.markets`](https://www.bitpont.com/api/v1/read/fluid-credit.markets) | None | `bitpont_read_fluid_credit_markets` |
| Fluid credit account | `/read/fluid-credit.account` | `vault`, `wallet` | `bitpont_read_fluid_credit_account` |
| LlamaLend markets | [`/read/llamalend.markets`](https://www.bitpont.com/api/v1/read/llamalend.markets) | None | `bitpont_read_llamalend_markets` |
| LlamaLend account | `/read/llamalend.account` | `vault`, `wallet` | `bitpont_read_llamalend_account` |
| ether.fi account | `/read/etherfi.account` | `wallet` | `bitpont_read_etherfi_account` |
| ether.fi withdrawal requests | `/read/etherfi.requests` | `wallet` | `bitpont_read_etherfi_requests` |
| ether.fi request status | `/read/etherfi.request` | `wallet`, `requestId` | `bitpont_read_etherfi_request` |

### Solana Earn

| Task | GET path | Required query fields | MCP tool |
| --- | --- | --- | --- |
| Solana Earn providers | [`/read/solana-earn.providers`](https://www.bitpont.com/api/v1/read/solana-earn.providers) | None | `bitpont_read_solana_earn_providers` |
| Products by provider | [`/read/solana-earn.products`](https://www.bitpont.com/api/v1/read/solana-earn.products) (partial) | None | `bitpont_read_solana_earn_products` |
| Solana Earn portfolio | `/read/solana-earn.portfolio` | `wallet` | `bitpont_read_solana_earn_portfolio` |
| Jupiter Lend vaults | [`/read/jupiter-lending.vaults`](https://www.bitpont.com/api/v1/read/jupiter-lending.vaults) | None | `bitpont_read_jupiter_lending_vaults` |
| Jupiter Lend vault details | [`/read/jupiter-lending.vault`](https://www.bitpont.com/api/v1/read/jupiter-lending.vault?vaultId=1) | `vaultId` | `bitpont_read_jupiter_lending_vault` |
| Jupiter Lend portfolio | `/read/jupiter-lending.portfolio` | `wallet` | `bitpont_read_jupiter_lending_portfolio` |
| Jupiter Lend position | `/read/jupiter-lending.position` | `wallet`, `vaultId`, `positionId` | `bitpont_read_jupiter_lending_position` |
| Marinade staking state | [`/read/marinade.state`](https://www.bitpont.com/api/v1/read/marinade.state) | None | `bitpont_read_marinade_state` |
| Marinade account | `/read/marinade.account` | `wallet` | `bitpont_read_marinade_account` |

### Liquidity

| Task | GET path | Required query fields | MCP tool |
| --- | --- | --- | --- |
| Concentrated liquidity pool | [`/read/liquidity.pool`](https://www.bitpont.com/api/v1/read/liquidity.pool?network=ethereum&token0=0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48&token1=0xc02aaa39b223fe8d0a0e5c4f27ead9083c756cc2&fee=500) | `network`, `token0`, `token1`, `fee` | `bitpont_read_liquidity_pool` |
| Version 4 liquidity pool | [`/read/liquidity-v4.pool`](https://www.bitpont.com/api/v1/read/liquidity-v4.pool?network=ethereum&token0=0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48&token1=0xc02aaa39b223fe8d0a0e5c4f27ead9083c756cc2&fee=500&poolSpacing=10) | `network`, `token0`, `token1`, `fee`, `poolSpacing` | `bitpont_read_liquidity_v4_pool` |
| Version 4 position | `/read/liquidity-v4.position` | `network`, `wallet`, `tokenId` | `bitpont_read_liquidity_v4_position` |
| Version 4 positions | `/read/liquidity-v4.positions` | `network`, `wallet` | `bitpont_read_liquidity_v4_positions` |
| Receipt token pool | [`/read/receipt-liquidity.pool`](https://www.bitpont.com/api/v1/read/receipt-liquidity.pool?network=ethereum&protocol=curve-ng&pool=0xc15eac1a95da89762f27fac4c2cbbd168f9b159b) | `network`, `protocol`, `pool` | `bitpont_read_receipt_liquidity_pool` |
| Receipt token pools | [`/read/receipt-liquidity.pools`](https://www.bitpont.com/api/v1/read/receipt-liquidity.pools?network=ethereum&protocol=curve-ng) | `network`, `protocol` | `bitpont_read_receipt_liquidity_pools` |
| Concentrated liquidity position | `/read/liquidity.position` | `network`, `wallet`, `tokenId` | `bitpont_read_liquidity_position` |
| Concentrated liquidity positions | `/read/liquidity.positions` | `network`, `wallet` | `bitpont_read_liquidity_positions` |
| Solana pools by token pair | [`/read/solana-liquidity.pools`](https://www.bitpont.com/api/v1/read/solana-liquidity.pools?provider=orca&token0=So11111111111111111111111111111111111111112&token1=EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v) (partial) | `provider`, `token0`, `token1` | `bitpont_read_solana_liquidity_pools` |
| Solana pool details | [`/read/solana-liquidity.pool`](https://www.bitpont.com/api/v1/read/solana-liquidity.pool?provider=orca&address=21gTfxAnhUDjJGZJDkTXctGFKT8TeiXx6pN1CEg9K1uW) | `provider`, `address` | `bitpont_read_solana_liquidity_pool` |
| Solana liquidity position | `/read/solana-liquidity.position` | `provider`, `pool`, `position`, `wallet` | `bitpont_read_solana_liquidity_position` |
| Solana liquidity positions | `/read/solana-liquidity.positions` | `provider`, `pool`, `wallet` | `bitpont_read_solana_liquidity_positions` |

### GMX, Ostium and Boros

| Task | GET path | Required query fields | MCP tool |
| --- | --- | --- | --- |
| GMX markets and index tokens | [`/read/gmx.markets`](https://www.bitpont.com/api/v1/read/gmx.markets) | None | `bitpont_read_gmx_markets` |
| GMX market chart | [`/read/gmx.chart`](https://www.bitpont.com/api/v1/read/gmx.chart?market=btc) | `market` | `bitpont_read_gmx_chart` |
| GMX account history | `/read/gmx.history` | `wallet` | `bitpont_read_gmx_history` |
| GMX account | `/read/gmx.account` | `wallet` | `bitpont_read_gmx_account` |
| Ostium market directory | [`/read/ostium.markets`](https://www.bitpont.com/api/v1/read/ostium.markets) | None | `bitpont_read_ostium_markets` |
| Ostium market details | [`/read/ostium.market`](https://www.bitpont.com/api/v1/read/ostium.market?pairId=0) | `pairId` | `bitpont_read_ostium_market` |
| Ostium prices | [`/read/ostium.prices`](https://www.bitpont.com/api/v1/read/ostium.prices) (partial) | None | `bitpont_read_ostium_prices` |
| Ostium quote by pair | [`/read/ostium.quote`](https://www.bitpont.com/api/v1/read/ostium.quote?pairId=0) | `pairId` | `bitpont_read_ostium_quote` |
| Ostium candles | [`/read/ostium.candles`](https://www.bitpont.com/api/v1/read/ostium.candles?pairId=0) | `pairId` | `bitpont_read_ostium_candles` |
| Ostium settlement | `/read/ostium.settlement` | `wallet`, `requestHash` | `bitpont_read_ostium_settlement` |
| Ostium account | `/read/ostium.account` | `wallet`, `pairId` | `bitpont_read_ostium_account` |
| Boros interest rate markets | [`/read/boros.markets`](https://www.bitpont.com/api/v1/read/boros.markets) | None | `bitpont_read_boros_markets` |
| Boros market details | [`/read/boros.market`](https://www.bitpont.com/api/v1/read/boros.market?marketId=128) | `marketId` | `bitpont_read_boros_market` |
| Boros portfolio | `/read/boros.portfolio` | `wallet` | `bitpont_read_boros_portfolio` |

### Hyperliquid

| Task | GET path | Required query fields | MCP tool |
| --- | --- | --- | --- |
| Search the market directory | [`/read/hyperliquid.directory`](https://www.bitpont.com/api/v1/read/hyperliquid.directory?kind=perp&q=BTC) | None | `bitpont_read_hyperliquid_directory` |
| Market list | [`/read/hyperliquid.markets`](https://www.bitpont.com/api/v1/read/hyperliquid.markets?kind=perp) | None | `bitpont_read_hyperliquid_markets` |
| Market snapshot | [`/read/hyperliquid.snapshot`](https://www.bitpont.com/api/v1/read/hyperliquid.snapshot?kind=perp&market=perp%3A0) | `kind`, `market` | `bitpont_read_hyperliquid_snapshot` |
| Visible order book depth | [`/read/hyperliquid.depth`](https://www.bitpont.com/api/v1/read/hyperliquid.depth?kind=perp&market=perp%3A0&side=buy&size=1&toleranceBps=50) | `kind`, `market` | `bitpont_read_hyperliquid_depth` |
| Order book | [`/read/hyperliquid.book`](https://www.bitpont.com/api/v1/read/hyperliquid.book?kind=perp&market=perp%3A0) | `market` | `bitpont_read_hyperliquid_book` |
| Market chart | [`/read/hyperliquid.chart`](https://www.bitpont.com/api/v1/read/hyperliquid.chart?kind=perp&market=perp%3A0&interval=1h) | `market` | `bitpont_read_hyperliquid_chart` |
| Routing information | [`/read/hyperliquid.routing`](https://www.bitpont.com/api/v1/read/hyperliquid.routing) | None | `bitpont_read_hyperliquid_routing` |
| Order status | `/read/hyperliquid.status` | `wallet`, `oid` | `bitpont_read_hyperliquid_status` |
| Portfolio | `/read/hyperliquid.portfolio` | `wallet` | `bitpont_read_hyperliquid_portfolio` |
| TWAP fills | `/read/hyperliquid.twap-fills` | `wallet`, `twapId` | `bitpont_read_hyperliquid_twap_fills` |
| Account history | `/read/hyperliquid.history` | `wallet` | `bitpont_read_hyperliquid_history` |
| Account permissions | `/read/hyperliquid.permissions` | `wallet` | `bitpont_read_hyperliquid_permissions` |
| Account state | `/read/hyperliquid.account` | `wallet` | `bitpont_read_hyperliquid_account` |
| Withdrawal cursor | [`/read/hyperliquid.withdrawal-cursor`](https://www.bitpont.com/api/v1/read/hyperliquid.withdrawal-cursor) | None | `bitpont_read_hyperliquid_withdrawal_cursor` |
| Withdrawal progress | `/read/hyperliquid.withdrawal-progress` | `wallet`, `nonce`, `amount`, `fromBlock` | `bitpont_read_hyperliquid_withdrawal_progress` |
| Withdrawal proof | `/read/hyperliquid.withdrawal-proof` | `wallet`, `nonce`, `amount`, `hash` | `bitpont_read_hyperliquid_withdrawal_proof` |
| CCTP context | `/read/hyperliquid.cctp-context` | `wallet`, `amount` | `bitpont_read_hyperliquid_cctp_context` |
| CCTP transfer progress | `/read/hyperliquid.cctp-progress` | `wallet`, `nonce`, `amount` | `bitpont_read_hyperliquid_cctp_progress` |

### Solana perpetuals and options

| Task | GET path | Required query fields | MCP tool |
| --- | --- | --- | --- |
| Solana perpetual markets | [`/read/solana-perps.markets`](https://www.bitpont.com/api/v1/read/solana-perps.markets) | None | `bitpont_read_solana_perps_markets` |
| Order book by market index | [`/read/solana-perps.book`](https://www.bitpont.com/api/v1/read/solana-perps.book?marketIndex=0) | `marketIndex` | `bitpont_read_solana_perps_book` |
| Solana perpetual accounts | `/read/solana-perps.accounts` | `wallet` | `bitpont_read_solana_perps_accounts` |
| Subaccount overview | `/read/solana-perps.overview` | `wallet`, `subAccountId` | `bitpont_read_solana_perps_overview` |
| Collateral | `/read/solana-perps.collateral` | `wallet`, `subAccountId` | `bitpont_read_solana_perps_collateral` |
| Funding by asset | `/read/solana-perps.funding` | `wallet`, `asset` | `bitpont_read_solana_perps_funding` |
| Performance by period | `/read/solana-perps.performance` | `wallet`, `subAccountId`, `days` | `bitpont_read_solana_perps_performance` |
| Performance attribution | `/read/solana-perps.attribution` | `wallet` | `bitpont_read_solana_perps_attribution` |
| Options funding terms | [`/read/options.funding`](https://www.bitpont.com/api/v1/read/options.funding) | None | `bitpont_read_options_funding` |
| Options deposit readiness | `/read/options.deposit-readiness` | `managerId`, `amount`, `wallet` | `bitpont_read_options_deposit_readiness` |
| Option contracts by currency | [`/read/options.contracts`](https://www.bitpont.com/api/v1/read/options.contracts?currency=ETH) | `currency` | `bitpont_read_options_contracts` |
| Contract details | [`/read/options.contract`](https://www.bitpont.com/api/v1/read/options.contract?currency=ETH&instrument=ETH-20270924-6000-P) | `currency`, `instrument` | `bitpont_read_options_contract` |

### Portfolio and treasury

| Task | GET path | Required query fields | MCP tool |
| --- | --- | --- | --- |
| EVM token balances | `/read/evm-wallet.balances` | `network`, `wallet` | `bitpont_read_evm_wallet_balances` |
| Ethereum product account | `/read/ethereum-products.account` | `product`, `wallet` | `bitpont_read_ethereum_products_account` |
| Transaction status | `/read/transactions.status` | `network`, `hash` | `bitpont_read_transactions_status` |
| Solana treasury balance | `/read/treasury.solana-balance` | `wallet`, `mint` | `bitpont_read_treasury_solana_balance` |
| Safe token balance | `/read/treasury.token` | `chainId`, `safe`, `tokenAddress` | `bitpont_read_treasury_token` |
| Safe account | `/read/treasury.account` | `chainId`, `safe` | `bitpont_read_treasury_account` |
| Treasury lending | `/read/treasury.lending` | `chainId`, `safe` | `bitpont_read_treasury_lending` |

### Compatibility routes

Use an authorized client for these routes. The named bearer scope is specified in [OpenAPI](https://www.bitpont.com/api/v1/openapi.json).

| Task | GET path | Required query fields | MCP tool |
| --- | --- | --- | --- |
| Liquidity positions | `/positions/liquidity` | `network`, `wallet` | REST only |
| Version 4 positions | `/positions/liquidity-v4` | `network`, `wallet` | REST only |
| Solana liquidity positions | `/positions/solana-liquidity` | `provider`, `pool`, `wallet` | REST only |
| Morpho positions | `/positions/morpho` | `network`, `wallet` | REST only |
| Ethereum product account | `/positions/ethereum` | `product`, `wallet` | REST only |
| Morpho market | `/markets/morpho` | `network`, `marketId` | REST only |
| Concentrated liquidity pool | `/pools/liquidity` | `network`, `token0`, `token1`, `fee` | REST only |
| Version 4 pool | `/pools/liquidity-v4` | `network`, `token0`, `token1`, `fee`, `poolSpacing` | REST only |
| Receipt token pool | `/pools/receipts` | `network`, `protocol`, `pool` | REST only |
| Earn opportunities | `/opportunities` | None | REST only |

[Back to examples](#try-a-public-request) · [All REST schemas](https://www.bitpont.com/api/v1/openapi.json) · [Developer portal](https://www.bitpont.com/developers/)
