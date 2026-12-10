# Plain — Cursor Plugin

Connect [Cursor](https://cursor.com) to your [Plain](https://plain.com) workspace. Manage support threads, customers, tenants, and help center articles directly from your editor using the Plain MCP server.

## What's included

- **MCP Server** — Connects to Plain's remote MCP server (`https://mcp.plain.com/mcp?tools=core`) with OAuth authentication. Uses Plain's [smaller tool list](https://www.plain.com/docs/integrations/mcp-server#use-a-smaller-tool-list), because Cursor caps how many tools a server can list. No API keys required.
- **Rules** — Contextual guidelines that help the AI agent use Plain tools effectively.

## Installation

Install from the Cursor plugin marketplace, or add manually:

1. Clone this repository into your Cursor plugins directory
2. Restart Cursor
3. When prompted, authenticate with your Plain account via OAuth

## Tools

Once installed, the AI agent can:

- **Threads**: find, search and read threads, reply, add notes, assign, label, snooze, mark done, and set thread fields
- **Customers and accounts**: look up customers and accounts, view their threads, and update records
- **Help center**: search, read, and create or update articles
- **Workspace**: get your profile, your assigned threads, and thread metrics

## Authentication

Plain MCP uses OAuth — no API keys needed. On first use, a browser window will open for you to select your Plain workspace and authorize access.

## Examples

Ask the agent things like:

- *"Show me my assigned threads"*
- *"Search for threads from customer@example.com"*
- *"Draft a reply to thread X"*
- *"What help center articles do we have about billing?"*
- *"Create a new customer record for Acme Corp"*

## Links

- [Plain](https://plain.com)
- [Plain MCP documentation](https://plain.com/docs/mcp-server)
- [Cursor plugin docs](https://cursor.com/docs/reference/plugins)

## License

MIT
