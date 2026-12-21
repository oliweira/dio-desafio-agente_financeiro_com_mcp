# Assistente Financeiro com MCP (Pluggy + Plaid)

> **Aviso importante:** Este projeto utiliza **dados fictícios / de laboratório** (Plaid Sandbox e documentação da Pluggy). Não representa integração em produção com o Open Finance brasileiro nem aconselhamento financeiro.

## Visão geral

Web app em formato de chat que responde em português sobre contas, saldos e transações a partir de fontes consultadas via **MCP (Model Context Protocol)**.

- **Onde o cliente está:** `[descreva o cenário escolhido, ex.: app bancário / fluxo de decisão em agência de viagens / checkout de loja]`
- **O que o assistente responde:** saldos, contas, movimentações, leitura de cartão (saldo devedor vs. disponibilidade) e padrões de gasto.
- **Origem dos dados:**
  - **Pluggy (referência/documentação BR):** servidor MCP Streamable HTTP (`https://mcp.pluggy.ai/mcp`).
  - **Plaid (dados fictícios de Sandbox):** servidor MCP STDIO (`mcp-server-plaid`) via `uvx`.
- **App publicado:** `[URL do app publicado no Lovable]`

## Evidências de execução

- **Tabelas e padrões de gasto (IA / MCP):** `[adicione aqui o print ou referência em assets/]`
- **Conversa no app publicado (com aviso de dados fictícios):** `[adicione aqui o print ou referência em assets/]`

## Configuração dos servidores MCP

### 1. Pluggy (Streamable HTTP)
- Tipo: `Streamable HTTP`
- URL: `https://mcp.pluggy.ai/mcp` (sem chave)
- Validação: conferir via `/mcp` e solicitar explicação sobre o conceito de **Item** com fontes.

### 2. Plaid (STDIO via `uvx`)
- Tipo: `STDIO`
- Comando: caminho do `uvx` no sistema operacional (ex.: no Windows, `where.exe uvx`).
- Servidor: `mcp-server-plaid`
- Variáveis de ambiente (nunca versionar): `PLAID_CLIENT_ID` e `PLAID_SECRET` (Sandbox).

## Especificação / prompt enviado ao Lovable

- Base: especificação do guia prático (Etapa 1) adaptada ao cenário escolhido, enviada primeiro em modo de conversa/planejamento antes da geração e publicação.
- Principais ajustes feitos após o primeiro retorno: `[liste aqui o que você mudou, ex.: clareza no sinal de saída da Plaid, conversão declarada, textos em PT-BR]`.

## Melhoria escolhida

- `[Ex.: conversão declarada para BRL / filtro por categoria ou período / rascunho de skill MCP / webhook]`

## Estrutura do repositório

- `README.md` — documentação do projeto e rastreabilidade do fluxo.
- `assets/` — `[prints das tabelas e do chat sem exposição de segredos]`.
- `[demais pastas exportadas pelo Lovable]` — confirme que todos os caminhos citados aqui existem e têm conteúdo.
