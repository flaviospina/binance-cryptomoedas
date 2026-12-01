# Corretoras fora do Brasil — comparação para o robô (dez/2026)

Pergunta do Flávio: *"procure corretoras de fora do Brasil"* como alternativa à Binance.

Resumo em uma frase: **em dezembro de 2026 não existe mais "corretora de fora" para
quem mora no Brasil.** Toda exchange que atende brasileiros precisou abrir entidade
local e pedir autorização ao Banco Central até 30/10/2026; as grandes globais
(Binance, Bybit, OKX, Kraken, KuCoin, Coinbase) fizeram isso e migraram os clientes
brasileiros para a entidade local. Quem não pediu tem de encerrar o atendimento a
brasileiros. A escolha, portanto, é entre **grupos estrangeiros com braço brasileiro**,
e o critério passa a ser técnico: suporte do Freqtrade, stoploss na exchange, taxas,
liquidez, dados históricos e situação no BC.

## 1. O que mudou na regulação (contexto)

- Resoluções BCB 519, 520 e 521 (nov/2025), em vigor desde **2/2/2026**: intermediar,
  custodiar ou negociar criptoativos para terceiros exige autorização do BC. Corretoras
  estrangeiras precisam constituir entidade no Brasil para pedir a licença.
- **30/10/2026**: prazo final para protocolar o pedido. Quem não protocolou precisa
  encerrar atividades no país (prazo de até 90 dias). A partir de **6/11/2026** bancos e
  instituições de pagamento não podem mais movimentar dinheiro para prestadoras sem
  autorização ou pedido em andamento.
- Em nov/2026 o BC havia **autorizado 24 instituições** e tinha **119 pedidos em exame**,
  entre eles Binance, Coinbase, Mercado Bitcoin, Bybit, OKX, Kraken (Payward Brasil) e
  KuCoin (Kucoin Brasil). "Em exame" **não** é autorização; é permissão para seguir
  operando enquanto o BC analisa.
- Pessoa física que compra, guarda e transfere o próprio patrimônio não precisa de
  autorização, mas continua obrigada a declarar e a pagar imposto.

O que isso significa para o robô:

- A **Binance já é "de fora"**: grupo estrangeiro, hoje atendendo brasileiros pela
  Binance Brasil Corretora de Câmbio e Valores Mobiliários S.A. (migração até
  29/10/2026). Spot continua; margem, loans, pool e 7 outros produtos foram cortados e
  cerca de 22 tokens deixaram de ser negociáveis por residentes no Brasil.
- Essas restrições **não afetam** o nosso desenho: o robô é Spot, sem alavancagem, e
  opera só pares de alta liquidez. Os tokens removidos são, em geral, de baixa liquidez.
- Bybit, OKX e as demais que atendem brasileiros aplicaram cortes equivalentes
  (derivativos, margem, alavancagem). Para Spot, nenhuma oferece algo que a Binance não
  ofereça; a diferença está em taxas, liquidez e qualidade de API.

## 2. Suporte do Freqtrade (fonte: documentação oficial, versão estável 2026.11)

Somente estas corretoras são **suportadas oficialmente** e têm `stoploss_on_exchange`
em Spot (nossa regra de segurança nº 1 depende disso):

| Corretora | Stoploss na exchange (Spot) | Observações técnicas do Freqtrade |
|-----------|-----------------------------|------------------------------------|
| **Binance** | limit | Referência do projeto; melhor liquidez; blacklist `BNB/*`. |
| **OKX** | market e limit | Exige *passphrase* da API. Só entrega 100 candles por chamada (download histórico lento, mas funciona). |
| **KuCoin** | market e limit | Exige *passphrase*. Blacklist `KCS/*`. |
| **Kraken** | market e limit | API só dá 720 candles históricos: backtest exige baixar **todos os trades** (`--dl-trades`), muito lento e pesado em RAM. |
| **Bitget** | market e limit | Exige *passphrase*. |
| **Gate.io** | limit | Taxas podem ser pagas em `POINT` (quebra o cálculo automático de taxa). |
| **HTX** (ex-Huobi) | limit | — |
| **BingX** | market e limit | — |
| **Bybit** | **❌ não disponível em Spot** | Só em futuros. **Elimina a Bybit** para o nosso desenho (Spot + stop na exchange). |
| Bitvavo, Hyperliquid (spot) | ❌ | Fora. |

