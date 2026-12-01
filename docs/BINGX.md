# Estudo: BingX como corretora para o robô (dez/2026)

Pedido do Flávio: *"faça um estudo sobre a BingX"*. Mesmos critérios usados em
`CORRETORAS.md`: situação no Brasil, segurança, liquidez, taxas, API e suporte do
Freqtrade. Fontes no fim. Páginas de notícias não puderam ser abertas por esta sessão;
o que vem de resumos de busca está marcado como fonte secundária.

## Veredito em três linhas

- **Tecnicamente, serve.** O Freqtrade suporta a BingX oficialmente desde 2024.5, com
  stoploss na exchange em Spot nos dois tipos (market e limit) e 1 000 candles por
  chamada, melhor para backtest do que a OKX.
- **Regulatória e reputacionalmente, é a pior das candidatas.** Não localizei pedido de
  autorização no Banco Central; sofreu hack de dezenas de milhões em set/2024; a prova
  de reservas é contestada; há reclamações recentes de saques bloqueados; e os descontos
  VIP excluem contas com mais de 20 % de volume via API, ou seja, robôs.
- **Recomendação: não usar com dinheiro real.** No máximo, como fonte de dados ou
  dry-run. Binance continua principal e OKX a alternativa.

## 1. Ficha

| Item | Dado | Confiança |
|------|------|-----------|
| Origem | Fundada em 2018 como Bingbon; rebatizada BingX em 2021 | alta |
| Sede | Declarada em Singapura; páginas oficiais não nomeiam sede; escritórios em vários países | média |
| Foco | Derivativos e *copy trading*; Spot é secundário | alta |
| Registros | AUSTRAC (Austrália), FIU Estônia (VASP), CNV Argentina, MSB FinCEN (EUA, sem operar lá) | média |
| Licenças relevantes que **não** tem | MiCA (UE), BitLicense (NY), DFSA (Dubai); fora do registro ESMA de CASPs em ago/2026 | média |
| Usuários declarados | "10 mi+" (autodeclarado) | baixa |

## 2. Situação no Brasil

- **Banco Central.** Nenhuma fonte encontrada cita protocolo da BingX no processo de
  autorização de PSAV (prazo 30/10/2026). Um levantamento fiscal de maio/2026 afirma
  que ela "não possui autorização formal do BC como PSAV". As listas de pedidos "em
  exame" que localizei citam Binance, Bybit, OKX, Kraken, KuCoin e Coinbase, não a BingX.
  **Confirmar na lista oficial do BC antes de qualquer decisão**, mas o cenário mais
  provável é que não protocolou.
- **Consequência prática.** Desde 6/11/2026 bancos e instituições de pagamento não
  podem movimentar dinheiro para prestadoras sem autorização ou pedido em andamento.
  Quem não protocolou deve encerrar o atendimento a brasileiros em até 90 dias. Para
  um robô que precisa operar 24/7 por meses, o risco de a conta ser restringida no
  meio da Fase 3 ou 4 é real.
- **Pix.** Os próprios artigos da BingX dizem que o Pix funciona "via comerciantes
  locais verificados ou parceiros fiat", não por entidade própria; saque para CNPJ não
  é suportado. Isso é P2P/terceiro, não ponte bancária regulada.
- **Reclame Aqui.** Empresa **não verificada**, sem selo, menos de 50 % das reclamações
  respondidas no painel geral, classificação "Não recomendada" em 2026. Padrão das
  queixas: saques e contas bloqueados por "comportamento de trading anormal" sem prova,
  pedidos repetidos de documentos, 2FA por e-mail que não chega. Há reclamações de
  nov/2026 sem resposta. Volume de queixas é pequeno (dezenas), mas o tipo (saque
  travado) é exatamente o pior cenário para capital de robô.

## 3. Segurança

- **Hack de set/2024.** Comprometimento de *hot wallet*; estimativas de US$ 26 mi
  (alerta inicial), US$ 43 mi (PeckShield) a US$ 52 mi (Halborn, reportagens
  posteriores). A empresa chamou de "perda menor" no início, depois reconheceu valor
  maior; reembolsou usuários com capital próprio e criou um fundo de segurança e o
  programa ShieldX (firewall de carteiras, monitoramento 24/7). Saques voltaram em dias.
