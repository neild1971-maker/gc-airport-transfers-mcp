# GC Airport Transfers

This plugin helps you get a live quote and request a private (not shared-shuttle) airport or cruise-terminal transfer with GC Airport Transfers, on the Gold Coast and in Brisbane, Queensland, Australia, including Byron Bay and the Northern Rivers of NSW.

## Use it

Add the plugin in Claude, then connect the GC Airport Transfers connector when prompted. Sign in through the company's own sign-in page if you want to request a booking. You can ask for a quote or an availability check without signing in.

Tell Claude your pick-up, drop-off, and passenger count, and optionally the date and time in Queensland time (AEST, no daylight saving). Claude calls `get_quote` for the fare, `check_availability` when a time is known, and `request_booking` only after you confirm your name, email, phone, and trip details. A booking request stays pending until a GC Airport Transfers operator confirms it. Payment is by an emailed link, not through Claude.

Example prompts:

- Quote a transfer from Surfers Paradise to Gold Coast Airport for 2 people.
- Is a 4:30am pickup available next Tuesday from Surfers Paradise to Gold Coast Airport?
- Request a transfer from Currumbin to Brisbane Airport for 4 passengers.

## Data

The plugin folder stores nothing on your device. Quotes, availability checks, and booking requests are sent only to GC Airport Transfers' MCP gateway at https://gc-airporttransfers.com/wp-json/atb-gateway/v1/mcp. A booking request includes the trip details and the contact name, email, and phone you confirm. How that information is used and kept is described in the company's privacy policy: https://gc-airporttransfers.com.au/privacy-policy/

The plugin does not take card payments and does not invent fares. Fares come only from the live `get_quote` tool.

## License

MIT (this plugin folder). The hosted MCP service itself is a proprietary commercial service operated by GC Airport Transfers.
