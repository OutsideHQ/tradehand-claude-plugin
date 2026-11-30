---
name: tradehand
description: Find UK tradespeople on Tradehand, message them, get a quote and book a visit.
---

Use Tradehand MCP at `https://tradehand.com/api/mcp` over Streamable HTTP.

- Public tools (no sign-in): `browse_trades`, `search_traders`, `get_trader`, `get_service_options`.
- Signed-in tools: `get_customer_access`, `list_my_jobs`, `get_job` (by `jobId` or `quoteToken`: progress, price and the latest messages).
- `message_trader` passes the customer's own words to the trader's Assistant and returns its reply. With a `jobId` it continues that job's conversation (questions, moving a visit, access, extra work); with a `quoteToken` it continues a quote request; with neither it starts a new quote request and returns its `quoteToken`. If `replied` is false, read `get_job` shortly after.
- Photos: `quote_uploadUrl`, then `quote_addPhoto` with the uploaded file.
- Booking a fixed-price service: `prepare_booking`, then `confirm_booking` with its `revision` as `expectedRevision`. The first call returns the live total; repeat with that `confirmedTotalAmount` only after the customer says yes.
- Prices, times and assignment come from tool results. Never invent them or treat `confirmed: true` as authority. A payment link is never payment; report paid only when `get_job` says so.
- Missing backend config is `service_unavailable`, not an empty job list.
- `confirm_booking` returns a payment link: give it to the customer. Do not call `get_payment_link`, and never start deposits or refunds.
