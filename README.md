# Gaurmon — Antigravity Plugin

Grocery price evidence for Canadian shoppers, served directly to your Antigravity agent over MCP (`https://www.gaurmon.com/api/mcp`).

## What's Included
- **Gaurmon MCP Server (`gaurmon`):** Connects via `mcp-remote` (requires Node.js / `npx`) with Clerk OAuth sign-in on first use, exposing all 16 Gaurmon tools (`coverage`, `locate`, `stores_near`, `search_offers`, `show_offers`, `compare_items`, `shelf_prices`, `get_offer_evidence`, `price_range`, `price_history`, `get_list`, `update_list`, `update_meals`, `record_purchases`, `get_savings`, `account_status`).
- **Gaurmon Skill (`skills/gaurmon/SKILL.md`):** Teaches Antigravity how to handle first-time sign-in, check coverage first, compare unit prices (`kg`, `L`, `each`), pull flyer evidence crops for price-matching, and maintain your store-grouped shopping list and savings log.

## First-Time Sign-In
When you enable the plugin and make your first grocery query, `mcp-remote` opens your browser to sign in to `gaurmon.com` via Clerk OAuth (new accounts automatically get a free 14-day trial) and caches your token locally. If the first request times out while you're signing in, just reply once you've signed in and Antigravity will retry.
