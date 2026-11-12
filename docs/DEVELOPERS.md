# Bitpont for developers

Use Bitpont's official developer documentation to evaluate a focused integration. This guide points to public interfaces and keeps the current technical reference on bitpont.com.

## Start with one user outcome

| Integration goal | Official starting point |
| --- | --- |
| Discover supported markets and data resources | [Developer overview](https://www.bitpont.com/developers/) |
| Make a first public-data request | [Free public access](https://www.bitpont.com/developers/free-access/) and [quickstart](https://www.bitpont.com/developers/quickstart/) |
| Inspect the machine-readable API contract | [OpenAPI specification](https://www.bitpont.com/assets/docs/bitpont-openapi.json) |
| Inspect documented operations and parameters | [API reference](https://www.bitpont.com/developers/api-reference/) |
| Check protocol-specific coverage | [Protocol coverage](https://www.bitpont.com/developers/protocol-adapters/) |
| Handle incomplete data and failed requests | [Errors and recovery](https://www.bitpont.com/developers/errors/) |
| Discuss access for a business use case | [Business integrations](https://www.bitpont.com/business/) |

## Build with public market data

Start with the [free-access guide](https://www.bitpont.com/developers/free-access/) for supported public market-discovery reads that do not require an API key. These reads can support market browsers, DeFi research tools and data dashboards. Public GET access and its limits are documented separately from partner-scoped operations.

Choose one documented resource, preserve its network and asset identifiers, and handle unavailable or partial results explicitly. Market data does not authorize wallet actions. For account-specific reads or unsigned financial-operation preparation, check the current access requirements in the official reference.

## Evaluate the integration

1. Define the user action, network and exact assets.
2. Check the current documentation for supported operations and access requirements.
3. Distinguish reading data, preparing an unsigned action and authorizing execution.
4. Preserve source timestamps, pagination and partial or unavailable states.
5. Test error handling and account changes before introducing a flow to users.

The published documentation describes public data access and separately scoped partner capabilities. Availability is operation-specific. A configured integration is not a guarantee of fresh data or successful execution.

## Keep access deliberate

Store partner credentials on your server, restrict them to the required scope and keep them out of browser bundles, issue reports and logs. A developer integration should never ask a user to submit a seed phrase or wallet private key.

Use the official reference for access conditions and current limits. This repository does not distribute the application implementation, internal adapters or operational configuration.

For an integration enquiry, see [Partnerships](PARTNERSHIPS.md). For a documentation correction, use the repository's documentation issue form. Report sensitive findings through [Security](../SECURITY.md).
