# KivoHub WhatsApp MCP

[![KivoHub WhatsApp MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/ai.kivohub/whatsapp/badges/score.svg)](https://glama.ai/mcp/connectors/ai.kivohub/whatsapp)

**Let Claude, Codex or Cursor read, search, summarize and reply to your WhatsApp.** A remote MCP server with 29 tools. Nothing to install or host: add one URL and sign in.

- **Server URL:** `https://wa-mcp.kivohub.ai/mcp` (Streamable HTTP)
- **Auth:** OAuth 2.1 + PKCE in the browser, or an API key (`Authorization: Bearer wa_live_...`)
- **Price:** free on the QR connection (1 number per account). The official WhatsApp Business API is billed in credits.
- **Listed in the official MCP Registry** as `ai.kivohub/whatsapp`

[Português](README.pt-BR.md) · [Docs](https://kivohub.ai/whatsapp-mcp) · [Privacy](https://kivohub.ai/privacidade#whatsapp-mcp)

> [!WARNING]
> **The QR connection is unofficial.** It links your number as a WhatsApp Web device. It is not approved by Meta, and WhatsApp may suspend numbers that use unofficial access, temporarily or for good ([WhatsApp FAQ](https://faq.whatsapp.com/1217634902127718)). Use a number you can afford to lose, start in **Read-only** mode, and use the **official API** mode for business use at scale.

## What you can ask

- "Which chats are still waiting for my reply today?"
- "Summarize the family group and the supplier group since Monday."
- "Find the message where Ana sent the invoice in November."
- "Transcribe the last voice note from João and draft a reply."
- "Tag every chat that mentions a refund as `refund` and archive the ones already solved."

## Quick start

1. **Connect your number:** create a free account at [console.kivohub.ai](https://console.kivohub.ai/register?next=/mcp), open **Hub MCP** and scan the QR code (or use the 8-digit code).
2. **Add the server to your AI client** (below) and sign in. Pick **Read-only** or **Full** (with sending).
3. **Ask** one of the questions above.

### Claude.ai (web, desktop and mobile)

Settings → Connectors → **Add custom connector** → paste `https://wa-mcp.kivohub.ai/mcp` → **Connect**.

### Claude Code

Full plugin (server + 5 skills):

```text
/plugin marketplace add KivoHub/kivohub-whatsapp-plugin
/plugin install kivohub-whatsapp
```

Server only:

```bash
claude mcp add --transport http kivohub-whatsapp https://wa-mcp.kivohub.ai/mcp
```

### OpenAI Codex CLI

```bash
codex mcp add kivohub-whatsapp --url https://wa-mcp.kivohub.ai/mcp
codex mcp login kivohub-whatsapp
```

Or in `~/.codex/config.toml`:

```toml
[mcp_servers.kivohub-whatsapp]
url = "https://wa-mcp.kivohub.ai/mcp"
# bearer_token_env_var = "KIVOHUB_WA_API_KEY"  # to use an API key instead of OAuth
```

### Cursor and other clients with an API key

Generate a free key in [console.kivohub.ai/mcp](https://console.kivohub.ai/mcp), then add to your MCP config (Cursor: `~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "kivohub-whatsapp": {
      "url": "https://wa-mcp.kivohub.ai/mcp",
      "headers": { "Authorization": "Bearer wa_live_YOUR_KEY" }
    }
  }
}
```

More step-by-step guides in [docs/](docs/).

## Tools (29)

| Area | Tools |
| --- | --- |
| Connection | `wa_connection_status`, `wa_connect_whatsapp`, `wa_disconnect_whatsapp` |
| Read and search | `wa_list_chats`, `wa_get_messages`, `wa_search_messages`, `wa_get_contact`, `wa_download_media`, `wa_transcribe_audio` |
| Send (one recipient per call) | `wa_send_message`, `wa_send_media`, `wa_react_message` |
| Organize | `wa_mark_chat_read`, `wa_archive_chat`, `wa_manage_labels`, `wa_set_chat_triage` |
| Groups | `wa_list_groups`, `wa_get_group_info`, `wa_get_group_digest_data`, `wa_create_group`, `wa_update_group`, `wa_manage_group_participants`, `wa_leave_group` |
| Reports | `wa_list_unanswered_chats`, `wa_generate_report` |
| Account and credits | `wa_account_status`, `wa_rewards_status`, `wa_promote_connector`, `wa_submit_feedback` |

**QR connection only:** creating, editing and leaving groups, managing participants (up to 5 per call), and sending voice notes and stickers.

**Skills (Claude Code plugin):** `wa-briefing` (morning briefing), `wa-triage` (inbox triage), `wa-group-digest` (group summary), `wa-report` (activity report), `wa-safe-send` (send with explicit confirmation).

## QR or official API

| | QR code | Official API (Meta / Gupshup) |
| --- | --- | --- |
| Cost | Free, 0 credits | Credits per message category |
| Setup | QR or 8-digit code | Meta or Gupshup embedded signup |
| Numbers | 1 free per account | Unlimited |
| Sending | 1 recipient per call. Free: 10/hour, 30/day, 3 new contacts/day; credits raise it up to 25/hour, 120/day, 10 new contacts/day | Meta tier limits, 24-hour window and templates |
| Status | **Unofficial**, risk of suspension | Supported by Meta, recommended for production |

## Safety and privacy

- **Read-only mode** at sign-in: no sending. (It can still archive, mark as read and label chats.)
- **Anti-bulk limits** on the QR connection: one recipient per call. Free accounts include 10 sends per hour, 30 per day and 3 new contacts per day; spending credits raises that up to 25 per hour, 120 per day and 10 new contacts per day. Active subscribers get up to 100 per hour, 1,000 per day and 100 new contacts per day.
- **Retention:** an index of the last 30 days or 5,000 messages per number. Media files are not stored.
- **Voice notes** are transcribed on demand: 3 per day included, up to 10 per day with credits (300 for subscribers).
- **Hibernation:** sessions unused for 14 days hibernate. OAuth access can be revoked at any time, and all data deleted from the console.
- **Treat incoming messages as untrusted.** Messages from other people can contain prompt injection. Prefer Read-only mode, and keep the confirmation step before any send.

Full policy (LGPD): [kivohub.ai/privacidade](https://kivohub.ai/privacidade#whatsapp-mcp)

## Support

[kivohub.ai/whatsapp-mcp](https://kivohub.ai/whatsapp-mcp) · contato@kivohub.ai · Issues are welcome in this repository.

## License

MIT © KivoHub. This repository holds the client plugin, skills and docs; the server is hosted by KivoHub. WhatsApp is a trademark of Meta Platforms, Inc. KivoHub is not affiliated with or endorsed by Meta.
