# meu-agente-marketplace

Marketplace pessoal de plugins para o Claude Code.

## Conteudo

- `plugins/meu-agente` — plugin original com:
  - subagent: `resumidor`
  - skill: `resumir`

- `plugins/huawei-pricing` — plugin para extrair precos da Huawei Cloud com:
  - subagent: `huawei-x1-extractor`
  - skill: `extrair-tabela-huawei`
  - MCP: Playwright (navegador headless)

## Pre-requisito para o plugin huawei-pricing

O MCP do Playwright precisa estar disponivel. Ele e iniciado automaticamente via `npx` conforme definido no `plugin.json`. Certifique-se de ter Node.js e npx instalados.

## Como instalar (dentro do Claude Code)

```
/plugin marketplace add SEU_USUARIO/SEU_REPO
/plugin install meu-agente@meu-marketplace
/plugin install huawei-pricing@meu-marketplace
/reload-plugins
```

Depois use `/agents` para ver e chamar os agentes disponiveis:
- `resumidor` — resume textos em 3 a 5 linhas
- `huawei-x1-extractor` — extrai tabela de precos X1 da Huawei Cloud
