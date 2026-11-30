# Tradehand for Claude

Find UK tradespeople, message them, get a quote and book a visit, all from Claude.

## What you can do

- Find trades and local tradespeople by trade and place
- See a tradesperson's services and fixed prices
- Message the trader on a job, or start a quote request in your own words
- Add photos to a quote request
- See each job's progress and price
- Book a fixed-price visit once you say yes

Booking gives you a secure payment link. Claude never handles your card.

## Data

The plugin talks only to `https://tradehand.com/api/mcp`. Without sign-in it sends only your search: the trade, place or postcode. Signed in, it sends what you ask Claude to send: messages, photos, and for a booking your name, address, phone and email. Tradehand stores these on your job. See the [privacy policy](https://tradehand.com/privacy).

## Install

### Connector

In Claude, add a custom connector:

- MCP endpoint: `https://tradehand.com/api/mcp` (Streamable HTTP)
- Auth callback: `https://claude.ai/api/mcp/auth_callback`

Sign in when Claude asks, then ask it to find a tradesperson near you.

### Plugin

This directory is the public Claude plugin package (`tradehand` 0.2.0). Install it, then use the MCP endpoint above.

## Package

- Homepage: [tradehand.com/developers](https://tradehand.com/developers)
- Repository: [github.com/Humanleap/tradehand-claude-plugin](https://github.com/Humanleap/tradehand-claude-plugin)
- License: MIT
- Publisher: Outside HQ LTD
