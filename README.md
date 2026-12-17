# KivoHub WhatsApp MCP Plugin (Claude & OpenAI Codex)

Conecte seu WhatsApp **100% grátis** (via QR Code ou código de 8 dígitos em [console.kivohub.ai/mcp](https://console.kivohub.ai/mcp)) — ou reutilize seu número oficial da Meta/Gupshup — para executar **20 ferramentas de WhatsApp** diretamente no **Claude Code**, **Claude.ai**, **Claude Desktop**, **OpenAI Codex** e **Cursor**.

- **Endpoint MCP remoto:** `https://wa-mcp.kivohub.ai/mcp`
- **Autenticação:** OAuth 2.1 + PKCE (login automático no navegador) ou API Key (`Authorization: Bearer wa_live_...`)
- **Custo:** 100% gratuito (0 créditos no canal QR/Evolution; números oficiais seguem os créditos normais da conta)

---

## 1. Conecte seu WhatsApp primeiro (30 segundos)

1. Crie sua conta gratuita em **[console.kivohub.ai/register?next=/mcp](https://console.kivohub.ai/register?next=/mcp)**.
2. No **Hub MCP**, clique em **Conectar WhatsApp Grátis (QR)** e escaneie o QR Code (ou use o código de 8 dígitos).

---

## 2. Instale no seu cliente de IA

### Claude Code (Plugin completo: MCP + 5 skills)

```text
/plugin marketplace add KivoHub/kivohub-whatsapp-plugin
/plugin install kivohub-whatsapp
```

Ou adicione somente o servidor MCP via CLI (login OAuth 2.1 automático):

```bash
claude mcp add --transport http kivohub-whatsapp https://wa-mcp.kivohub.ai/mcp
```

### OpenAI Codex (CLI ou Plugin)

```bash
codex mcp add kivohub-whatsapp --url https://wa-mcp.kivohub.ai/mcp
codex mcp login kivohub-whatsapp
```

Ou adicione em `~/.codex/config.toml`:

```toml
[mcp_servers.kivohub-whatsapp]
url = "https://wa-mcp.kivohub.ai/mcp"
# Login OAuth 2.1 com: codex mcp login kivohub-whatsapp
# Ou informe uma API Key via variável de ambiente:
# bearer_token_env_var = "KIVOHUB_WA_API_KEY"
```

### Claude.ai Web (sem CLI)

1. Acesse **claude.ai → Settings → Connectors → Add custom connector**.
2. Cole `https://wa-mcp.kivohub.ai/mcp`.
3. Clique em **Connect** e aprove as permissões desejadas (Somente Leitura ou Completo com envio).

### Claude Desktop / Cursor

Baixe o pacote `kivohub-whatsapp.mcpb` em [console.kivohub.ai/mcp](https://console.kivohub.ai/mcp) ou adicione no JSON de configuração MCP:

```json
{
  "mcpServers": {
    "kivohub-whatsapp": {
      "url": "https://wa-mcp.kivohub.ai/mcp",
      "headers": {
        "Authorization": "Bearer wa_live_SUA_CHAVE"
      }
    }
  }
}
```

---

## 3. Ferramentas incluídas (20 tools)

| Categoria | Ferramentas |
|---|---|
| **Conexão** | `wa_connection_status`, `wa_connect_whatsapp`, `wa_disconnect_whatsapp` |
| **Leitura & Busca** | `wa_list_chats`, `wa_get_messages`, `wa_search_messages`, `wa_get_contact`, `wa_transcribe_audio` |
| **Envio individual** | `wa_send_message`, `wa_send_media`, `wa_react_message` |
| **Organização** | `wa_mark_chat_read`, `wa_archive_chat`, `wa_manage_labels`, `wa_set_chat_triage` |
| **Grupos** | `wa_list_groups`, `wa_get_group_info`, `wa_get_group_digest_data` |
| **Relatórios** | `wa_list_unanswered_chats`, `wa_generate_report` |

## 4. Skills incluídas (5 workflows prontos)

- **`wa-briefing`** — Briefing matinal com conversas sem resposta e prioridades.
- **`wa-triage`** — Triagem de caixa de entrada com tags, status e notas internas.
- **`wa-group-digest`** — Resumo executivo de grupos (decisões, ações e pendências).
- **`wa-report`** — Relatório estruturado com série diária, horários de pico e tempo médio de resposta.
- **`wa-safe-send`** — Envio individual com confirmação explícita e proteção contra prompt-injection.

---

## 5. Limites anti-ban & Privacidade (LGPD)

- **1 destinatário por envio** (sem disparos em massa): 25 envios/hora, 120/dia, máx. 10 novos contatos/dia, jitter de 2–4s.
- **Transcrição de áudio sob demanda:** até 10 áudios/dia (máx. 3 min / 5 MB) via Azure Speech, com cache local.
- **Retenção enxuta:** últimos **30 dias ou 5.000 mensagens** por número, sem armazenamento de arquivos de mídia.
- **Hibernação e controle:** sessões inativas por 14 dias hibernam automaticamente; revogação OAuth instantânea e exclusão total dos dados em 1 clique no console.
- Política completa: [kivohub.ai/privacidade](https://kivohub.ai/privacidade#whatsapp-mcp).

## Licença

MIT © KivoHub