- **Prova de reservas.** Ponto contestado: fontes afiliadas falam em relatório mensal
  Merkle com 100 % de colateral e auditorias Mazars/Hacken; análises independentes dizem
  que **não há atestado de terceiros em cadência fixa** até ago/2026. Trate como "sem
  PoR auditada".
- **Leitura para o robô.** Reembolsar um hack é bom sinal; ter sido hackeada e não
  publicar PoR auditada é mau sinal. Capital em exchange é risco de contraparte; aqui
  ele é maior do que na Binance, OKX ou Kraken.

## 4. Mercado e liquidez

| Métrica | BingX | Referência |
|---------|-------|------------|
| CoinGecko Trust Score | 9/10, ~17º lugar (set/2026) | Binance, OKX, Bybit no topo com 10/10 |
| Volume 24 h normalizado | US$ 390–530 mi (fontes divergem) | Binance: dezenas de bilhões |
| CoinMarketCap | ~19º (snapshot antigo) | — |
| Profundidade de livro BTC/USDT | **não encontrei dados** | — |

Interpretação: liquidez suficiente para BTC/ETH/SOL em lotes de centenas de USDT, mas
livros mais rasos nos pares 10–20 do nosso ranking por volume. Nossos filtros de spread
(`SpreadFilter`) e volume cortariam mais pares do que na Binance, reduzindo a
diversificação. Parte do volume de exchanges de segundo escalão é inflado; o CoinGecko
já normaliza, por isso o número acima é menor que o anunciado pela casa.

## 5. Taxas

- **Base Spot: 0,10 % maker / 0,10 % taker.** Igual à Binance, pior que a OKX (0,08 %
  maker). Ranking FeeEdge: 16º de 33 exchanges em taxa base.
- **VIP.** Descontos a partir de ~500 mil USDT/30 dias (fontes divergem nos degraus), mas
  os níveis mais altos exigem **volume via API ≤ 20 %** do total. Um robô é 100 % API,
  então **nunca chega aos descontos**. Para nós a taxa é 0,10 % fixo.
- Saque de USDT: taxa de rede, normal. Sem taxa de depósito cripto.

## 6. API e Freqtrade

Dados lidos diretamente do código do Freqtrade 2026.11 (`freqtrade/exchange/bingx.py`) e
do CCXT atual (`ccxt/bingx.py`):

| Recurso | Situação | Impacto |
|---------|----------|---------|
| Suporte oficial no Freqtrade | Sim, desde 2024.5 | OK |
| `stoploss_on_exchange` Spot | **market e limit** | Melhor que Binance (só limit) |
| Candles por chamada | 1 000 | Download de 3 anos de 1h/4h rápido |
| `time_in_force` | GTC, IOC, PO | OK |
| Download de trades (`--dl-trades`) | Não suportado (`trades_has_history: False`) | Irrelevante; usamos candles |
| Passphrase | Não exige (só key + secret) | Simples |
| Rate limit CCXT | 100 ms entre chamadas | Normal |
| Timeframes 1h/4h | Suportados | OK |
| Bugs conhecidos | CCXT corrigiu em 2024 erros em ordens TP/SL Spot e em parsing de stop (`stopPrice` vazio); sem issues de 2025–2026 localizadas | Monitorar em dry-run |
| Mercado-alvo declarado no CCXT | `countries: ['US']` (comentário: América do Norte, UE, HK, Taiwan) | Brasil não é mercado prioritário |

Conclusão técnica: entre as suportadas, a BingX é **confortável de operar com o
Freqtrade**, com dados históricos bons e stop nos dois tipos. O problema não é a API.

## 7. Comparação resumida

| Critério (peso) | Binance | OKX | BingX |
|-----------------|---------|-----|-------|
| Pedido no BC / continuidade no Brasil (alto) | em exame, entidade local | em exame, entidade local | **não localizado** |
| Risco de contraparte: hack recente, PoR (alto) | PoR mensal, sem hack recente | PoR mensal | hack 2024, PoR contestada |
| Saques / reputação no Brasil (alto) | ok | ok | reclamações de bloqueio |
| Liquidez Spot (médio) | máxima | alta | média |
| Taxa efetiva p/ robô (médio) | 0,10 % | 0,08/0,10 % | 0,10 % sem VIP |
| Freqtrade: stop na exchange (alto) | limit | market+limit | market+limit |
| Dados p/ backtest (médio) | excelente | lento (100/chamada) | bom (1 000/chamada) |
| **Veredito** | **principal** | **alternativa** | **não usar com dinheiro real** |

