---
name: slack-find-channel-id
description: Resolves a Slack channel ID from its name, including private channels that the default MCP search misses. Use when looking up a channel ID, when slack_search_channels returns no results, when a channel can't be found, when a private channel ID is needed, or when the user says "channel not found" or "can't find the channel".
---

# Slack: Find Channel ID

Use this tiered approach when `slack_search_channels` fails to find a channel (often because it defaults to public channels only).

## Tier 1 — Search with private channels included

Call `slack_search_channels` with `channel_types` explicitly set to include private channels:

- `query`: the channel name or partial name
- `channel_types`: `"public_channel,private_channel"`

If results come back, the channel ID is in the permalink (e.g. `https://hotelengine.slack.com/archives/C0123ABCD` → ID is `C0123ABCD`) or in the result metadata.

## Tier 2 — Search for messages inside the channel

If Tier 1 still returns nothing, use `slack_search_public_and_private` to find any message posted in the channel. The result will include the channel ID.

- `query`: `in:channel-name` — e.g. `in:cars-prs`
- Use `response_format: "concise"` to get the ID quickly

The result includes `Channel: #channel-name (C0123ABCD)` — extract the ID from the parentheses.

## Tier 3 — Manual fallback

If both MCP approaches fail (the bot is not a member of the channel and has no message history there), ask the user to:

1. Open Slack and right-click the channel name
2. Select **View channel details**
3. Scroll to the bottom of the **About** tab — the channel ID is listed there (e.g. `C0123ABCD`)

## Example

User: "Send a message to `#cars-prs` — the channel ID lookup keeps failing."

1. Call `slack_search_channels(query="cars-prs", channel_types="public_channel,private_channel")`
2. If no result → call `slack_search_public_and_private(query="in:cars-prs", response_format="concise")`
3. If still no result → ask the user for the channel ID via Slack UI steps above
