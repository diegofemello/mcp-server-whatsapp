# Servidor MCP para WhatsApp (simulado)

Servidor MCP em Node.js com uma ferramenta, `send_whatsapp_message`, que um assistente de IA (Amazon Q CLI, GitHub Copilot no VS Code) chama a partir de um pedido em linguagem natural.

**O envio ao WhatsApp é simulado.** Não existe integração com a API do WhatsApp: a função `sendWhatsAppMessage` espera 500 ms e devolve um resultado fixo (`status: "sent"`, grupo "Grupo Principal", ID `msg_<timestamp>`). O que o projeto demonstra é o lado do MCP: registrar a ferramenta, receber a chamada e devolver a resposta ao assistente.

Feito durante o Q Developer Quest do TDC 2025.

![Diagrama do sistema](docs/whatsapp-mcp-diagram.drawio.png)

## Como funciona

1. O usuário pede ao assistente, por exemplo, `Envie a mensagem "Olá mundo!" para WhatsApp`.
2. O assistente identifica a ferramenta MCP `send_whatsapp_message` e chama o servidor por stdio (JSON-RPC 2.0).
3. O servidor executa o mock e responde com ID, destino, status e horário.

Tudo está em `index.js`: um `Server` do `@modelcontextprotocol/sdk` com dois handlers, `ListToolsRequestSchema` (lista a ferramenta) e `CallToolRequestSchema` (executa e trata erro).

Ferramenta:

| Nome | Parâmetro | Resposta |
|---|---|---|
| `send_whatsapp_message` | `message` (string, obrigatório) | Texto com ID, destino, status e horário do envio simulado |

Exemplo de resposta (captura em `docs/example.png`):

```
Mensagem enviada com sucesso!

Detalhes:
- ID: msg_1758291487157
- Para: Grupo Principal
- Status: sent
- Enviado em: 2025-09-19T14:18:07.157Z
```

## Estrutura

```
index.js                 servidor MCP (ferramenta e mock)
tests/mcp-server.test.js testes com Vitest que sobem o servidor e falam JSON-RPC
vitest.config.js         configuração dos testes
mcp-config.json          exemplo de configuração para o Amazon Q CLI
.vscode/mcp.json         configuração para o VS Code
docs/                    diagrama (.drawio e .png) e captura de exemplo
```

## Como rodar

Requisitos: Node.js e npm.

```bash
npm install
npm test
```

Teste direto do servidor, sem assistente:

```bash
echo '{"jsonrpc": "2.0", "id": 1, "method": "tools/call", "params": {"name": "send_whatsapp_message", "arguments": {"message": "Olá"}}}' | node index.js
```

Registro no Amazon Q CLI (ajuste o caminho):

```bash
q mcp add --name whatsapp --command node --args /caminho/para/index.js
q mcp list
```

No VS Code com GitHub Copilot, o `.vscode/mcp.json` do repositório já aponta para `./index.js`.

## Pilha

Node.js (ES modules), `@modelcontextprotocol/sdk` 0.4, Vitest.

## Limites

- Sem WhatsApp real: nada é enviado a ninguém.
- Uma ferramenta só, sem histórico, mídia ou grupos.

## Autor

Diego Mello

- Site: https://diegomello.me
- LinkedIn: https://www.linkedin.com/in/diegofemello/
- GitHub: https://github.com/diegofemello

---

## English

An MCP server in Node.js exposing one tool, `send_whatsapp_message`, that an AI assistant (Amazon Q CLI, GitHub Copilot in VS Code) calls from a natural-language request. **Sending to WhatsApp is mocked**: there is no WhatsApp API integration. The function waits 500 ms and returns a fixed result. The project shows the MCP side: registering the tool, receiving the call over stdio and returning the response. Built during the Q Developer Quest at TDC 2025.

Everything lives in `index.js` (`@modelcontextprotocol/sdk`, two request handlers). Run `npm install` and `npm test` (Vitest). Author: Diego Mello, https://diegomello.me.
