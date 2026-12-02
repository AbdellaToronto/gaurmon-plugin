---
name: gaurmon
description: >-
  Look up real local grocery flyer deals, unit prices (per kg, L, or item),
  everyday shelf prices, flyer image evidence for price-matching, store-grouped
  shopping lists, meal plans, and grocery savings via the Gaurmon MCP server.
  Use whenever the user asks what groceries are on sale near a Canadian postal
  code, wants to compare prices across nearby stores, wants to build a budget
  grocery list, or wants to track grocery savings.
---

# Gaurmon Grocery Price Intelligence

Use the `gaurmon` MCP server tools for real, evidence-backed grocery pricing across Canadian grocery banners (including No Frills, FreshCo, Food Basics, Metro, Loblaws, Sobeys, Walmart, Farm Boy, Longo's, Rabba, Giant Tiger, Adonis, Galleria Supermarket, and more as coverage expands).

## First-Time Sign-In (Important)

The `gaurmon` MCP server connects via `mcp-remote` with Clerk OAuth. On a user's first request (or if their cached token expired), `mcp-remote` opens a Clerk sign-in window in the user's browser. **You will not receive an automatic notification when the user finishes signing in**, so the initial tool call may time out or return a connection/auth error while the browser sign-in is in progress.

- **Do not treat a first-call timeout or auth/connection error as a broken server.**
- Instead, tell the user that a browser window should have opened to sign in to `gaurmon.com` (new accounts automatically get a free 14-day trial), and ask them to reply once they've completed sign-in so you can retry.
- Once the user confirms they signed in, **retry their request** (or call `account_status` to confirm authentication, then run the query). Only report an error if the retry still fails after sign-in is confirmed.

## Workflow

1. **Check location & coverage first when unsure:**
   - Call `locate` to validate a postal code (e.g. `"M6H 2B6"`), FSA (`"M6H"`), or `"lat,lng"`.
   - Call `coverage` before telling a user something isn't on sale — it lists active banners, offer counts, flyer end dates, and known gaps (e.g. everyday shelf prices are No Frills only, with Statistics Canada averages as a labelled fallback).
   - Call `stores_near` to see which stores within `radiusKm` have active flyers this week.

2. **Search & compare real prices:**
   - Use `search_offers` with `query`, `near`, and optional `aisle`, `banners`, `attributes` (e.g. `["halal"]`, `["organic"]`), `unit` (`"kg"`, `"l"`, `"each"`), and `sort: "unit_price"` to find the best comparable deals.
   - Use `compare_items` to compare a basket of multiple items across nearby stores at once.
   - Use `shelf_prices`, `price_range`, and `price_history` when checking whether a flyer price is actually a good deal compared with everyday prices or recent weeks.
   - Never invent prices or claim an item is on sale without a tool result. Keep the disclaimer in mind: Gaurmon is not affiliated with any retailer, and prices should be confirmed in store.

3. **Flyer evidence & cards:**
   - Use `get_offer_evidence` with an `offerId` when the user wants the underlying flyer image crop to verify or price-match in store.
   - Use `show_offers` to present a curated list of `offerId`s in your chosen order when the host supports MCP App cards.

4. **Shopping list, meals & savings:**
   - Use `get_list` / `update_list` to maintain the user's grocery list.
   - Use `update_meals` to save planned meals tied to this week's deals.
   - Use `record_purchases` and `get_savings` to log what was bought and estimate savings against typical nearby prices.
