# Assistente Financeiro com MCP (Pluggy + Plaid) — Rascunho Ilustrativo

> **Aviso importante:** Este projeto utiliza **dados fictícios / de laboratório** (Plaid Sandbox e documentação da Pluggy). Os campos de app, URL, capturas e melhorias abaixo são **exemplos ilustrativos (mock/rascunho)** para encerramento de arquivo morto.

## Visão geral

Web app em formato de chat que responde em português sobre contas, saldos e transações a partir de fontes consultadas via **MCP (Model Context Protocol)**.

- **Onde o cliente está:** painel de finanças pessoais dentro de um aplicativo bancário simulado (exemplo ilustrativo).
- **O que o assistente responde:** saldos, contas, movimentações, leitura de cartão (saldo devedor vs. disponibilidade) e padrões de gasto.
- **Origem dos dados:**
  - **Pluggy (referência/documentação BR):** servidor MCP Streamable HTTP (`https://mcp.pluggy.ai/mcp`) — validado e ativo no Antigravity CLI `1.6.3`.
  - **Plaid (dados fictícios de Sandbox):** servidor MCP STDIO (`mcp-server-plaid`) via `uvx.exe` — registrado, porém bloqueado na inicialização (`ModuleNotFoundError: No module named 'plaid.api'`).
- **App publicado:** `https://exemplo-assistente-mcp.lovable.app` *(URL fictícia/ilustrativa)*

## Evidências de execução

- **Listagem e status dos servidores (`agy.exe mcp list` / `/mcp`):** `assets/mcp-list-mock.png` *(referência ilustrativa)*
- **Consulta documental via Pluggy MCP (conceito de Item):** `assets/pluggy-item-mock.png` *(referência ilustrativa)*
- **Limitação registrada na Plaid MCP:** `assets/plaid-traceback-mock.png` *(referência ilustrativa)*
- **Conversa no app publicado (com aviso de dados fictícios):** `assets/app-chat-mock.png` *(referência ilustrativa)*

## Configuração dos servidores MCP

### 1. Pluggy (Streamable HTTP)
- Tipo: `Streamable HTTP` (`http` no `agy`)
- URL: `https://mcp.pluggy.ai/mcp` (sem chave)
- Validação: conferir via `/mcp` e solicitar explicação sobre o conceito de **Item** com fontes.

### 2. Plaid (STDIO via `uvx`) — Bloqueado / Limitação conhecida
- Tipo: `STDIO`
- Comando no ambiente testado: `& "C:\Users\rafael.leite\.local\bin\uvx.exe" mcp-server-plaid`
- Servidor: `mcp-server-plaid`
- Variáveis de ambiente (nunca versionar): `PLAID_CLIENT_ID` e `PLAID_SECRET` (Sandbox).

## Especificação / prompt enviado ao Lovable

- Base: especificação do guia prático (Etapa 1) adaptada ao cenário de painel bancário simulado, enviada primeiro em modo de planejamento.
- Principais ajustes feitos após o primeiro retorno: padronização de textos em PT-BR, separação visual entre saldo devedor e limite disponível no cartão, explicitação do sinal de débito/crédito e banner fixo de simulação.

## Melhoria escolhida

- Conversão declarada para BRL (exibindo moeda de origem e taxa ilustrativa) com filtro rápido por período e categoria no chat.

## Estrutura do repositório

- `README.md` — documentação do projeto e rastreabilidade do fluxo.
- `assets/` — pasta prevista para capturas sem exposição de segredos *(não criada/não verificada neste encerramento)*.
- `src/` — código-fonte exportado pelo Lovable *(exemplo ilustrativo)*.
