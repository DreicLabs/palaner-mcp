<p align="center">
  <img src="logo.png" width="120" alt="Palaner">
</p>

# Palaner MCP server

**More than 1.5 million upcoming events, in any city, for your AI agent.**

Palaner collects events from 90+ sources (Eventbrite, Meetup, Resident Advisor,
DICE, Songkick, Bandsintown, Luma, Ticketmaster and many more) into one
deduplicated database. Connect it to Claude, Cursor, VS Code, Cline, Gemini CLI
or any MCP client, and your agent answers "what's on?" with one tool call
instead of crawling the web. Results are ranked for you, with the reason
attached to each one.

```
https://api.palaner.com/mcp
```

- **Remote server.** Streamable HTTP. Nothing to install or run.
- **Sign in with your Palaner account** (OAuth). Free plan: 100 searches a month.
- **Every result links back** to the original listing, so tickets are bought where they were listed.

> This repository holds the documentation for the hosted server. The server
> itself is run by Palaner; its source code is not public.

## Connect it

### Claude (web and desktop)

Settings → Connectors → **Add custom connector**, then paste
`https://api.palaner.com/mcp` and sign in.

### Claude Code

```bash
claude mcp add --transport http palaner https://api.palaner.com/mcp
```

### Cursor

`~/.cursor/mcp.json`

```json
{
  "mcpServers": {
    "palaner": { "url": "https://api.palaner.com/mcp" }
  }
}
```

### VS Code

`.vscode/mcp.json`

```json
{
  "servers": {
    "palaner": { "type": "http", "url": "https://api.palaner.com/mcp" }
  }
}
```

### Cline

`cline_mcp_settings.json`

```json
{
  "mcpServers": {
    "palaner": { "type": "streamableHttp", "url": "https://api.palaner.com/mcp" }
  }
}
```

### Gemini CLI

`~/.gemini/settings.json`

```json
{
  "mcpServers": {
    "palaner": { "httpUrl": "https://api.palaner.com/mcp" }
  }
}
```

The first call opens Palaner's sign-in page in your browser. After that your
agent stays connected until you revoke it in Palaner's settings.

## What your agent can do

| Area | Tools |
|---|---|
| Find events | `search_events`, `recommend_events`, `get_event`, `search_event_groups`, `find_place` |
| Plans | `add_to_plans`, `my_plans`, `add_to_calendar`, `mark_busy`, `hide_event` |
| Your taste | `get_my_profile`, `remember_preference`, `forget_preference`, `set_profile_field`, `set_professional_profile`, `set_mood`, `set_circumstance`, `downweight_category`, `bend_feed`, `record_feedback` |
| Where and how | `set_city`, `set_feed_radius`, `set_display_currency` |
| Music | `connect_spotify`, `connect_apple_music`, `connect_youtube_music` |
| Friends | `friend_lookup`, `who_is_going`, `suggest_people`, `connect_with`, `set_group_consent`, `find_group_venue` |
| Food | `find_restaurant_deals` |

No tool calls a language model. Each one is a query against real listings and
your own Palaner profile; the reasoning and the wording stay with your agent.

## Example

> **You:** What's on near me tonight that I'd actually like?
>
> **Your agent** calls `find_place`, `get_my_profile`, then `recommend_events`,
> and answers with tonight's events ranked for you, each with why it was picked
> and a link to the listing.

## Privacy

Palaner shares with your agent only what you have chosen to share, and a
friend's details only as far as that friend allows. You can disconnect an
agent at any time from Palaner's settings.

- Privacy policy: https://palaner.com/privacy
- Terms: https://palaner.com/tos

## Links

- Palaner for agents: https://palaner.com/mcp
- Official MCP registry: `com.palaner/mcp`
- Palaner on the web, iPhone and Android: https://palaner.com
- Questions: hello@palaner.com
