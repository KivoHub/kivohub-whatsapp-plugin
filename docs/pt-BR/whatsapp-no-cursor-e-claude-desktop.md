# WhatsApp no Cursor e em clientes com chave de API

Clientes que não fazem login OAuth usam uma chave de API grátis.

> A conexão por QR não é oficial e o WhatsApp pode suspender o número.

1. Conecte o número por QR em [console.kivohub.ai](https://console.kivohub.ai/register?next=/mcp).
2. Em [console.kivohub.ai/mcp](https://console.kivohub.ai/mcp), clique em **Gerar chave MCP** e copie a chave `wa_live_...`.
3. No Cursor, abra `~/.cursor/mcp.json` (ou **Settings → MCP**) e adicione:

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

4. Reinicie o Cursor e peça: "Liste minhas conversas do WhatsApp sem resposta."

Guarde a chave como uma senha. Se ela vazar, apague e gere outra no console.

No Claude Desktop, o caminho mais simples é o conector pelo claude.ai (veja [whatsapp-no-claude.md](whatsapp-no-claude.md)) ou o pacote `kivohub-whatsapp.mcpb` do console.
