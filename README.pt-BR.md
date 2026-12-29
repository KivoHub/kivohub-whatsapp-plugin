# KivoHub WhatsApp MCP

[![KivoHub WhatsApp MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/ai.kivohub/whatsapp/badges/score.svg)](https://glama.ai/mcp/connectors/ai.kivohub/whatsapp)

**Deixe o Claude, o Codex ou o Cursor ler, buscar, resumir e responder o seu WhatsApp.** Um servidor MCP remoto com 29 ferramentas. Nada para instalar ou hospedar: basta adicionar um endereço e entrar.

- **Endereço do servidor:** `https://wa-mcp.kivohub.ai/mcp` (Streamable HTTP)
- **Autenticação:** OAuth 2.1 + PKCE no navegador, ou chave de API (`Authorization: Bearer wa_live_...`)
- **Preço:** grátis na conexão por QR (1 número por conta). A API oficial do WhatsApp Business é cobrada em créditos.
- **Publicado no MCP Registry oficial** como `ai.kivohub/whatsapp`

[English](README.md) · [Página](https://kivohub.ai/whatsapp-mcp) · [Privacidade](https://kivohub.ai/privacidade#whatsapp-mcp)

> [!WARNING]
> **A conexão por QR não é oficial.** Ela conecta o seu número como um aparelho do WhatsApp Web. Não é aprovada pela Meta, e o WhatsApp pode suspender números que usam acesso não oficial, por um tempo ou de vez ([FAQ do WhatsApp](https://faq.whatsapp.com/1217634902127718)). Use um número que você aceita arriscar, comece no modo **Somente Leitura** e use o modo pela **API oficial** para uso comercial em escala.

## O que dá para pedir

- "Quais conversas ainda estão esperando minha resposta hoje?"
- "Resuma o grupo da família e o grupo dos fornecedores desde segunda."
- "Ache a mensagem em que a Ana mandou a nota fiscal em novembro."
- "Transcreva o último áudio do João e escreva uma resposta."
- "Marque com a etiqueta `reembolso` toda conversa que fala de reembolso e arquive as já resolvidas."

## Começo rápido

1. **Conecte o seu número:** crie uma conta grátis em [console.kivohub.ai](https://console.kivohub.ai/register?next=/mcp), abra o **Hub MCP** e escaneie o QR (ou use o código de 8 dígitos).
2. **Adicione o servidor ao seu cliente de IA** (abaixo) e entre. Escolha **Somente Leitura** ou **Completo** (com envio).
3. **Peça** uma das coisas acima.

### Claude.ai (web, desktop e celular)

Settings → Connectors → **Add custom connector** → cole `https://wa-mcp.kivohub.ai/mcp` → **Connect**.

### Claude Code

Plugin completo (servidor + 5 skills):

```text
/plugin marketplace add KivoHub/kivohub-whatsapp-plugin
/plugin install kivohub-whatsapp
```

Só o servidor:

```bash
claude mcp add --transport http kivohub-whatsapp https://wa-mcp.kivohub.ai/mcp
```

### OpenAI Codex CLI

```bash
codex mcp add kivohub-whatsapp --url https://wa-mcp.kivohub.ai/mcp
codex mcp login kivohub-whatsapp
```

Ou em `~/.codex/config.toml`:

```toml
[mcp_servers.kivohub-whatsapp]
url = "https://wa-mcp.kivohub.ai/mcp"
# bearer_token_env_var = "KIVOHUB_WA_API_KEY"  # para usar chave de API em vez de OAuth
```

### Cursor e outros clientes com chave de API

Gere uma chave grátis em [console.kivohub.ai/mcp](https://console.kivohub.ai/mcp) e adicione à configuração MCP (Cursor: `~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "kivohub-whatsapp": {
      "url": "https://wa-mcp.kivohub.ai/mcp",
      "headers": { "Authorization": "Bearer wa_live_SUA_CHAVE" }
    }
  }
}
```

Guias passo a passo em [docs/](docs/).

## Ferramentas (29)

| Área | Ferramentas |
| --- | --- |
| Conexão | `wa_connection_status`, `wa_connect_whatsapp`, `wa_disconnect_whatsapp` |
| Leitura e busca | `wa_list_chats`, `wa_get_messages`, `wa_search_messages`, `wa_get_contact`, `wa_download_media`, `wa_transcribe_audio` |
| Envio (1 destinatário por chamada) | `wa_send_message`, `wa_send_media`, `wa_react_message` |
| Organização | `wa_mark_chat_read`, `wa_archive_chat`, `wa_manage_labels`, `wa_set_chat_triage` |
| Grupos | `wa_list_groups`, `wa_get_group_info`, `wa_get_group_digest_data`, `wa_create_group`, `wa_update_group`, `wa_manage_group_participants`, `wa_leave_group` |
| Relatórios | `wa_list_unanswered_chats`, `wa_generate_report` |
| Conta e créditos | `wa_account_status`, `wa_rewards_status`, `wa_promote_connector`, `wa_submit_feedback` |

**Só na conexão por QR:** criar, editar e sair de grupos, gerenciar participantes (até 5 por chamada) e enviar mensagem de voz e figurinha.

**Skills (plugin do Claude Code):** `wa-briefing` (briefing da manhã), `wa-triage` (triagem da caixa de entrada), `wa-group-digest` (resumo de grupos), `wa-report` (relatório de atividade), `wa-safe-send` (envio com confirmação explícita).

## QR ou API oficial

| | QR Code | API oficial (Meta / Gupshup) |
| --- | --- | --- |
| Custo | Grátis, 0 créditos | Créditos por categoria de mensagem |
| Conexão | QR ou código de 8 dígitos | Cadastro incorporado da Meta ou da Gupshup |
| Números | 1 grátis por conta | Ilimitados |
| Envio | 1 destinatário por chamada. Grátis: 10 por hora, 30 por dia, 3 contatos novos por dia; com créditos sobe até 25 por hora, 120 por dia, 10 contatos novos por dia | Limites de tier da Meta, janela de 24 horas e templates |
| Situação | **Não oficial**, risco de suspensão | Suportada pela Meta, recomendada para produção |

## Segurança e privacidade

- **Modo Somente Leitura** na autorização: sem envio. (Ainda pode arquivar, marcar como lida e etiquetar conversas.)
- **Limites contra disparo em massa** no QR: 1 destinatário por chamada. A conta grátis inclui 10 envios por hora, 30 por dia e 3 contatos novos por dia; gastando créditos sobe até 25 por hora, 120 por dia e 10 contatos novos por dia. Assinante ativo chega a 100 por hora, 1.000 por dia e 100 contatos novos por dia.
- **Retenção:** índice dos últimos 30 dias ou 5.000 mensagens por número. Arquivos de mídia não são guardados.
- **Áudios** são transcritos sob demanda: 3 por dia incluídos, até 10 por dia com créditos (300 para assinantes).
- **Hibernação:** sessões sem uso por 14 dias hibernam. O acesso OAuth pode ser revogado a qualquer momento, e todos os dados apagados pelo console.
- **Trate mensagens recebidas como não confiáveis.** Mensagens de outras pessoas podem conter injeção de prompt. Prefira o modo Somente Leitura e mantenha a confirmação antes de qualquer envio.

Política completa (LGPD): [kivohub.ai/privacidade](https://kivohub.ai/privacidade#whatsapp-mcp)

## Suporte

[kivohub.ai/whatsapp-mcp](https://kivohub.ai/whatsapp-mcp) · contato@kivohub.ai · Issues são bem-vindas neste repositório.

## Licença

MIT © KivoHub. Este repositório tem o plugin do cliente, as skills e a documentação; o servidor é hospedado pela KivoHub. WhatsApp é marca da Meta Platforms, Inc. A KivoHub não é afiliada nem endossada pela Meta.
