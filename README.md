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

### Como interpretar o preço

Consulte `price_status` e `verified_at` antes de citar o valor. Um preço `nao_confirmado` é o último registro. Um ranking `sem_preco` informa a posição quando disponível. A ferramenta `fetch` recusa ofertas encerradas.

| Campo | Como interpretar |
|---|---|
| `price_from`, `price_max` | O preço inicial pode corresponder a opções diferentes. O máximo aparece quando conhecido. |
| `discount`, `original_price`, `savings` | Com `discount_source: "loja"`, a referência é a anunciada pela loja. Com `historico_cloobe`, a referência é o preço habitual medido pelo cloo.be. |
| `advertised_savings`, `historical_savings` | Economia em reais frente à referência da loja e ao preço habitual, respectivamente. |
| `history_status` | Informa o resultado ou por que não há comparação. |
| `reason` | Motivo da seleção, quando disponível. |

Use `price_history` para citar uma queda medida. O método `mediana-30d-v4` considera a mediana dos menores preços diários com registro nos 30 dias anteriores, sem incluir hoje. Com um número par de observações, usa o menor dos dois preços centrais.

- `usual_price` é o preço habitual. `days` conta os dias com registro na janela de `window_days` dias.
- `vs_usual_pct` é negativo abaixo do habitual e positivo acima. A decisão usa centavos antes de arredondar.
- `lowest_price`, `lowest_price_day`, `tracked_days` e `is_lowest` descrevem o mínimo do período acompanhado.
- `decision` vale `bom` entre 5% e 75% abaixo do habitual. Vale `espere` com alta de pelo menos 5% ou, sem queda de 5%, quando o produto custou pelo menos 20% menos em três dos últimos 14 dias. Nos demais casos comparáveis vale `habitual`.

Sem `price_history`, evite afirmar queda. Pode faltar confirmação, acesso ao histórico ou o mínimo de sete dias com preço. Anúncios com várias opções de preço só têm recomendação quando a faixa entre as opções é estreita (até 2%) ou o preço inicial ficou estável (nesse caso, apenas `habitual`); os demais e as diferenças superiores a 75% abaixo do habitual ficam sem recomendação. Consulte a [metodologia](https://cloo.be/indice-de-precos/metodologia/).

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