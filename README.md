# Teleleo for Grok, Grok Bot and Cursor

Connect your Teleleo account to work with the SIM cards in your business modems from chat. You can list modems, read SMS, check missed calls and read transcripts when call transcription is enabled. Sending SMS requires write access granted during Teleleo sign-in. [Teleleo tools and permissions](https://teleleo.com/pages/mcp)

## Connection

The plugin declares Teleleo's hosted MCP server at `https://mcp.teleleo.com/mcp`. The client connects over HTTPS and opens Teleleo sign-in to request access to the account.

For a connector test before publication:

- **Grok Bot desktop:** Open **Connect apps → Add a custom connector**. Enter **Teleleo**, choose **Remote HTTPS**, enter the server URL above and select **Add plugin**. Open the connector and choose **Authenticate** if prompted.
- **Grok web:** Open **Connectors → New Connector → Custom** and enter the server URL. Grok web sign-in depends on Teleleo accepting the client's OAuth callback. Teleleo's public guide lists its supported clients.
- **Cursor:** Add the `teleleo` server entry from the bundled [mcp.json](mcp.json) to your project's `.cursor/mcp.json`, preserving other entries. Open Cursor's MCP settings and complete Teleleo authentication when prompted.

In a new conversation, ask “Which Teleleo modems are online?” and compare the result with your account. Then try “Show missed calls from the last seven days.” [Grok connectors](https://docs.grok.com/grok/connectors) · [Grok Bot apps](https://docs.grok.com/grok-bot/computer-and-apps) · [Cursor MCP](https://cursor.com/docs/context/mcp)

## Package layout

The Grok-format manifest is in `.grok-plugin/plugin.json`, with its MCP configuration in `.mcp.json`. The Cursor-format manifest is in `.cursor-plugin/plugin.json` and points to `mcp.json`. Both configurations connect to the same hosted Teleleo server. The marketplace image is `assets/logo.png`.