Qualquer outra exchange do CCXT pode "funcionar", mas sem stoploss na exchange e sem
testes da equipe do Freqtrade. Não vale o risco.

## 3. Comparação das candidatas viáveis

Taxas Spot de entrada (maker/taker), sem desconto por volume ou token da casa. Fontes
secundárias; confirmar na página de taxas de cada uma antes de decidir.

| Corretora | Situação no BC (nov/2026) | Taxa base | Liquidez em pares USDT | Dados p/ backtest | Veredito p/ o robô |
|-----------|---------------------------|-----------|------------------------|-------------------|--------------------|
| **Binance (Brasil)** | Pedido em exame; clientes migrados p/ entidade local | 0,10 % / 0,10 % | A maior do mundo | Excelente (download direto, anos de 1h/4h em minutos) | **Melhor opção.** Já é a base do projeto. |
| **OKX** | Pedido em exame (OKX Serviços Digitais Ltda.); tokens indisponíveis na entidade local ficam congelados | 0,08 % / 0,10 % | Alta (top 3–5 global) | Boa, porém lenta (100 candles/chamada) | **Melhor alternativa.** Taxa menor, stop market e limit. |
| **KuCoin** | Kucoin Brasil em exame (fonte divergente: um levantamento não achou o protocolo) | 0,10 % / 0,10 % | Média-alta; mais altcoins pequenas | Boa | Alternativa aceitável; mais risco de pares ilíquidos. |
| **Kraken** | Pedido em exame (Payward Brasil) | 0,16 % / 0,26 % (Pro) | Alta em BTC/ETH, menor em alts USDT | **Ruim** (720 candles; precisa baixar trades) | Regulatoriamente sólida, mas cara e trabalhosa para backtest. |
| **Bitget** | Sem declaração pública localizada; resultado de busca cita incidente de segurança em set/2026 (não verificado) | 0,10 % / 0,10 % | Média | Boa | Não recomendo sem confirmar situação no BC e o incidente. |
| **BingX** | Nenhum protocolo no BC localizado; hack de US$ 43–52 mi em set/2024; PoR contestada; reclamações de saque | 0,10 % / 0,10 % (VIP exige API ≤ 20 %) | Média (CoinGecko ~17º) | Boa (1 000 candles/chamada) | Tecnicamente ok no Freqtrade, mas **não usar com dinheiro real**. Estudo em `docs/BINGX.md`. |
| **Gate.io / HTX** | Não encontrei protocolo no BC | 0,09–0,20 % | Média | Boa | Risco de perder acesso/ponte bancária; não recomendo. |
| **Bybit** | Bybit Brasil em exame | 0,10 % / 0,10 % | Alta | Boa | **Descartada**: sem stoploss na exchange em Spot. |

## 4. Imposto: por que "fora do Brasil" pode custar mais (confirmar com o contador)

Fontes secundárias (blogs especializados) convergem nisto; a lei é a 14.754/2023 e a
IN RFB 2.180/2024:

- Cripto **custodiada em corretora no exterior** entra no regime de aplicação financeira
  no exterior: **15 % sobre o ganho, apurado uma vez por ano** na declaração, **sem a
  isenção de R$ 35 mil/mês** de vendas. Perdas do ano compensam ganhos do ano.
- Cripto em **corretora brasileira** (inclusive a entidade local de um grupo
  estrangeiro, como a Binance Brasil) segue a regra de ganho de capital: isenção para
  vendas totais até R$ 35 mil/mês; acima disso, 15 % a 22,5 %, com DARF mensal.
