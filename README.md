# meu-agente-marketplace

Marketplace pessoal de plugins para o Claude Code.

## Conteudo

- `plugins/meu-agente` — um plugin de exemplo com:
  - um subagent (`resumidor`)
  - uma skill (`resumir`)

## Como instalar (dentro do Claude Code)

```
/plugin marketplace add SEU_USUARIO/SEU_REPO
/plugin install meu-agente@meu-marketplace
/reload-plugins
```

Depois use `/agents` para ver e chamar o agente `resumidor`.
