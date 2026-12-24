# MCP de WhatsApp: remoto (KivoHub) ou local (projetos do GitHub)?

Os dois caminhos usam a mesma ideia: conectar o número como aparelho do WhatsApp Web. A diferença é onde isso roda e quem cuida.

| | KivoHub (remoto) | Projeto local (ex.: lharries/whatsapp-mcp) |
| --- | --- | --- |
| Instalação | Nenhuma: um endereço e login | Go, Python, uv e uma ponte rodando na sua máquina |
| Funciona no claude.ai e no celular | Sim | Não, só em clientes locais |
| Onde ficam as mensagens | Servidor da KivoHub, 30 dias ou 5.000 mensagens | Na sua máquina |
| Manutenção | Feita pela KivoHub | Sua; o lharries/whatsapp-mcp não recebe código desde 13/07/2025 |
| API oficial da Meta | Disponível como segundo modo | Não |
| Risco de suspensão do número | Existe no modo QR | Existe também |

**Escolha o local** se você não quer que nenhuma mensagem saia da sua máquina e topa manter a instalação.

**Escolha o remoto** se quer usar no claude.ai, no celular ou sem instalar nada, ou se precisa da API oficial depois.

Nos dois casos, o WhatsApp pode suspender números que usam acesso não oficial. Para uso comercial, prefira a API oficial.
