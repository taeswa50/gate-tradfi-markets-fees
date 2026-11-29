# Gate.io TradFi: What Can You Trade, What Does It Cost, and Is 500x Leverage Available on Every Market? (MT5, gStocks and Overnight Fees Explained)

Gate.io TradFi is the contracts-for-difference (CFD) section inside a normal Gate account. You post USDT as margin, the platform shows it as USDx at 1:1 with no conversion or custody fee, and you trade forex, metals, indices, commodities and selected stock CFDs without owning the underlying asset. Order fees start at $0.018 per order, leverage runs up to 500× on forex, metals and indices but stops at 5× on stock CFDs, and anything you hold across a market close picks up overnight financing.

That last item decides whether Gate TradFi is cheap or expensive for you, so it gets its own section below.

> **Pick your route first.** Buying US, Hong Kong or Korean shares with USDT and no overseas brokerage account: Gate Stocks. Shorting an index or running high leverage on EUR/USD or gold: CFDs. Needing to trade at 3 a.m. on a Sunday: perpetual futures or gStocks. 👉 [Compare the four routes on the Gate TradFi page](https://www.gate.com/tradfi?ref=BVgVBl9c)

## What Gate TradFi actually covers

Four numbers sit at the top of the product page: 12,500+ stocks, 500+ CFD markets, 130+ perpetual futures and 55+ gStocks. Behind them are six asset groups: gold and metals, global stocks, forex, global indices, commodities and crypto.

The stock side spans three markets with separate sessions (Beijing time, and the page marks these as reference only):

- **US stocks:** 21:30–04:00 during daylight saving time
- **Hong Kong stocks:** 09:30–16:00
- **Korean stocks:** 08:00–15:30

Named instruments on the page include gold, silver, NAS100 and SPX500. The web version went live on 2 February 2026 and closed out the public beta, so the App and the browser now share the same funds, risk controls and position data. You do not open a second account to trade crypto and traditional assets; Spot, Futures and TradFi sit under one Gate login.

## The four ways to trade, side by side

Gate TradFi has no subscription tiers, no monthly fee and no "basic versus pro" version. What it has is four ways to take exposure, and they differ mainly on leverage, trading hours and whether you end up holding a token.

| Route | What you get | Leverage and hours | Cost and funding | Entry |
| --- | --- | --- | --- | --- |
| **Gate Stocks** | Direct dealing in US, Hong Kong and Korean shares with USDT; no overseas brokerage account, no currency conversion; dividends and splits/reverse splits sync automatically | Trades in the underlying market session; leverage terms are not published on the product page | Trading commission; USDT is the settlement asset | [Trade stocks with USDT](https://www.gate.com/tradfi?ref=BVgVBl9c) |
| **CFDs** | Price exposure to stocks, indices, metals, forex and commodities without holding the asset; long or short | Up to 500× fixed on forex, metals and indices; up to 5× fixed on stock CFDs; fixed sessions with market closures | From $0.018 per order, fixed rates for major assets adjusted by VIP tier, plus overnight fees across closures | [Open the CFD markets](https://www.gate.com/tradfi?ref=BVgVBl9c) |
| **Perpetual Futures** | Leveraged, two-way positions with 24/7 trading and hedging | Leverage available; per-contract limits are shown on the platform rather than in the marketing copy | Funding and trading fees per contract | [See the perpetual contracts](https://www.gate.com/tradfi?ref=BVgVBl9c) |
| **gStocks** | Stocks mapped 1:1 to on-chain assets, tradable and transferable on-chain | 24/7, no market close | On-chain trading costs; leverage terms not published | [View the tokenized stocks](https://www.gate.com/tradfi?ref=BVgVBl9c) |

The distinction that matters in practice: Gate Stocks and CFDs follow exchange hours, perpetuals and gStocks do not, and only gStocks leaves you holding a transferable on-chain asset.

## Fees: the $0.018 headline and the number that decides your cost

Gate publishes "TradFi CFD trading fees as low as $0.018 per order", with fixed rates on major assets that adjust by VIP tier. Treat the $0.018 as a floor rather than a quote for your account, because your tier sets the actual number.

The line that changes outcomes is the next one: positions held across market closures incur overnight fees, described as in line with standard market practice. Gate's help documentation spells out the mechanics. Swap is charged at the end of each trading day and folded into unrealized P&L, and on the designated settlement day each week (typically Wednesday, subject to platform settlement time) the swap is multiplied by three to cover Saturday and Sunday, when markets are shut and charges cannot be applied. Rates vary by asset and are shown on the individual trading pair page rather than in a single table.

What that means for planning:

- **Intraday, closed before the session ends:** cost is the per-order fee plus spread, and nothing else accrues.
- **Gold, an index or a currency pair held for a week:** the triple swap alone accounts for three days of financing, so a leveraged position can burn more in carry than in commissions.
- **A stock CFD held for months:** 5× cap limits the notional, but overnight fees still run every day the position stays open across a close.

No published figure covers point spreads, minimum deposits or per-asset swap rates, so price the specific instrument before sizing a position. 👉 [Check a pair's swap details before you hold overnight](https://www.gate.com/tradfi?ref=BVgVBl9c)

## Leverage is tiered, and 500× does not apply to stocks

This is the point most summaries blur. Gate's own description splits it cleanly: forex, metals and indices support up to 500× fixed leverage, while stock CFDs support up to 5× fixed leverage. The platform frames the high-leverage side as being primarily for experienced traders with risk management capabilities.

So "500× on Gate TradFi" is accurate for a EUR/USD or gold position and wrong for a Tesla CFD. Trading mechanics follow standard CFD rules: fixed hours and closures, cross-margin across positions, and long–short hedging inside the same account.

At 500×, a 0.2% move against a position wipes the margin behind it. Cross-margin means losses on one position can draw on margin posted for another, which is worth knowing before you run a hedged book alongside a directional one.

## Fixed sessions versus 24/7

Equity and CFD trading here runs on market hours, not on a crypto clock. US shares trade through the Beijing-time window above during daylight saving, Hong Kong and Korean names run their own sessions, and weekends are closed.

If your reason for wanting traditional assets is that you trade at night or on weekends, the CFDs will frustrate you. Perpetual futures and gStocks are the two routes that run around the clock; gStocks additionally lets you move the tokenized share on-chain, which is the closest thing here to holding an asset rather than a contract.

## MT5 and the rest of the terminal

Gate TradFi integrates MetaTrader 5 for order execution, risk management and position data synchronization, so traders who already work in MT5 keep their tooling. The native terminal adds live market data, TradingView charts, multiple order types, take-profit and stop-loss orders, and cross-device sync between App and web.

Around the four core products sit Copy Trading, grid and DCA bots, leveraged ETFs that need no margin, European options with T-shaped quotes, Alpha Markets, a zero-fee zero-slippage Convert tool, and TradFi Earn for yield on idle balances. Those are supporting features; none of them changes the fee and leverage structure above.

## How to start

Gate's own sequence is five steps:

1. Update the App or log in through the web.
2. Enter the TradFi section.
3. Enable the relevant permissions.
4. Transfer USDT into the TradFi sub-account, where it displays as USDx at 1:1.
5. Choose an instrument, then manage orders and positions.

There is no second registration and no separate brokerage application. 👉 [Create a Gate account and fund the TradFi sub-account](https://bit.ly/GateVIP)

## Volume figures, and one number to treat carefully

Gate reported cumulative TradFi trading volume above $20 billion with peak daily volume over $5 billion, in its 2 February 2026 announcement. That is the official figure with a clear date attached.

A third-party write-up in mid-2026 put cumulative volume above $33 billion "as of early 2026" and mentioned a 125% reserve ratio. The date is vague, the source is a news page carrying its own broker advertising, and the reserve ratio does not appear in Gate's own materials. If you see $33 billion quoted as current, it is worth knowing where it came from.

## Who should skip this, and the availability question

Gate TradFi is a poor fit if you need a licensed brokerage with investor compensation schemes, if you plan to hold gold or index exposure for weeks without paying financing, if you want to trade US stocks outside their session, or if your jurisdiction is on Gate's restricted list.

On that last point, Gate's own disclaimer states that it may restrict or prohibit certain services in specific jurisdictions. The global user agreement carries a restricted-locations clause, and several markets are served by separate local Gate entities with a narrower product range than the global site. Check your own eligibility before depositing, and read the user agreement rather than relying on a list in a blog post.

## FAQ

**How does USDT become USDx?**
You transfer USDT into the TradFi sub-account and the system displays it as USDx on a 1:1 basis. There is no conversion fee and no separate custody arrangement; USDx is the internal pricing unit for the TradFi section.

**Is there a monthly or annual subscription?**
No. Gate TradFi has no subscription tiers. Revenue comes from per-order fees (from $0.018, tier-adjusted), spreads and overnight financing on positions held across market closures.

**What is the difference between a stock CFD and gStocks?**
A stock CFD is a contract on a price with leverage capped at 5×, settled in your account and closed during market hours. A gStock is a 1:1 on-chain mapping of a share, tradable 24/7 and transferable on-chain. One gives leveraged exposure, the other gives a token.

**Can I use 500× on any instrument?**
No. The 500× cap covers forex, metals and indices. Stock CFDs top out at 5×.

## Which route fits you

- Want to own US, Hong Kong or Korean shares and settle in USDT without opening a brokerage account abroad: **Gate Stocks**.
- Want to short an index, trade gold intraday, or use high leverage on currencies: **CFDs**, with the overnight and triple-swap cost priced in before you hold past a close.
- Want exposure that trades at weekends or sits on-chain: **perpetual futures** for leveraged 24/7 trading, **gStocks** for a transferable tokenized share.

Two checks before you place anything: confirm your jurisdiction is served by the global platform, and open the specific instrument page to see its swap rate, since no single published table covers it. 👉 [Start on Gate TradFi with the live instrument list](https://www.gate.com/tradfi?ref=BVgVBl9c)
