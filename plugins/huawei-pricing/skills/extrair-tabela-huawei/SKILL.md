---
name: extrair-tabela-huawei
description: Navega no calculador de precos da Huawei Cloud usando Playwright, aplica os filtros de regiao LA-Sao Paulo1, Billing Mode RI, RI Type General Computing e modelo X1, e retorna a tabela de instancias em Markdown. Use quando o usuario pedir precos ou especificacoes das maquinas X1 da Huawei Cloud.
---

# Extrair Tabela Huawei X1

Quando esta skill for invocada:

1. Use o MCP do Playwright para navegar em: https://www.huaweicloud.com/intl/en-us/pricing/calculator.html#/ecs
2. Realize o fluxo de login com Huawei ID (solicite usuario, senha e codigo MFA ao usuario).
3. Feche popups apos o login.
4. Clique em "Product Pricing details" na pagina ECS.
5. Aplique os filtros na seguinte ordem:
   - Region: LA-Sao Paulo1
   - Billing Mode: RI
   - RI Type: General Computing
   - Modelo: X1
6. Aguarde a tabela carregar e extraia todos os dados visiveis.
7. Retorne a tabela formatada em Markdown com todas as colunas presentes (modelo, vCPU, memoria, preco, etc).

Nao invente dados. Se a tabela nao carregar, informe o usuario e descreva o estado atual da pagina.
