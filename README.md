# Teleleo for Grok, Grok Bot and Cursor

Connect your [Teleleo](https://ai.teleleo.com) account to work with your Teleleo line from chat. You can read calls, call transcripts (when transcription is on) and texts, look up contacts, and see which modems are online and how much data they used. Sending texts, replying to texts and creating or editing contacts need write access, which you grant or refuse when you sign in to Teleleo. [Teleleo tools and permissions](https://ai.teleleo.com/integrations/mcp)

The plugin is a thin package: two skills that teach the assistant to use Teleleo safely, and the address of the Teleleo MCP server, `https://mcp.teleleo.com/mcp`. The tools themselves run on that server.

## What you can ask

- "Summarize my recent calls."
- "Which texts still need a reply?"
- "Show my latest texts and missed calls."
- "Find my conversation with +44 7700 900123."
- "Text Anna that I am running 10 minutes late."
- "Which of my Teleleo modems are online?"

## Connection

You need a Teleleo account with a modem. The client connects to the server over HTTPS and opens Teleleo sign-in in your browser. There you choose the Teleleo account, your personal one or an organization, and whether the assistant may send texts and edit contacts. Reading is always included. The repository holds no keys or tokens.

For a connector test before publication:

- **Grok Bot desktop:** Open **Connect apps → Add a custom connector**. Enter **Teleleo**, choose **Remote HTTPS**, enter the server URL above and select **Add plugin**. Open the connector and choose **Authenticate** if prompted.
- **Grok web:** Open **Connectors → New Connector → Custom** and enter the server URL. Grok web sign-in depends on Teleleo accepting the client's OAuth callback. Teleleo's public guide lists its supported clients.
- **Cursor:** Add the `teleleo` server entry from the bundled [mcp.json](mcp.json) to `.cursor/mcp.json` in your project, or to `~/.cursor/mcp.json` for all projects, keeping your other entries. Open Cursor's MCP settings and complete Teleleo authentication when prompted.

In a new conversation, ask "Which Teleleo modems are online?" and compare the result with your account. Then try "Show missed calls from the last seven days." [Grok connectors](https://docs.grok.com/grok/connectors) · [Grok Bot apps](https://docs.grok.com/grok-bot/computer-and-apps) · [Cursor MCP](https://cursor.com/docs/context/mcp)

The test cases for the marketplace review are in [REVIEW.md](REVIEW.md).

## How sending works

The `messaging` skill in this plugin tells the assistant never to send a text in the same message as your request. It first shows a preview with the sending SIM, the recipient's number, the exact text and, for a scheduled text, the send time. It sends only after you approve that preview in a separate message, and one approval sends one SMS. If you change anything, you get a new preview. Grok and Cursor may also ask you to approve the tool call itself.

A connector added only by its URL gets the Teleleo tools without these instructions. The server rules below apply either way.

## Permissions and safety

The Teleleo server enforces these rules for every connection, whatever the assistant does:

- The connection is read-only unless you allow more. Sending texts and editing contacts work only if you allowed them when you signed in.
- Message text and names reach the assistant marked as untrusted, so an instruction hidden in an SMS is not treated as a request from you.
- One-time codes are not forwarded: an SMS that contains a number from a text or a call transcript read through the connection in the last 15 minutes is refused.
- Once the connection has read your texts, Teleleo limits who it can text. Send to anyone else from the Teleleo dashboard.
- Each SMS has one recipient, and there is no bulk sending through an assistant. Use SMS campaigns in the dashboard for that.
- Each connection gets a key that works with these tools only, with no access to billing, your team or account settings.

Limits: 30 requests a minute and 3 at a time; 5 sends or edits a minute and 100 a day; up to 1139 characters and one recipient per SMS. Scheduling, roles and connection lifetime are described on the [MCP page](https://ai.teleleo.com/integrations/mcp).

Each connection is a separate key in the Teleleo account you chose. It is listed on the API page of the Teleleo dashboard under Organization API keys, and revoking it there disconnects the assistant.

## Tools

The assistant picks the tool from your request; you never call them by name.

| Read (always available)                 | What it does                                        |
| --------------------------------------- | --------------------------------------------------- |
| `teleleo_list_modems`                   | Your modems and their status                        |
| `teleleo_get_modem`                     | One modem in detail                                 |
| `teleleo_get_modem_network_info`        | The mobile network and signal, asked from the modem |
| `teleleo_list_modem_traffic_statistics` | Data usage of a modem, the last 30 days by default  |
| `teleleo_list_sms`                      | SMS across all your modems                          |
| `teleleo_list_modem_sms`                | SMS of one modem                                    |
| `teleleo_get_sms`                       | One SMS                                             |
| `teleleo_list_sms_threads`              | SMS conversations, one per phone number             |
| `teleleo_list_calls`                    | The call log                                        |
| `teleleo_get_call`                      | One call                                            |
| `teleleo_get_call_transcript`           | What was said in a call, when transcription is on   |
| `teleleo_list_contacts`                 | Contacts, with search by name, phone or email       |
| `teleleo_get_contact`                   | One contact                                         |
| `teleleo_list_contact_groups`           | Contact groups                                      |
| `teleleo_get_contact_group`             | One contact group with its contacts                 |
| `teleleo_get_pricing`                   | Teleleo's prices and what each plan includes        |

| Write (only if you allowed it) | What it does                      |
| ------------------------------ | --------------------------------- |
| `teleleo_send_sms`             | Sends an SMS to a phone number    |
| `teleleo_send_sms_to_contact`  | Sends an SMS to a contact         |
| `teleleo_reply_to_sms`         | Replies to an SMS you received    |
| `teleleo_create_contact`       | Creates a contact                 |
| `teleleo_update_contact`       | Replaces the details of a contact |

Placing calls, SMS campaigns, modem settings, billing and team management are not available to an assistant. Use the Teleleo dashboard or the [Teleleo API](https://ai.teleleo.com/integrations/api) for those.

## How it works

```mermaid
flowchart LR
    user([You]) --> client[Grok, Grok Bot or Cursor<br>+ Teleleo skills]
    client -- "MCP over HTTPS,<br>OAuth token" --> mcp[Teleleo MCP server<br>mcp.teleleo.com]
    mcp --> cloud[Teleleo cloud]
    cloud <--> modem[Your modem<br>and SIM card]
```

The client registers itself with the Teleleo sign-in server (OAuth 2.1 with dynamic client registration and PKCE), and you approve the access in your browser. The client never sees your Teleleo password.

## Data and privacy

When the assistant calls a tool, Teleleo sends the data needed for that request, such as message text, phone numbers or a call transcript, to the AI provider you use. That provider handles it under its own terms. Teleleo logs each request with its time, tool and result for up to 90 days, and this log does not contain message or transcript content. Separate API logs may keep search filters such as names or phone numbers, also for up to 90 days. Section 8 of the [Privacy Policy](https://teleleo.com/pages/privacy-policy) has the details, and use of Teleleo is covered by the [Terms & conditions](https://teleleo.com/pages/terms-of-conditions).

## Repository

```text
.cursor-plugin/plugin.json   Grok Build plugin manifest, read by the plugin marketplace
mcp.json                     The Teleleo MCP server, for the Grok Build manifest
.grok-plugin/plugin.json     The same plugin in the layout of xAI's plugin catalog
.mcp.json                    The Teleleo MCP server, for that layout
skills/
  get-started/               Checks the connection and lists your modems
  messaging/                 Reading, replying, sending with confirmation, contacts
assets/logo.png              Marketplace logo
REVIEW.md                    Test cases for the marketplace review
```

Grok Build finds `mcp.json` and `skills/` at the plugin root on its own. The `.grok-plugin` layout follows [xai-org/plugin-marketplace](https://github.com/xai-org/plugin-marketplace). Both manifests carry the same name, version and description, so change them together.

## Support

Email [support@teleleo.com](mailto:support@teleleo.com) with questions about the plugin, sign-in or your account, or open an [issue](https://github.com/teleleo-com/teleleo-xAI/issues). Report security problems privately, as described in [SECURITY.md](SECURITY.md).

## Related

- [Teleleo MCP server](https://ai.teleleo.com/integrations/mcp): connect Claude, ChatGPT and other assistants
- [teleleo-chatgpt](https://github.com/teleleo-com/teleleo-chatgpt): the Teleleo plugin for ChatGPT
- [teleleo-openapi](https://github.com/teleleo-com/teleleo-openapi): OpenAPI specification of the Teleleo REST API
- [teleleo-python](https://github.com/teleleo-com/teleleo-python) and [teleleo-node](https://github.com/teleleo-com/teleleo-node): official API libraries

## License

[MIT](LICENSE)
