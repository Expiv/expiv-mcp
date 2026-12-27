<p align="center">
  <a href="https://expiv.com/en/mcp"><img src="assets/banner.png" alt="Expiv. Your trip. Planned your way." width="720"></a>
</p>

<h1 align="center">Expiv MCP</h1>

<p align="center">
  Plan trips and find live flights, hotels and tours from the AI app you already use.
</p>

<p align="center">
  <a href="https://expiv.com/en/mcp"><b>Get started</b></a> ·
  <a href="https://claude.ai/directory/expiv">Add to Claude</a> ·
  <a href="https://expiv.com">expiv.com</a> ·
  <a href="https://expiv.com/en/contact">Contact</a>
</p>

Expiv is a trip planner. This MCP server connects it to ChatGPT, Claude, Gemini, Grok, Muse, Cursor and any other app that supports MCP. Ask for a flight, a hotel or a whole trip, and you get real prices with a link to book.

It is free to use, and you can search without an account. There is nothing to install.

```
https://expiv.com/api/mcp
```

## What you can ask

> Find a direct flight from London to Rome on Friday for two people.

> I need a hotel in Lisbon under 150 euros a night, with breakfast and free cancellation.

> What can we do in Barcelona on Saturday with two kids?

> Plan 10 days in Japan in April: Tokyo, Kyoto and Osaka. Keep it relaxed.

> It's going to rain on Wednesday. Move the walking tour to Thursday.

> How much of our budget is left?

## Connect your app

| App | How to add Expiv |
| --- | --- |
| **Claude** | Open [Expiv in the Claude directory](https://claude.ai/directory/expiv) and click Connect. |
| **ChatGPT** | Open Plugins, click +, then Add custom MCP server. Paste the address and choose OAuth. |
| **Gemini** | On a computer, go to Settings, Connected Apps, Add a custom app. Google offers this only in the US for now. |
| **Grok** | Click Connect apps, then Add a custom connector. |
| **Muse** | Go to Settings, Connectors, Add custom connector. |

The [setup page](https://expiv.com/en/mcp) has the steps for each app.

**Cursor**, in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "expiv": {
      "url": "https://expiv.com/api/mcp"
    }
  }
}
```

**VS Code**, in `.vscode/mcp.json`:

```json
{
  "servers": {
    "expiv": {
      "type": "http",
      "url": "https://expiv.com/api/mcp"
    }
  }
}
```

**Claude Code**:

```bash
claude mcp add --transport http expiv https://expiv.com/api/mcp
```

## Tools

### Search, no account needed

| Tool | What it does |
| --- | --- |
| `search_flights` | Live flight prices, one way or round trip. Filter by airline, stops or departure time. |
| `search_hotels` | Live hotel prices for your dates, by city or by hotel name. Filter by price, stars, guest score, meals, free cancellation and more. |
| `search_attractions` | Tours, activities and attraction tickets for the day you pick. |

### Your trips, after you sign in

| Tool | What it does |
| --- | --- |
| `get_started` | Shows what Expiv can do for you and your daily limits. |
| `get_account_context` | Shows which account is connected and what you allowed. |
| `list_trips` | Lists your trips. |
| `get_trip` | Opens one trip with its days and stops. |
| `get_trip_url` | Gives you the link to open a trip in Expiv. |
| `create_trip` | Starts a new private trip with a plan for every day. |
| `update_trip` | Changes the name, dates or travelers. |
| `modify_route` | Adds or moves a city. |
| `modify_itinerary` | Adds, edits, moves or removes things in your plan. |
| `get_notes`, `modify_notes` | Reads and edits notes and checklists. |
| `get_budget`, `modify_budget` | Shows what you spent and what is left, and adds expenses. |
| `search_travel_options` | Searches for a saved trip, so you can keep what you like. |
| `add_option_to_trip` | Saves a flight, hotel or activity to your trip. It does not book it. |
| `get_hotel_information` | Answers questions about a hotel and its rooms. Needs a paid plan. |

## Good to know

**Is it really free?** Yes. Searching is free, and so is planning on the free plan. Both have a daily limit.

**Can the AI book or pay for me?** No. You get a link, check the full price on Expiv and pay there yourself. Never give your card details to an AI.

**What can the AI see?** Only what you allow when you connect. You can disconnect at any time in Expiv, under Settings, AI assistants.

**It changed something I didn't want.** Every change shows in your trip. Fix it there or ask the AI to put it back.

## For developers

| | |
| --- | --- |
| Address | `https://expiv.com/api/mcp` |
| Transport | Streamable HTTP |
| Sign in | OAuth 2.1 with PKCE and dynamic client registration. Search works without it. |
| Registry file | [`server.json`](server.json) |

Expiv runs the server, so this repository holds the setup files and docs and not the source code.

## Help

Found a problem or have an idea? [Open an issue](../../issues) or write to [contact@expiv.com](mailto:contact@expiv.com). Please keep booking details and personal information out of public issues.

[Privacy](https://expiv.com/en/privacy) · [Terms](https://expiv.com/en/terms) · [AI trip planner](https://expiv.com/en/planner)

<sub>Product names belong to their owners. Expiv is a separate company.</sub>
