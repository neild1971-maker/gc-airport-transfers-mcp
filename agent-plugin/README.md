# GC Airport Transfers (Agent Plugin)

Portable [Agent Plugins](https://agent-plugins.org/specification) package (specification 1.1.0) for GC Airport Transfers, a private (not shared-shuttle) airport and cruise-terminal transfer service on the Gold Coast and in Brisbane, Queensland, Australia, including Byron Bay and the Northern Rivers of NSW.

- `plugin.json` is the plugin manifest.
- `mcp.json` points to the remote MCP server over Streamable HTTP: https://gc-airporttransfers.com/wp-json/atb-gateway/v1/mcp
- `skills/book-airport-transfer/SKILL.md` explains how an assistant should quote, check availability and request a booking.
- `assets/icon.png` is the plugin icon.

Quotes, availability checks and service information work without signing in. A booking request needs the customer's OAuth sign-in and explicit confirmation, and stays pending until a GC Airport Transfers operator confirms it. Payment is by an emailed link, not through the assistant. Fares come only from the live `get_quote` tool.

The Claude directory bundle is kept separately in [`../claude-plugin/`](../claude-plugin/).

## License

MIT (this plugin folder). The hosted MCP service itself is a proprietary commercial service operated by GC Airport Transfers.
