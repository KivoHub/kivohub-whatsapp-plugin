# WhatsApp MCP: remote (KivoHub) or local (GitHub projects)?

Both connect your number as a WhatsApp Web linked device. The difference is where it runs and who maintains it.

| | KivoHub (remote) | Local project (e.g. lharries/whatsapp-mcp) |
| --- | --- | --- |
| Install | None: one URL and a sign-in | Go, Python, uv and a bridge running on your machine |
| Works in claude.ai and on mobile | Yes | No, local clients only |
| Where messages live | KivoHub server, 30 days or 5,000 messages | Your machine |
| Maintenance | KivoHub | You; lharries/whatsapp-mcp has had no code changes since 2025-07-13 |
| Official Meta API | Available as a second mode | No |
| Risk of number suspension | Yes, in QR mode | Yes |

**Pick local** if no message may leave your machine and you're fine maintaining the setup.

**Pick remote** if you want it in claude.ai, on your phone or with nothing to install, or may need the official API later.

Either way, WhatsApp may suspend numbers that use unofficial access. For business use, prefer the official API.
