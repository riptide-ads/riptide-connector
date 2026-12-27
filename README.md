# Riptide connector

[Riptide](https://riptideads.com) is an ad platform for publishers and ad networks. This repo holds the plugin manifests and the skill that point AI assistants at Riptide's MCP server:

```
https://mcp.riptideads.com/mcp
```

Run delivery and revenue reports, find out why a line item isn't delivering, get ad tags, and pause or change line items. You sign in with your Riptide login (OAuth), and your assistant sees only what you can see in your workspace.

## Add it

| Client | How |
| -- | -- |
| Claude, ChatGPT, Grok | Add a custom connector with the server URL. |
| Claude Code | `claude mcp add --transport http riptide https://mcp.riptideads.com/mcp`, then run `/mcp` and sign in. |
| Cursor | Import this repo as a plugin, or copy `mcp.json` to `.cursor/mcp.json`. |
| Gemini CLI | `gemini extensions install https://github.com/riptide-ads/riptide-connector`, then run `/mcp auth riptide`. |
| Kiro | [![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=riptide&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.riptideads.com%2Fmcp%22%2C%22oauthScopes%22%3A%5B%22tenant%3Aread%22%2C%22tenant%3Awrite%22%5D%7D), then sign in when your browser opens. |

Setup steps and the full tool list: [riptideads.com/docs/connector](https://riptideads.com/docs/connector).

## Try asking

- Show yesterday's impressions and revenue by campaign.
- Why isn't my Spring Sale line item spending?
- Pause every line item in the Holiday order.
- Which placements earned the most last week?
- What's left to set up before we can serve?

## Access

Riptide asks you to allow reading only, or reading and making changes. Changes go in your workspace's audit log. The connector can't archive or delete records, change billing, or add or remove people.

To disconnect, open **Settings › Connected apps** in the Riptide console and revoke the connection.

## Help

Write to support@riptideads.com. The [privacy policy](https://riptideads.com/privacy) is on our site.

## License

MIT, for the files in this repo. The server isn't in this repo.
