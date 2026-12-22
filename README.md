# GC Airport Transfers MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-neild1971-maker-gc-airport-transfers-mcp-9847b7bf/badge.svg)](https://www.tensorblock.co/mcp/servers/github-neild1971-maker-gc-airport-transfers-mcp-9847b7bf)

Hosted remote [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) server for **GC Airport Transfers** — private (not shared-shuttle) airport and cruise transfers on the Gold Coast and Brisbane, Queensland, Australia (also Byron Bay / Northern Rivers NSW).

This repository is documentation only. There is no application source code here. The live server is operated by GC Airport Transfers.

## Remote endpoint

- **URL:** `https://gc-airporttransfers.com/wp-json/atb-gateway/v1/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** `get_service_info`, `get_quote` and `check_availability` can be called without signing in. `request_booking` requires OAuth 2.1 with PKCE. Payment is never taken through the MCP tools.

## Official MCP Registry

- **Name:** `com.gc-airporttransfers/booking`
- **Version:** `2.4.4` (latest)
- **Registry search:** https://registry.modelcontextprotocol.io/v0.1/servers?search=com.gc-airporttransfers/booking&version=latest

## Tools

| Tool | Sign-in | Purpose |
| --- | --- | --- |
| `get_service_info` | Not required | Fleet, policies, service area and contact details |
| `get_quote` | Not required | Exact fixed-price quote for a route (read-only) |
| `check_availability` | Not required | Whether a pick-up date and time can be booked (read-only) |
| `request_booking` | Required | Lodges a booking request for the operator to confirm |

The operator confirms every booking. The customer pays by an emailed link, not through the MCP tools.

## Website and docs

- Website: https://gc-airporttransfers.com.au
- AI / MCP gateway docs: https://gc-airporttransfers.com.au/ai-agent-gateway/

## Client configuration (remote)

Example for an MCP client that supports a remote Streamable HTTP server:

```json
{
  "mcpServers": {
    "gc-airport-transfers": {
      "url": "https://gc-airporttransfers.com/wp-json/atb-gateway/v1/mcp"
    }
  }
}
```

Connect with an MCP client and call `get_quote` or `check_availability` without signing in. When the client calls `request_booking`, the server returns `401` with a `resource_metadata` pointer until the client completes OAuth.

## Plugin packages

- [`agent-plugin/`](agent-plugin/): portable [Agent Plugins](https://agent-plugins.org/specification) package for clients that support that format.
- [`claude-plugin/`](claude-plugin/): bundle for the Claude directory.

## License

MIT (this documentation repository). The hosted MCP service itself is a proprietary commercial service operated by GC Airport Transfers.
