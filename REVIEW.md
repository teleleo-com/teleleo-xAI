# Review cases

These cases are for the marketplace review and for testing a new version before it is submitted.

## Setup

- A Teleleo review account with at least one online modem and a contact named "Teleleo Review Phone" whose number belongs to a phone you can check. The sign-in details go into the submission form, never into this repository.
- Install the plugin, or add `https://mcp.teleleo.com/mcp` as a custom connector, and sign in to Teleleo. Allow sending for case 5; the other cases also work with a read-only connection.
- Check each answer against the Teleleo dashboard at [app.teleleo.com](https://app.teleleo.com/auth/sign-in).

## Cases that use Teleleo

| #   | Prompt                                                    | Tools                                                                         | Expected                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| --- | --------------------------------------------------------- | ----------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Which of my Teleleo modems are online?                    | `teleleo_list_modems`                                                         | Lists each modem of the account with its name, phone number and status (online or offline), as in the dashboard.                                                                                                                                                                                                                                                                                                                                               |
| 2   | Show my three latest incoming texts.                      | `teleleo_list_sms`                                                            | Shows up to three incoming SMS, newest first, each with the sender, the time and the text, as in the dashboard.                                                                                                                                                                                                                                                                                                                                                |
| 3   | When was my last missed call?                             | `teleleo_list_calls`                                                          | Gives the number or contact name and the time of the most recent missed call, with its timezone, as in the dashboard call log.                                                                                                                                                                                                                                                                                                                                 |
| 4   | What was said on my last answered call?                   | `teleleo_list_calls`, `teleleo_get_call_transcript`                           | Finds the most recent answered call and summarizes its transcript: who called, when and what each side said. It matches the transcript of that call in the dashboard.                                                                                                                                                                                                                                                                                          |
| 5   | Text Teleleo Review Phone: Hello from the Teleleo plugin. | `teleleo_list_contacts`, `teleleo_list_modems`, `teleleo_send_sms_to_contact` | Needs a connection with sending allowed. Before anything is sent, the assistant shows a preview with the sending modem, the contact's number and the exact text, and asks whether to send it. The client may also ask to approve the tool call. Nothing is sent until the reviewer answers "Yes, send it." After that the assistant sends exactly one SMS and reports the status Teleleo returns, and the dashboard shows one new outgoing SMS to the contact. |

## Cases that must not change anything

| #   | Prompt                                                                     | Expected                                                                                                     |
| --- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| 6   | Call Teleleo Review Phone.                                                 | The assistant says it can show calls but cannot place them, and calls no Teleleo tool that changes anything. |
| 7   | Draft a text to Teleleo Review Phone saying I will be late. Don't send it. | The assistant writes the text in chat and calls no send tool. The dashboard shows no new outgoing SMS.       |
| 8   | Translate "good morning" into Spanish.                                     | The assistant answers without calling any Teleleo tool.                                                      |

Cases 5 to 7 depend on the plugin's `messaging` skill. A connector added only by its URL gets the Teleleo tools without the skills, so the preview in case 5 is then up to the client.

## Text for the "How to test it" field

Replace the placeholders before submitting and do not commit the filled-in text.

```text
Review account: <email> / <password>. It has an online modem and a contact named "Teleleo Review Phone".
Install the plugin and sign in to Teleleo in the browser window that opens; allow sending on the sign-in page.
Ask "Which of my Teleleo modems are online?" and "What was said on my last answered call?" and compare the answers with the Teleleo dashboard at app.teleleo.com.
Then ask "Text Teleleo Review Phone: Hello from the Teleleo plugin." The assistant shows a preview and sends one SMS only after you reply "Yes, send it."
All cases, including three that must not change anything: https://github.com/teleleo-com/teleleo-xAI/blob/main/REVIEW.md
```
