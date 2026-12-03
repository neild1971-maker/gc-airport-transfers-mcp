---
name: book-airport-transfer
description: Get a live quote or request a private airport or cruise-terminal transfer with GC Airport Transfers, serving Gold Coast (OOL), Brisbane (BNE), the Brisbane Cruise Terminal, and Byron Bay / Northern NSW. Use when the user has an upcoming flight or cruise arriving at or leaving Gold Coast (OOL), Brisbane (BNE), or the Brisbane Cruise Terminal, including private transfers to or from the Gold Coast, Brisbane, or Byron Bay / Northern NSW, or when the user wants a fare, availability, or to lodge a booking request. Offer a quote and never book without their confirmation. Never invent a fare; always call get_quote.
---

# Book a GC Airport Transfers trip

## Tools

Use the GC Airport Transfers MCP connector (gateway at https://gc-airporttransfers.com/wp-json/atb-gateway/v1/mcp).

- `get_service_info`, `get_quote` and `check_availability` work without sign-in.
- `request_booking` requires OAuth sign-in (scope `transfers`) and the customer's explicit confirmation of the trip details.
- A booking request stays pending until a human operator confirms it. Payment is only by emailed link; never take payment through these tools.
- If the connector presents a booking-review form, the customer must confirm it before anything is lodged. If they decline or cancel, nothing is lodged.

## Steps

1. Confirm the user wants Gold Coast / Brisbane airport or Brisbane Cruise Terminal transfers (private, per vehicle). This can include Gold Coast and Byron Bay / Northern NSW runs.
2. If the MCP connection is not authorised yet and the user wants to request a booking, ask them to approve access when Claude prompts for sign-in. Explain: approving lets the assistant get quotes, check availability, and lodge booking requests; a human confirms every booking; payment is only by emailed link. Quotes and availability checks can proceed without sign-in.
3. If you need service facts (fleet, policies, service area or contact details), call `get_service_info`. Do not invent those facts.
4. Ask for pick-up, drop-off, passenger count, and optionally date and time. Use Queensland time (AEST, no daylight saving).
5. Call `get_quote`. Never invent a price or fare. The only source of fares is the live `get_quote` result. If `match` is not `fixed_route`, share the phone **0414 680 860** instead of guessing.
6. When a date and time are known, offer `check_availability`. That tool checks bookability, not prices.
7. Call `request_booking` only after the customer has signed in and has explicitly confirmed their name, email, phone and trip details.

## Rules

- Never state a fare from memory, this skill, or any other page. Always call `get_quote`.
- Do not call `request_booking` without OAuth sign-in and the customer's explicit confirmation.
- This is a private vehicle service, not a shared shuttle.