- Para um robô que gira o capital várias vezes por mês, a isenção de R$ 35 mil tende a
  ser ultrapassada rápido, e o regime anual do exterior é operacionalmente mais simples
  (sem DARF mensal). Já para capital pequeno, a isenção mensal pode zerar o imposto.
  **Isso é uma decisão do contador, não do robô.** O export CSV mensal (Fase 5) sai em
  USDT e BRL justamente para servir aos dois regimes.
- Ponto nebuloso: com a migração dos clientes para entidades brasileiras, a custódia
  passa a ser **no Brasil** mesmo em "exchange estrangeira". Vale perguntar ao contador
  como ele enquadra a conta na Binance Brasil / OKX Brasil.

## 5. Custos ocultos de sair da Binance

- **Ponte em reais.** Entidades locais da OKX/KuCoin/Kraken podem ter depósito em BRL
  limitado ou inexistente; sem isso, o caminho é comprar USDT numa corretora brasileira
  e enviar on-chain (taxa de rede + duas pontas de KYC + registro de transferência).
- **Backtest refeito.** Dados de candle, taxas e lista de pares são por exchange. O
  Freqtrade salva dados em `user_data/data/<exchange>/`; trocar de exchange exige
  baixar tudo de novo e refazer a Fase 2.
- **Liquidez menor = slippage maior.** Em pares de altcoin, a OKX/KuCoin têm livros
  mais rasos que a Binance; para o nosso tamanho (centenas a poucos milhares de USDT)
  isso é irrelevante em BTC/ETH/SOL, mas aparece nos pares 10–20 do ranking.
- **Risco de contraparte.** Quanto menor a corretora, maior o risco de hack ou
  insolvência. Capital de robô deve ficar só o necessário na exchange.

## 6. Recomendação

1. **Manter a Binance (Brasil) como corretora principal** do projeto. É a referência do
   Freqtrade, tem a melhor liquidez, dados históricos perfeitos para a Fase 2, pedido em
   exame no BC, e o corte de produtos não toca o nosso desenho Spot.
2. **Preparar o projeto para OKX como alternativa** (feito nesta alteração: a corretora
   agora é escolhida no `.env`, com suporte a *passphrase*). Se a Binance Brasil restringir
   algo que nos afete, ou se as taxas pesarem no backtest (0,08 % vs 0,10 % no maker
   faz diferença em estratégia de muitos trades), a troca é um `make down`, trocar três
   linhas no `.env`, baixar dados e refazer o backtest.
3. **Não usar** Bybit (sem stop na exchange em Spot), nem corretoras sem pedido no BC
   (risco de perder acesso e ponte bancária), nem VPN para fingir residência fora do
   Brasil (viola termos de uso, trava saques no KYC e não muda a obrigação fiscal).
4. **Levar ao contador** a pergunta do regime tributário (item 4) antes da Fase 4.

## 7. Como trocar de corretora neste projeto

No `.env`:

```bash
FREQTRADE__EXCHANGE__NAME=okx          # binance | okx | kucoin | kraken | bitget
FREQTRADE__EXCHANGE__KEY=...
FREQTRADE__EXCHANGE__SECRET=...
FREQTRADE__EXCHANGE__PASSWORD=...      # passphrase da API (OKX, KuCoin, Bitget). Vazio na Binance/Kraken.
```

Depois: `make check && make list-pairs` (confere pares e conexão) e, para backtest,
`make download` (baixa para `user_data/data/<exchange>/`). A blacklist já inclui os
tokens de taxa de cada casa (`BNB`, `KCS`, `OKB`, `BGB`, `GT`, `HT`).

## Fontes

