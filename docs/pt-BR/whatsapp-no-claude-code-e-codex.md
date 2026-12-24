# WhatsApp no Claude Code e no OpenAI Codex

Para quem trabalha no terminal: o assistente consulta o WhatsApp sem sair do editor, por exemplo para achar o que o cliente pediu antes de mexer no código.

> A conexão por QR não é oficial e o WhatsApp pode suspender o número. Comece no modo Somente Leitura.

Antes: crie a conta e conecte o número por QR em [console.kivohub.ai](https://console.kivohub.ai/register?next=/mcp).

## Claude Code

Plugin completo, com 5 skills (briefing, triagem, resumo de grupos, relatório e envio seguro):

```text
/plugin marketplace add KivoHub/kivohub-whatsapp-plugin
/plugin install kivohub-whatsapp
```

Ou só o servidor:

```bash
claude mcp add --transport http kivohub-whatsapp https://wa-mcp.kivohub.ai/mcp
```

Na primeira chamada, o navegador abre para você entrar e escolher o nível de acesso.

## OpenAI Codex CLI

```bash
codex mcp add kivohub-whatsapp --url https://wa-mcp.kivohub.ai/mcp
codex mcp login kivohub-whatsapp
```

## Pedidos para testar

- "Use o WhatsApp para listar o que o cliente da loja pediu esta semana e transforme em uma lista de tarefas."
- "Resuma o grupo do projeto desde sexta e diga quais decisões foram tomadas."
- "/wa-briefing" (no Claude Code, com o plugin)
