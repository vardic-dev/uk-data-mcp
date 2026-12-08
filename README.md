# Vardic UK data MCP server

A hosted [Model Context Protocol](https://modelcontextprotocol.io) server for official UK data. It gives any MCP client 18 read-only tools over DVLA vehicle and MOT records, Companies House, sanctions lists, EORI, postcodes and fuel prices.

- Endpoint: `https://api.vardic.dev/mcp` (Streamable HTTP)
- Works with any MCP client that supports remote servers
- Registry name: `dev.vardic/uk-data`
- Docs: <https://vardic.dev/docs/ai-agents>

This repository holds the listing metadata and setup notes. The server runs at Vardic; there is nothing to install.

## Tools

All 18 tools are read-only. Every result names its sources and dates and carries the licence text to show.

| Area | Tools |
|---|---|
| Vehicle | `vehicle_lookup`, `vehicle_lookup_bulk` |
| Company | `company_check`, `company_search`, `company_officers`, `company_persons_with_significant_control`, `company_charges`, `company_filing_history`, `company_ownership`, `eori_check` |
| Sanctions | `sanctions_screen`, `sanctions_screen_bulk`, `sanctions_lists` |
| Location | `postcode_check`, `fuel_prices_nearest`, `fuel_station`, `fuel_price_history` |
| Monitoring | `monitoring_list_watches` |

- `vehicle_lookup`: DVLA record, full MOT history with defects and mileage checks, by registration.
- `company_ownership`: walks corporate persons with significant control up the chain and screens each owner against the sanctions lists. A screening aid, not a legal determination.
- `sanctions_screen`: fuzzy matching against the UK Sanctions List, the US OFAC lists and the EU list where available.
- `postcode_check`: ONS area codes and names, location, flood risk and local crime and schools data for a Great Britain postcode.
- `fuel_prices_nearest`: forecourts near a postcode with the current price of one fuel, from the government Fuel Finder data.

## Authentication

A free Vardic API key, sent as a bearer token:

```
Authorization: Bearer <your Vardic API key>
```

- Get a free key at <https://vardic.dev/signup>. No card is needed.
- The free plan includes 100 vehicle lookups a month, plus a free allowance on the other products.
- A sandbox key (`vd_test_...`) is free and returns sample data. Sandbox calls are never counted.
- Clients that support OAuth can sign in to a Vardic account instead of using a key.
- A tool call uses the same allowance and rate limit as the matching REST call on your plan. See <https://vardic.dev/docs/rate-limits>.

## Connect

Most clients take a URL and a header. Generic remote-server configuration:

```json
{
  "mcpServers": {
    "vardic": {
      "type": "http",
      "url": "https://api.vardic.dev/mcp",
      "headers": { "Authorization": "Bearer ${VARDIC_API_KEY}" }
    }
  }
}
```

For a client that only supports local (stdio) servers, bridge with [`mcp-remote`](https://www.npmjs.com/package/mcp-remote):

```json
{
  "mcpServers": {
    "vardic": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://api.vardic.dev/mcp", "--header", "Authorization:${AUTH_HEADER}"],
      "env": { "AUTH_HEADER": "Bearer vd_test_your_sandbox_key" }
    }
  }
}
```

Config key names differ between clients; check yours for the exact shape.

## Try it

- "Check the MOT history of AB12CDE" (sandbox vehicle)
- "Screen Example Trading Sanctioned LLC against the sanctions lists" (sandbox name)
- "Who owns company 09999997?" (sandbox ownership chain)

## Other ways in

- REST API and OpenAPI: <https://vardic.dev/docs>
- SDKs: [`vardic` for JavaScript](https://github.com/vardic-dev/vardic-node) and [`vardic` for Python](https://github.com/vardic-dev/vardic-python)

## Licence

The listing metadata in this repository is MIT licensed. Data returned by the server carries its own licence text (for example the Open Government Licence) in every result.

Vardic
