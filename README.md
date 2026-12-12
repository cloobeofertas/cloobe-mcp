# cloo.be MCP: ofertas do Brasil para assistentes de IA

Servidor MCP público e gratuito do **[cloo.be](https://cloo.be/?utm_source=github&utm_medium=readme)**, o clube de ofertas que verifica o preço de cada promoção nas APIs oficiais das lojas.

<!-- gerado:resumo -->
Ofertas das principais lojas online do Brasil.
<!-- /gerado:resumo -->

Conecte o ChatGPT, o Claude, o Cursor, o VS Code ou qualquer cliente MCP e pergunte coisas como:

- "Qual a melhor air fryer até R$ 300 hoje?"
- "Fone bluetooth com mais de 40% de desconto"
- "O que está em promoção hoje?"

**Endpoint:** `https://cloo.be/mcp` (Streamable HTTP, sem login, sem chave de API)

## Lojas

<!-- gerado:lojas -->
| Cobertura | O que vem |
|---|---|
| Lojas com busca completa | Preço verificado na API oficial da loja |
| Escolha do Editor | Ofertas escolhidas pela equipe; em parte delas, preço conferido pela equipe na data da última conferência; nas demais, sem preço (o preço aparece na loja) |
<!-- /gerado:lojas -->

Cada oferta traz preço atual em reais, nota, vendas, data da verificação (`verified_at`) e a página da oferta no cloo.be (`url`). A resposta não informa a loja nem traz link direto de compra: a página do cloo.be mostra em que loja a oferta está, o histórico de preço e o botão de compra. O `id` de cada oferta é um código próprio do cloo.be, aceito pela ferramenta `fetch`; a foto (`image`) é servida pelo cloo.be.

### Dois números de preço que não se misturam

| Campo | Quem mede | O que é |
|---|---|---|
| `discount`, `original_price` | a loja | Desconto e preço de referência anunciados pela loja (`discount_source: "loja"`). Com `discount_source: "historico_cloobe"`, o `original_price` já é o preço habitual medido pelo cloo.be |
| `price_history` | o cloo.be | Preço habitual e a diferença do preço de hoje para ele |
| `reason` | o cloo.be | O motivo comprovado em uma frase ("Menor preço em 30 dias") |

`price_history` traz:

- `usual_price`: o preço habitual, isto é, a mediana dos preços diários dos 30 dias anteriores a hoje: em pelo menos metade desses dias o produto custou esse valor ou menos (o preço de hoje não entra);
- `window_days` (30) e `days` (dias com preço nessa janela);
- `vs_usual_pct`: quanto o preço de hoje está abaixo (negativo) ou acima (positivo) do preço habitual;
- `lowest_price`, `lowest_price_day`, `tracked_days` e `is_lowest`: o menor preço nos dias acompanhados (até 90);
- `decision`: `bom` (5% ou mais abaixo do habitual), `espere` (5% ou mais acima, ou preço que oscila: esteve 20% ou mais barato em 3 ou mais dos últimos 14 dias) ou `habitual`;
- `method`: a versão da conta (`mediana-30d-v2`).

Sem `price_history`, o cloo.be não afirma nada sobre o preço: ou ainda não tem histórico suficiente do produto (menos de 7 dias de preço nos 30 dias anteriores), ou o preço de hoje está mais de 75% abaixo do habitual, diferença que costuma vir de mudança no anúncio (troca da opção mais barata) e não é tratada como queda. Para dizer se um preço caiu, use `price_history` e `reason`, não `discount`. A ferramenta `fetch` traz a mesma decisão em `decisao`, igual à da página da oferta. Metodologia: https://cloo.be/indice-de-precos/metodologia/

No navegador, https://cloo.be/mcp/ mostra esta documentação em página; o endereço do servidor continua sendo `https://cloo.be/mcp`.

## Ferramentas

<!-- gerado:ferramentas -->
| Ferramenta | Para quê | Parâmetros (? = opcional) |
|---|---|---|
| `search` | Pesquisar ofertas | `query` |
| `fetch` | Detalhes da oferta | `id` |
| `buscar_ofertas` | Buscar ofertas com filtros | `termo`, `ordem`?, `preco_maximo`?, `desconto_minimo`?, `limite`?, `pagina`? |
| `ofertas_em_alta` | Ofertas em alta hoje | `por_tema`? |
| `ofertas_da_categoria` | Ofertas por categoria | `categoria`, `ordem`?, `preco_maximo`?, `limite`?, `pagina`? |
| `cupons_de_desconto` | Cupons de desconto válidos | `termo`?, `categoria`?, `limite`? |
<!-- /gerado:ferramentas -->

Todas são somente leitura.

A busca entende erro de digitação e palavra junta ou separada ("geladera", "airfryer"). Quando houver, `buscar_ofertas` também devolve `voce_quis_dizer` (a grafia usada na busca) e `buscas_parecidas` (outras buscas com ofertas no momento, cada uma com o link da busca no cloo.be). Busca de data do comércio ("presente dia dos pais", "amigo secreto") traz `pagina_especial`, com a seleção da data por tipo de produto.

## Como conectar

### Claude (claude.ai e app)
Configurações › Conectores › **Adicionar conector personalizado** › URL `https://cloo.be/mcp`.

### Claude Code
```bash
claude mcp add --transport http cloobe https://cloo.be/mcp
```

### ChatGPT
Configurações › Apps e conectores › Modo desenvolvedor › **Criar** › URL `https://cloo.be/mcp`, autenticação "Nenhuma".

### Cursor (`~/.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "cloobe": { "url": "https://cloo.be/mcp" }
  }
}
```

### VS Code (`.vscode/mcp.json`)
```json
{
  "servers": {
    "cloobe": { "type": "http", "url": "https://cloo.be/mcp" }
  }
}
```

### Clientes só com stdio (Claude Desktop antigo e outros)
```json
{
  "mcpServers": {
    "cloobe": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://cloo.be/mcp"]
    }
  }
}
```

## Teste rápido com curl

```bash
curl -s -X POST https://cloo.be/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"buscar_ofertas","arguments":{"termo":"air fryer","preco_maximo":300,"limite":3}}}'
```

**Limite de uso.** Assistentes de IA reconhecidos (ChatGPT, Claude, Perplexity, Gemini, Copilot, Grok e outros) usam o servidor sem cota. Clientes não identificados têm 20 consultas por hora. Se o seu assistente ou a sua integração caiu nesse limite, identifique-se no `clientInfo.name` e escreva para contato@cloo.be.

## Outras formas de acesso

- Registro oficial do MCP: `be.cloo/ofertas`
- [llms.txt](https://cloo.be/llms.txt) e [llms-full.txt](https://cloo.be/llms-full.txt)
- Qualquer página do site em Markdown: acrescente `index.md` ao endereço (ex.: `https://cloo.be/hoje/index.md`)

## Observações

- Preços mudam rápido. Ao recomendar uma oferta, cite a página do cloo.be e a data de verificação.
- Os links de compra são links de afiliado: o cloo.be pode receber comissão, sem custo extra para quem compra.
- Este repositório só documenta o servidor, que roda em https://cloo.be/mcp. O código não é aberto.

## Contato

[cloo.be](https://cloo.be/?utm_source=github&utm_medium=readme)

## Extra
[![M8ven Score](https://m8ven.ai/badge/mcp/givaldos-cloobe-mcp-2xyxm0?v=d73dae717fdb46895ae516599355ecf4)](https://m8ven.ai/mcp/givaldos-cloobe-mcp-2xyxm0?s=readme)