## 8. Se mesmo assim quiser testar

Sem risco de capital, dá para usar a BingX em dry-run ou só para baixar dados:

```bash
# .env
FREQTRADE__EXCHANGE__NAME=bingx
FREQTRADE__EXCHANGE__KEY=      # vazio em dry-run
FREQTRADE__EXCHANGE__SECRET=
FREQTRADE__EXCHANGE__PASSWORD= # BingX não usa passphrase
```

`make check` vai emitir um aviso ("fora da lista recomendada") de propósito. Antes de
pensar em dinheiro real nela, as condições mínimas seriam: pedido de PSAV na lista
oficial do BC, PoR auditada por terceiro e seis meses sem incidentes.

## Fontes

Brasil e regulação:
[bitsARK: BingX e Receita/IR offshore (mai/2026)](https://bitsark.com/pt/exchanges/bingx/) ·
[Transfeera: PSAV e prazo](https://transfeera.com/blog/psav-regulacao-banco-central/) ·
[Hodle: vedação a partir de 6/11/2026](https://hodle.com.br/articles/psav-regulacao-banco-central) ·
[Mattos Filho: normas do BC](https://www.mattosfilho.com.br/unico/normas-regulamentacao-ativos-virtuais/) ·
[Reclame Aqui: página da BingX](https://www.reclameaqui.com.br/empresa/corretora-bing-x/) ·
[Reclame Aqui: conta bloqueada e saques suspensos](https://www.reclameaqui.com.br/corretora-bing-x/bingx-bloqueia-conta-suspende-saques-e-trading-sem-comprovar-qualquer-irregularidade_IvBuMVb7p3Zc7EC0/) ·
[BingX (própria): Pix no Brasil](https://bingx.com/en/learn/article/top-pix-supported-crypto-exchanges-in-brazil-compared) ·
[BingX (própria): saque em BRL](https://bingx.com/en/learn/article/cashing-out-how-to-sell-crypto-withdraw-brazilian-reals-brl)

Segurança:
[The Block: exploit de US$ 43 mi (PeckShield)](https://www.theblock.co/post/317448/crypto-exchange-bingx-faces-an-estimated-43-million-security-exploit-peckshield) ·
[Halborn: explicação do hack](https://www.halborn.com/blog/post/explained-the-bingx-hack-september-2024) ·
[Cointelegraph: ShieldX após o hack](https://cointelegraph.com/news/bingx-launches-security-initiative-after-multi-million-dollar-hack) ·
[Crypto Briefing: promessa de reembolso](https://cryptobriefing.com/bingx-wallet-breach-reimburse) ·
[TetherBack: segurança e regulação 2026](https://tetherback.com/blog/is-bingx-safe-security-regulatory-review) ·
[FXEmpire: review 2026](https://www.fxempire.com/exchanges/bingx)

Mercado e taxas:
[CoinGecko: ranking por Trust Score](https://www.coingecko.com/en/exchanges) ·
[TradingFinder: review ago/2026](https://tradingfinder.com/exchanges/bingx/) ·
[FeeEdge: taxas BingX](https://feeedge.com/exchanges/bingx) ·
[Brokersift: tabela de taxas](https://brokersift.com/exchanges/bingx/fees) ·
[Castle Crypto: review e VIP](https://castlecrypto.gg/bingx-review/)

Freqtrade e CCXT:
[Freqtrade exchanges.md (stable)](https://github.com/freqtrade/freqtrade/blob/stable/docs/exchanges.md) ·
[Freqtrade bingx.py](https://github.com/freqtrade/freqtrade/blob/stable/freqtrade/exchange/bingx.py) ·
[Release 2024.5 (suporte à BingX)](https://github.com/freqtrade/freqtrade/releases) ·
[CCXT issue 22555: parsing de stop na BingX](https://github.com/ccxt/ccxt/issues/22555) ·
[CCXT issue 22284: TP/SL em Spot](https://github.com/ccxt/ccxt/issues/22284)
