# Bollinger Band Breakout Strategy

A TradingView strategy that goes long when price breaks above its upper band and short when it breaks below its lower one.

![Pine Script v5](https://img.shields.io/badge/Pine%20Script-v5-2962FF)

![SPY with Bollinger Bands and triangles where the strategy flips between long and short](images/spy-example.png)

*The strategy's rules on SPY daily bars. This chart was made in Python. TradingView draws its own trade markers.*

## Contents

- [How it works](#how-it-works)
- [Set it up in TradingView](#set-it-up-in-tradingview)
- [Settings](#settings)
- [Run a realistic backtest](#run-a-realistic-backtest)
- [Read the results](#read-the-results)
- [Limitations](#limitations)
- [Credits and license](#credits-and-license)

## How it works

Bollinger Bands measure how far price has moved from its recent average. This version draws two sets around a 34-bar average:

| Line | Distance from the average | Role |
| --- | --- | --- |
| Middle line | None | The 34-bar average. Blue when price is at or above it, orange when below |
| Dotted lines | 1 standard deviation | **These trigger the trades** |
| Outer lines | 2 standard deviations | Visual guide only |

The rules:

| Signal | Action |
| --- | --- |
| Close crosses **above** the upper dotted line | Go long, closing any short |
| Close crosses **below** the lower dotted line | Go short, closing any long |

This is a trend-following approach: it buys strength and sells weakness. Many traders use Bollinger Bands the opposite way, betting that price will snap back to the average.

After its first signal, the strategy is always in the market, either long or short.

## Set it up in TradingView

1. Open [`strategy/bollinger_band_breakout.pine`](strategy/bollinger_band_breakout.pine) and copy all of the code.
2. In TradingView, open a chart and then the **Pine Editor**.
3. Create a new strategy, delete the starter code, and paste.
4. Click **Save**, give it a name, then click **Add to chart**. It appears as **MBB**.
5. Open the **Strategy Tester** to see the results.

**Keep the first line, `//@version=5`.** The code uses the `when` option, which was removed in Pine Script v6. You may see a warning about it in v5, but the script still runs.

## Settings

| Setting | Default | What it changes |
| --- | --- | --- |
| src | Close | Price used for the bands and signals |
| length | 34 | Bars in the average. Shorter reacts faster and trades more |
| mult | 2.0 | Width of the outer bands. **This does not change the trades** |

## Run a realistic backtest

The code doesn't set position size or trading costs, so TradingView's defaults apply. Before trusting any result, open the strategy's settings and check the **Properties** tab:

1. **Initial capital:** use an amount you would really trade.
2. **Order size:** try a percentage of equity. A size of one share or contract can make results look tiny next to a large starting balance.
3. **Commission and slippage:** enter your broker's real costs. Leaving them at zero flatters the results.

## Read the results

| Metric | What to ask |
| --- | --- |
| Net profit | Does it beat simply buying and holding over the same period? |
| Max drawdown | Could you have sat through the worst drop? |
| Profit factor | Gross profit divided by gross loss. Below 1 means it lost money |
| Percent profitable | Trend strategies often win less than half the time, so read this with the average win and loss |
| Total trades | Are there enough trades to mean anything? |
| Long vs. short | Is one side making all the money, or losing it? |

Then try the same settings on other tickers and time periods. A setting that works in only one place is probably luck.

## Limitations

- **Choppy markets hurt it.** When price moves sideways, the strategy can flip back and forth and lose a little each time.
- **It has no stop loss.** A position stays open until the opposite signal appears.
- **It shorts as well as buys.** Shorting carries extra costs and risks, and losses can exceed the original amount.
- **Backtests are hypothetical.** Real fills will differ.

## Credits and license

The band-drawing section matches *Bollinger Bands* (MBB), a script published on TradingView and signed by **Madrid**, dated September 14, 2014. This version adds breakout entry and exit rules.

No ownership is claimed over this code, and this repository doesn't grant a license to it.

## Disclaimer

For research and education only. This is not financial advice, and past results don't guarantee future ones.
