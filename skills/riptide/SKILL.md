---
name: riptide
description: Connect to Riptide, an ad platform for publishers and ad networks, to report on ad delivery and revenue, find out why a line item isn't delivering, get placement ad tags, and pause or change line items. Use when the user asks about their Riptide workspace, campaigns, line items, placements, publishers or deals.
homepage: https://riptideads.com/docs/connector
---

# Riptide

Riptide's tools come from its MCP server at `https://mcp.riptideads.com/mcp` (streamable HTTP, OAuth). The user needs a Riptide login.

## Connect

If the Riptide tools aren't available, help the user add the server:

- Claude Code: `claude mcp add --transport http riptide https://mcp.riptideads.com/mcp`, then `/mcp` to sign in.
- Other clients: add a remote MCP server or custom connector with the URL above, then sign in when the browser opens.

Steps for each client: https://riptideads.com/docs/connector

Never ask the user to paste a Riptide password or API key into the chat.

## Which tool to use

| The user wants | Tool |
| -- | -- |
| Impressions or revenue over time, by campaign, publisher or placement | `run_report` |
| Why a line item isn't delivering | `diagnose_delivery` |
| Whether a line item is serving now, and its progress | `get_line_item_delivery` |
| How many impressions a placement could deliver | `forecast_delivery` |
| To find a record by name or ID | `search`, then `fetch` for its details |
| A placement's ad tag | `get_placement_tags` |
| A publisher's ads.txt or app-ads.txt | `preview_ads_txt` |
| What's left to set up | `get_setup_status` |
| Which workspace is connected, and their roles | `whoami` |
| To pause or resume line items | `pause_or_resume_line_item` |
| To change price, budget, goals, dates or creatives | `update_line_item` |
| To add a publisher, placement or deal | `create_publisher`, `create_placement`, `create_deal` |

## Before a change

- Find the exact record with `search` first. If several match, ask which one.
- Tell the user what will change, with the old and new values, before changing a price, budget or date.
- New placements and deals start active. Say so before creating one.
- A deal with no buyer seats named is open to every seat. Confirm that's what the user wants.
- Archiving, deleting, billing and people are managed only in the Riptide console.
