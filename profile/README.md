<p align="center"><img src="https://raw.githubusercontent.com/nautlabsio/.github/main/profile/banner.png" alt="Naut Labs · A backtest is not an edge" width="100%"></p>

<p align="center">
<a href="https://nautlabs.io"><img alt="nautlabs.io" src="https://img.shields.io/badge/nautlabs.io-E2B24C?style=for-the-badge"></a>
<a href="https://okoterminal.com"><img alt="OKO terminal" src="https://img.shields.io/badge/OKO%20terminal-13213F?style=for-the-badge"></a>
<a href="https://x.com/NautLabsiO"><img alt="@NautLabsiO" src="https://img.shields.io/badge/@NautLabsiO-000000?style=for-the-badge&logo=x"></a>
</p>

We build order-flow and market-structure tools for futures traders, and [OKO](https://okoterminal.com), our own trading terminal.

Before anything is sold it has to beat random entry with the same exits, survive the number of settings we tried, and hold on data it has never seen. Most ideas don't make it. Here we give away the tests, the free tools, and the ideas that died.

### Start here

| | repo | what you get |
|---|---|---|
| 🪦 | [**backtest-graveyard**](https://github.com/nautlabsio/backtest-graveyard) | Trading ideas that looked good in a backtest and died, kept whole: the rule, the script, and the test that killed each one. Download one and try to make it work. |
| 🎲 | [**nulltest**](https://github.com/nautlabsio/nulltest) | One Python file: does this backtest result beat luck? Random entry, the number of settings tried, the drawdown path, a bootstrap. |
| 📈 | [**random-entry-benchmark**](https://github.com/nautlabsio/random-entry-benchmark) | TradingView indicator: what random trades with your stop, target and costs do on the chart you're looking at. |
| 📝 | [**backtest-spec-template**](https://github.com/nautlabsio/backtest-spec-template) | Write the test before you see the result. A template to test one idea honestly. |

### The gates

Costs → random entry → the number of settings tried → both halves of the data → an unseen period → neighbour settings → without the best days → drawdown path. [Read them](https://github.com/nautlabsio/backtest-graveyard/blob/main/METHOD/00-GATES.md).

### Not advice

Every result we show is a hypothetical backtest with its period and costs stated. Nothing here is investment advice or a recommendation to buy or sell. Futures trading involves substantial risk of loss and is not suitable for every investor.
