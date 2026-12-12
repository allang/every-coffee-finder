# Every Coffee Finder

Search a live catalog of specialty coffees across roasters. Explore tasting notes,
processing methods, origins, house tiers and stock. Look up individual lots or
continue a search. The finder is free and read-only. It cannot place orders,
take payments, modify listings or access personal accounts.

Try “Show three coffees with strawberry notes” or “Find two washed coffees
from Ethiopia listed in stock, then check the details of the first one.”

## ChatGPT and Codex

For clients that support a custom remote MCP server, use Streamable HTTP with
`https://everycoffee-finder.vercel.app/mcp/chatgpt` and no sign-in.
The [portable plugin](plugins/chatgpt) includes the server and a search skill.
For a repository marketplace in Codex, run these commands.

    codex plugin marketplace add allang/every-coffee-finder
    codex plugin add every-coffee-finder@every-coffee

## Claude

In Claude Code, use the [Claude plugin](plugins/claude) and run this command.

    /plugin install every-coffee-finder --marketplace allang/every-coffee-finder

For a custom Claude connector use `https://everycoffee-finder.vercel.app/mcp/claude`
with no authentication.

## Muse

The [Muse connector guide](connectors/muse) documents the production server
at `https://everycoffee-finder.vercel.app/mcp/muse` and its tool schemas.
The guide is for connector setup and review. Muse controls directory access.

## Availability

These are direct distribution instructions. Platform directory approval and
visibility are separate. See [releases](https://github.com/allang/every-coffee-finder/releases)
for packages and [Every Coffee](https://every.coffee) for the website.

[Reference](https://everycoffee-finder.vercel.app/tools.html) · [Privacy](https://everycoffee-finder.vercel.app/privacy.html) · [Terms](https://everycoffee-finder.vercel.app/terms.html) · [Support](https://everycoffee-finder.vercel.app/support.html)
