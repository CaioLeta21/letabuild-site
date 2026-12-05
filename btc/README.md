# Termômetro do Bitcoin

Página publicada em **https://letabuild.com/btc/**. Mostra sinais de compra e venda de bitcoin a partir de
8 indicadores on-chain e de mercado, consolidados num único score.

Este repositório guarda o site inteiro do letabuild; o termômetro é só esta pasta (`btc/`) e as rotinas
que atualizam os dados (`.github/workflows/` e `scripts/`). A Cloudflare publica a partir deste
repositório: o que está aqui é o que está no ar.

## Onde está cada coisa

| Arquivo | O que é |
|---|---|
| `btc/index.html` | A página. Carrega `_astro/indicadoresbtc.astro_astro_type_script_index_0_lang.DNGbhzq7.js`. |
| `btc/_astro/indicadoresbtc...DNGbhzq7.js` | Uma linha: importa o painel e inicia em português. |
| **`btc/_astro/btc-dashboard.lb20261122.js`** | **Todo o painel: busca dos dados, cálculo dos indicadores, notas, score e gráficos.** |
| `btc/profit-loss-extension.js` e `.css` | Card extra "% do supply em lucro" (não entra no score). |
| `btc/data/*.json` | Dados gravados pelas rotinas automáticas (abaixo). |

O painel é a **versão compilada** (Astro/Vite, minificada, numa linha só). O código-fonte original não
está no repositório; as mudanças são feitas direto no arquivo compilado, com um nome novo
(`btc-dashboard.lb<data>.js`) e o import atualizado no arquivo `indicadoresbtc...DNGbhzq7.js`.

Os outros `btc-dashboard.*.js` e `indicadoresbtc...*.js` da pasta `_astro/` são **versões antigas, que
não estão em uso**. Para saber qual está valendo, siga os imports a partir de `btc/index.html`.

Para achar as partes no arquivo compilado, procure por:
- `function Ag(` — cálculo do score consolidado
- `function ua(`, `fa(`, `ga(`, `pa(`, `ma(`, `Dg(`, `Tn(` — faixas de cada indicador
- `async function Cg(` — busca de todos os dados
- `function On(` — RSI de 14 períodos; `function Pg(` — média de 200 semanas
- `__lbStale` — regra de dado desatualizado

## Como o score é calculado

Cada indicador recebe uma nota de **−2 (venda forte) a +2 (compra forte)**. O score consolidado é a
**média simples** das notas dos indicadores disponíveis (o visitante pode desmarcar indicadores).

| Indicador | Valor usado | +2 | +1 | 0 | −1 | −2 |
|---|---|---|---|---|---|---|
| Média de 200 semanas | preço ÷ média de 200 semanas | < 1 | < 1,2 | < 2,5 | ≤ 3,5 | > 3,5 |
| MVRV | valor de mercado ÷ valor realizado | < 1 | < 1,5 | < 2,5 | ≤ 3,5 | > 3,5 |
| Fear & Greed | índice de 0 a 100 | ≤ 10 | ≤ 25 | ≤ 74 | ≤ 90 | > 90 |
| SOPR | lucro/prejuízo das moedas movidas no dia | < 0,95 | < 0,99 | < 1,04 | ≤ 1,08 | > 1,08 |
| RHODL | razão entre faixas de idade das moedas | ≤ 350 | ≤ 1.000 | ≤ 10.000 | ≤ 50.000 | > 50.000 |
| RSI mensal BTC/USD | RSI de 14 meses | < 30 | < 40 | < 60 | < 70 | ≥ 70 |
| RSI mensal BTC/ouro | RSI de 14 meses do bitcoin medido em ouro | < 30 | < 40 | < 60 | < 70 | ≥ 70 |
| CVDD | preço ÷ CVDD (piso histórico de Willy Woo) | < 1,5 | < 3 | < 6 | ≤ 10 | > 10 |

Score consolidado: **≥ 1,5 COMPRA FORTE · ≥ 0,5 COMPRA · entre −0,5 e 0,5 NEUTRO · ≤ −0,5 VENDA ·
≤ −1,5 VENDA FORTE**.

As notas são em degraus: se o preço muda mas nenhum indicador cruza uma faixa, o score fica igual.

**Dado desatualizado:** MVRV, Fear & Greed, SOPR, RHODL e CVDD com o último ponto mais velho que
**10 dias** aparecem como "DESATUALIZADO" e **saem da média**. Média de 200 semanas e RSIs são
calculados a partir do preço e sempre estão em dia.

## De onde vem cada dado

| Dado | Fonte | Como chega à página |
|---|---|---|
| Preço de agora | Binance (BTCUSDT) | Navegador, ao vivo |
| Preço diário desde 2010 (média de 200 semanas, RSI mensal) | Coin Metrics Community API (PriceUSD) | `btc/data/market.json` |
| MVRV (e realized price = preço ÷ MVRV) | Coin Metrics (CapMVRVCur) | `btc/data/market.json` |
| Fear & Greed | alternative.me | `btc/data/market.json` |
| BTC/ouro mensal | Binance (BTCUSDT ÷ PAXGUSDT) | Navegador |
| RHODL | BGeometrics (`charts.bgeometrics.com/files/rhodl.json`) | Navegador |
| SOPR | checkonchain (gráfico de SOPR, D-1) | `btc/data/sopr.json` |
| CVDD | série "v2" (fundos de ciclo: 3.199 em dez/2018, 15.602 em nov/2022), estendida com a do bitcoin-data.com ajustada pela escala | `btc/data/cvdd.json` e `cvdd-btc-merged.json` |
| % do supply em lucro (só o card extra) | api.bitcoin-data.com | `btc/data/supply-profit.json` |

## Rotinas que atualizam os dados

| Rotina | Script | Quando | Grava |
|---|---|---|---|
| `.github/workflows/update-market.yml` | `scripts/update_market.py` | a cada 2 horas | `market.json` |
| `.github/workflows/update-onchain.yml` | `scripts/update_onchain.py` | todo dia, 9h45 UTC | `sopr.json`, `cvdd.json`, `cvdd-btc-merged.json` |
| `.github/workflows/update-supply-profit.yml` | `scripts/update_supply_profit.py` | todo dia, 9h20 UTC | `supply-profit.json` |

Cada script explica no cabeçalho por que existe e de onde tira os dados. A API do bitcoin-data.com
limita a 10 requisições por hora por IP; para testar, rode a rotina no GitHub em vez de chamar a API
da sua máquina.

## Aviso

Ferramenta informativa. Os indicadores são estimativas e já erraram em ciclos anteriores.
Não é recomendação de investimento.