Regulação e situação das corretoras:
[Valor/CNB-SP](https://cnbsp.org.br/2025/11/11/valor-investe-banco-central-publica-regras-para-o-mercado-de-criptoativos-no-brasil-entenda-o-que-muda/) ·
[Mercado Bitcoin: o que muda em 30/10/2026](https://www.mercadobitcoin.com.br/blog/mb-explica/regulacao-cripto-no-brasil-o-que-muda/) ·
[Paradigma: prazo de 30/10/2026](https://paradigma.education/guias/corretora-de-cripto-autorizada-pelo-banco-central/) ·
[BC autoriza 24 instituições](https://brasilemfolhas.com.br/2026/11/banco-central-autoriza-24-instituicoes-a-operar-com-criptoativos/) ·
[Bitnotícias: quem pediu licença](https://bitnoticias.com.br/noticias/o-prazo-do-banco-central-acabou-e-agora-quem-pediu-licenca-cripto/) ·
[Livecoins: lista completa de pedidos](https://livecoins.com.br/bcb-divulga-lista-completa-de-corretoras-de-criptomoedas-com-pedidos-de-licenca-para-operar-no-brasil/) ·
[Symplexia: situação de cada exchange](https://news.symplexia.com/pt-br/2026/10/nova-economia/cryptomoedas/regulacao-cripto-veja-a-situacao-de-cada-exchange-no-processo-de-autorizacao-do-banco-central/) ·
[Rio Times: Coinbase e Kraken](https://www.riotimesonline.com/brazil-crypto-license-deadline-coinbase-kraken) ·
[Bitnotícias: Kraken protocola](https://bitnoticias.com.br/radar/webull-rendimento-kraken-parfin-e-btg-pacutal/) ·
[Blueconsult: situação de cada corretora](https://blueconsult.com.br/quem-vai-pedir-autorizacao-banco-central-situacao-de-cada-corretora/)

Binance e Bybit no Brasil:
[Binance Brasil FAQ oficial](https://www.binance.info/pt-BR/support/faq/detail/d79576b30c8240118a043129e0c21398) ·
[Webitcoin: 8 serviços e 22 tokens](https://webitcoin.com.br/binance-restringe-8-servicos-e-22-criptomoedas-no-brasil/) ·
[Declarando Bitcoin: migração da Binance](https://www.declarandobitcoin.com.br/post/a-binance-vai-migrar-suas-opera%C3%A7%C3%B5es-para-o-brasil-em-outubro-de-2026-entenda-a-isen%C3%A7%C3%A3o-de-r-35-mil) ·
[Livecoins: Bybit migra brasileiros](https://livecoins.com.br/bybit-vai-migrar-usuarios-brasileiros-para-entidade-local-e-restringir-produtos-com-novas-regras-no-brasil/) ·
[TechCripto: Bybit restringe derivativos](https://techcripto.com/noticias/bybit-brasileiros-novas-regras-2026/05/2026/)

Freqtrade (documentação oficial, branch stable):
[exchanges.md](https://github.com/freqtrade/freqtrade/blob/stable/docs/exchanges.md) ·
[stoploss.md](https://github.com/freqtrade/freqtrade/blob/stable/docs/stoploss.md) ·
[tabela de recursos por exchange](https://github.com/freqtrade/freqtrade/blob/stable/docs/includes/exchange-features.md)

Taxas (fontes secundárias):
[OKX: comparação de taxas](https://www.okx.com/learn/crypto/crypto-exchange-fees-comparison) ·
[Coin Bureau: menores taxas 2026](https://coinbureau.com/analysis/best-crypto-exchange-with-lowest-fees) ·
[crypto.news: maker/taker em 8 exchanges](https://crypto.news/maker-and-taker-fees-compared-across-8-crypto-exchanges/)

Imposto:
[Controle Cripto: Lei 14.754](https://plat.controlecripto.com.br/blog/lei-14754-tributacao-de-criptomoedas) ·
[Controle Cripto: Resoluções 519/520/521 e IR](https://plat.controlecripto.com.br/blog/novas-regras-banco-central-exchanges-cripto) ·
[Patrimo: IR 2026 cripto](https://www.patrimo.app/blog/como-declarar-criptomoedas-ir-2026)
