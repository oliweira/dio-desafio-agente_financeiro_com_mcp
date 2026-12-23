# Assistente Financeiro com MCP (Pluggy + Plaid)

> **Aviso importante:** Este projeto utiliza **dados fictícios / de laboratório** (Plaid Sandbox e documentação da Pluggy). Não representa integração em produção com o Open Finance brasileiro nem aconselhamento financeiro.

## Visão geral

Web app em formato de chat que responde em português sobre contas, saldos e transações a partir de fontes consultadas via **MCP (Model Context Protocol)**.

- **Onde o cliente está:** `[descreva o cenário escolhido, ex.: app bancário / fluxo de decisão em agência de viagens / checkout de loja]`
- **O que o assistente responde:** saldos, contas, movimentações, leitura de cartão (saldo devedor vs. disponibilidade) e padrões de gasto.
- **Origem dos dados:**
  - **Pluggy (referência/documentação BR):** servidor MCP Streamable HTTP (`https://mcp.pluggy.ai/mcp`) — **validado e ativo** no Antigravity CLI `1.6.3`.
  - **Plaid (dados fictícios de Sandbox):** servidor MCP STDIO (`mcp-server-plaid`) via `uvx.exe` — **registrado, porém bloqueado na inicialização** por incompatibilidade/erro de dependência na origem (`ModuleNotFoundError: No module named 'plaid.api'`).
- **App publicado:** `[URL do app publicado no Lovable]`

## Evidências de execução

- **Listagem e status dos servidores (`agy.exe mcp list` / `/mcp`):** `pluggy` em `http` (`enabled`, 36 ferramentas carregadas) e `plaid` em `stdio` (`enabled`, mas falhando no `initialize` com `EOF`). `[adicione aqui o print ou referência em assets/]`
- **Consulta documental via Pluggy MCP (conceito de Item):** validada com tabela de `status` (`UPDATING`, `WAITING_USER_INPUT`, `WAITING_USER_ACTION`, `UPDATED`, `LOGIN_ERROR`, `OUTDATED`), `executionStatus` e slugs oficiais (`/pt/docs/connections/item`, `/pt/docs/connections/item-lifecycle`, `/pt/docs/connections/errors-validations`, `/pt/docs/connections/consents`, `/pt/docs/open-finance/overview`, `/pt/docs/open-finance/creating-item`). `[adicione aqui o print ou referência em assets/]`
- **Limitação registrada na Plaid MCP:** execução direta com `& "C:\Users\rafael.leite\.local\bin\uvx.exe" mcp-server-plaid` encerra com `ModuleNotFoundError: No module named 'plaid.api'` em `mcp_server_plaid\server.py`. `[adicione aqui o print ou referência em assets/]`
- **Conversa no app publicado (com aviso de dados fictícios):** `[adicione aqui o print ou referência em assets/]`

## Configuração dos servidores MCP

### 1. Pluggy (Streamable HTTP)
- Tipo: `Streamable HTTP` (`http` no `agy`)
- URL: `https://mcp.pluggy.ai/mcp` (sem chave)
- Registro: `agy.exe mcp add -t http pluggy https://mcp.pluggy.ai/mcp`
- Validação: conferir via `/mcp` e solicitar explicação sobre o conceito de **Item** com fontes.

### 2. Plaid (STDIO via `uvx`) — Bloqueado / Limitação conhecida
- Tipo: `STDIO`
- Comando no ambiente testado: `& "C:\Users\rafael.leite\.local\bin\uvx.exe" mcp-server-plaid` (`where.exe uvx` apontou também para `C:\Users\rafael.leite\AppData\Local\Programs\Python\Python312\Scripts\uvx.exe`)
- Servidor: `mcp-server-plaid`
- Variáveis de ambiente (nunca versionar): `PLAID_CLIENT_ID` e `PLAID_SECRET` (Sandbox).
- Observação de segurança e limpeza: como as credenciais de Sandbox apareceram em comandos de terminal durante os testes, recomenda-se rotacionar/regenerar o `secret` no Plaid Dashboard e remover o servidor quebrado (`agy.exe mcp remove plaid`) caso não vá usar alternativa/SDK.

## Especificação / prompt enviado ao Lovable

- Base: especificação do guia prático (Etapa 1) adaptada ao cenário escolhido, enviada primeiro em modo de conversa/planejamento antes da geração e publicação.
- Principais ajustes feitos após o primeiro retorno: `[liste aqui o que você mudou, ex.: clareza no sinal de saída da Plaid, conversão declarada, textos em PT-BR]`.

## Melhoria escolhida

- `[Ex.: conversão declarada para BRL / filtro por categoria ou período / rascunho de skill MCP / webhook]`

## Estrutura do repositório

- `README.md` — documentação do projeto e rastreabilidade do fluxo.
- `assets/` — `[prints das tabelas, /mcp, traceback da Plaid e do chat sem exposição de segredos]`.
- `[demais pastas exportadas pelo Lovable]` — confirme que todos os caminhos citados aqui existem e têm conteúdo.
