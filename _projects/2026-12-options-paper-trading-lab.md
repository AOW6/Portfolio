---
layout: project
title: "Options Paper-Trading Lab"
description: "An iterative algorithmic trading research platform: ten independent Python strategies, historical replay, quote recording, risk controls, and a comparative performance dashboard."
technologies:
  - Python
  - SQLite
  - JavaScript
featured: true
permalink: /projects/options-paper-trading-lab/
image: "/assets/images/options-paper-lab.svg"
imagealt: "Minute-by-minute ranges of simulated QQQ put returns. Only one of 780 observations crossed the 50 percent target."
---

*The chart shows minute-by-minute ranges calculated from recorded option bids while a simulated QQQ position was open. The first and last minutes cover only part of a minute.*

## Project overview

I developed an algorithmic options paper-trading lab to investigate how entry filters, exit management, and position sizing affect strategy performance. Rather than continually replacing a single bot with its latest version, I built independent variants that could run concurrently on the same market sessions, preserving a baseline against which to test each change.

The project grew from a single Python simulator into ten strategies, a market-data recorder, historical replay tools, a local performance dashboard, and an isolated broker-execution test prototype. I used AI-assisted software development to iterate on the implementation, investigate anomalies, and test hypotheses against recorded observations.

**All trading results on this page are simulated. No real-money trading is represented.**

## Strategy architecture

The baseline strategy monitors SPY and QQQ for a breakout of the first 15 minutes' price range, confirms direction against volume-weighted average price (VWAP), and makes entry decisions on completed five-minute candles. It selects short-dated call or put options and simulates purchases at the observed ask and liquidation at the bid, accounting for modeled fees of $0.65 per contract on each side.

Each version maintains an independent process, position state, trade ledger, and activity log. macOS LaunchAgents start the strategies on the scheduled sessions. This architecture lets the same market move produce different outcomes based on each variant's rules, without sharing simulated capital or interfering with another bot.

### Strategy development timeline

| Version | Change from earlier versions | Research question |
| --- | --- | --- |
| V4.1 | Baseline single-contract strategy; 25% stop-loss, 50% target, no trailing protection | How does a fixed risk/reward exit behave? |
| V4.2.1 | Profit protection arms at +20%, with a fixed +10% exit floor; improved reliability | Can a profitable trade give back less of its gain? |
| V4.3C | Adaptive, ratcheting profit protection armed at +15%; trailing distance responds to EMA momentum and reversal signals | Can protection adapt to the strength of a trend? |
| V4.3D | Dynamic contract quantity constrained by 15% capital allocation, available risk budget, per-contract cost cap, and quote depth | Does sizing positions at entry improve results without excessive exposure? |
| V4.3E.2 | Preserves C's single-contract core and conditionally adds contracts as the position develops; separate lot accounting and protections | Can profitable positions be scaled without sacrificing the baseline strategy? |
| V4.4 | Adds relative volume (RVOL ≥ 1.00), directional pressure ≥ 0.15, and a favorable completed-candle close to C's entries | Can stronger entry confirmation filter out unsuccessful trades? |
| V4.5 | Relaxes RVOL to ≥ 0.70, requires directional candle strength > 0.50, and removes the pressure gate; retains C's exits | Does a less restrictive filter retain more profitable opportunities? |
| V4.4x41 | V4.4 entry filters with V4.1 fixed exits | Do more selective entries benefit from allowing winners to run? |
| V4.5x41 | V4.5 entry filters with V4.1 fixed exits | How much of V4.5's outcome depends on trailing exits? |
| V4.5x41-R085 | Changes only V4.5x41's RVOL threshold from 0.70 to 0.85 | Does a slightly stricter relative-volume threshold hold up in forward testing? |

The directional-pressure metric in V4.4 is an OHLCV-based proxy, not actual signed order flow. The hybrid strategies deliberately remove trailing profit protection while retaining fixed stop-loss and target rules. This isolates the effect of exit behavior from the effect of entry selection.

### Position sizing and risk controls

Most versions start with one contract and a $200 core-entry cost cap. The baseline uses a $100 daily loss trigger and a planned session-end liquidation before the market closes. These are decision triggers, not guarantees of a specific execution price or maximum realized loss.

V4.3D sizes the initial position according to available capital, modeled stop risk, and displayed quote depth. This can reduce the quantity to one or prevent an entry altogether. I subsequently designed V4.3E.2 to preserve C's core opportunity rather than make initial entry dependent on buying multiple contracts. E.2 begins with one core contract, considers adding exposure only after confirmed profits and momentum, and checks allocation, quote quality, liquidity, and modeled stress risk. Each add-on has its own cost basis and protection; a core exit can also close the remaining lots. E.2 uses a larger simulated starting balance of $5,000 to test scaling while retaining the fixed $100 daily loss trigger.

I also implemented state persistence, duplicate-instance locks, quote validation, recovery from transient data failures, and, in the multi-contract variants, depth-aware execution checks and persisted pending exits. Invalid or unavailable prices cannot be treated as successful simulated fills.

## Recording and replaying decisions

The recorder collects completed five-minute IEX candles, option chains, Greeks, and timestamped bid/ask quotes. It samples open positions approximately every five seconds, compared with roughly one-minute position checks in the strategies. I retain the quote timestamp and the time the response became available so that a replay can only use information actually available at its decision time.

One recorded QQQ position illustrates why sampling matters. At 1:36:23 PM, a bid crossed a 50% profit target; five seconds later the bid was below it. Only one of 780 recorded observations crossed that threshold, and the strategy's slower polling did not establish that it had seen the price. I did not invent a retrospective fill or credit that target to the ledger.

I also investigated a quote-rejection discrepancy. Six of 58 recorder observations in one sampled window had timestamps 12–91 milliseconds ahead of their recorded receipt times. A strict nonnegative-age check would reject them. Because the bot and recorder queried separately and rejected quote details were not retained, I could not establish the exact cause of every rejection. This motivated a proposed improvement: log rejection reasons and briefly retry near-future timestamps rather than relax the freshness and executable-size requirements.

## Historical experiments

### Entry and exit reconstruction — December 14–28, 2026

An initial comparison reconstructed 22 historical trade opportunities with a common simulated starting balance of $1,353.70. The replay used available recorded exits from several earlier versions, including modeled fees.

| Strategy | Trades | Net P/L | Win rate | Maximum realized drawdown |
| --- | ---: | ---: | ---: | ---: |
| V4.3C | 22 | +$302.40 | 54.55% | $192.50 |
| V4.4 | 8 | +$260.60 | 75.00% | $50.30 |
| V4.5 | 12 | +$531.40 | 75.00% | $67.50 |

V4.5 led this reconstruction in net profit, while V4.4 had the smallest realized drawdown. In the much smaller subset of three trades with actual V4.3C recorded paper exits, however, the reconstructed V4.4 filter led instead (+$8.70 versus −$19.90 for C and −$42.60 for V4.5). That difference reinforced the need to separate historical reconstructions from independently recorded forward performance.

### Isolating entry filters — December 14–29, 2026

I tested 121 combinations of relative-volume and candle-strength thresholds using 21 recorded V4.1 paper-trade opportunities and a common $1,000 simulated baseline. I held the recorded option entry and exit fills fixed so this analysis isolates which trades each entry filter would retain.

| Entry rule tested | Trades retained | Winners | Net P/L | Profit factor |
| --- | ---: | ---: | ---: | ---: |
| V4.1 baseline | 21 | 9 | +$309.70 | 1.54 |
| V4.4 / V4.4x41 | 8 | 5 | +$318.60 | 3.23 |
| V4.5 / V4.5x41 | 15 | 9 | +$637.50 | 3.65 |
| V4.5x41-R085 | 14 | 9 | +$679.80 | 4.42 |

These are **fixed-entry, fixed-exit counterfactual results**, not the actual returns of every bot. The experiment does not generate new trades that might become available after a different exit or rebuild each strategy's daily risk path. In this mixed-feed replay, R085 removed one additional losing opportunity worth $42.30 without removing a recorded winner.

I lacked IEX candles for six sessions and supplemented those dates with historical Robinhood bars. As a sensitivity check, I repeated the test with Robinhood bars throughout. The original V4.5 filter still retained 15 trades, but only eight were winners, and its reconstructed P/L fell to +$483.50; R085 returned +$582.10. The results demonstrate that data-source differences can materially alter the same rule's measured performance.

The threshold was selected from the same small sample used to evaluate it. With 121 candidate combinations and only 21 opportunities, the historical ranking is susceptible to overfitting. I therefore retained the original variants and launched R085 independently rather than replacing the baseline.

## Forward paper testing and design lessons

On December 29, the original and filtered bots demonstrated two contrasting exit scenarios. The fixed-exit baseline held a SPY put through a pullback while protected variants exited early; remaining in SPY also prevented the baseline from taking a subsequent losing QQQ entry. On a later QQQ put, adaptive protection preserved substantially more of an earlier gain: C, D, and V4.5 each earned $35.70, compared with $7.70 under V4.2.1's fixed profit floor. Neither exit design is universally superior.

The same QQQ trade highlighted the challenge of scaling. E.2's core contract made $35.70, but its later add-on lost $11.30, reducing position profit to $24.40. I made individual lots visible in the dashboard to avoid hiding that difference inside an overall winning trade.

### December 30, 2026 — session snapshot

By the latest reported intraday review, all ten strategies had closed their positions and posted positive realized P/L for the session. The market session was still ongoing at the time of the snapshot.

| Bot | Realized daily P/L | Daily return | Closed trades |
| --- | ---: | ---: | ---: |
| V4.3E.2 | +$150.40 | +3.03% | 1 |
| V4.4x41 | +$97.70 | +7.22% | 1 |
| V4.5x41-R085 | +$87.70 | +6.48% | 1 |
| V4.5 | +$23.40 | +1.72% | 2 |
| V4.1 | +$22.40 | +1.71% | 2 |
| V4.2.1 | +$22.40 | +1.82% | 2 |
| V4.3D | +$22.40 | +1.78% | 2 |
| V4.5x41 | +$22.40 | +1.65% | 2 |
| V4.3C | +$21.40 | +1.61% | 2 |
| V4.4 | +$21.40 | +1.59% | 2 |

E.2 earned the most simulated dollars after successfully adding a second contract, while V4.4x41 achieved the highest percentage return. R085 earned $87.70 on its first recorded trade and was ahead of its original counterpart by $65.30 at this snapshot. Seven strategies had given back some earlier profits on a later losing QQQ put.

The ten independent ledgers show a combined simulated P/L of +$491.60 across 17 closed strategy-level trades. This is not the performance of one diversified account: the bots have different starting capital and often take correlated or identical positions. One session and one R085 trade cannot establish a durable advantage.

## Dashboard and deployment readiness

The local HTML and JavaScript dashboard reads the strategy ledgers and logs, displays realized and unrealized P/L, and compares win rate, profit factor, drawdown, peak favorable and adverse price movement, and profit giveback. Expandable lot-level records identify which contracts actually contributed to scaling results. Timestamped daily reports support comparisons over common operating windows, including V4.5x41 against R085 only after both were running.

I separately explored official Robinhood connectivity and built an offline execution prototype with a SQLite journal. Fourteen offline tests passed, covering simulated full and partial fills, order and exit rejections, duplicate prevention, stop and target handling, a shared $200 experimental capital cap, insufficient buying power, and overselling. I also tested recovery scenarios using mocked broker events, including lost acknowledgements and restarts.

**Live deployment remains unverified and disabled.** Offline tests and a read-only connection do not demonstrate reliable production order execution, recovery, or guaranteed fills. The portfolio documents a paper-trading research platform, not an operational real-money trading system.

## What I am testing next

My immediate objective is to collect a larger forward-paper sample while keeping the ten strategies unchanged, compare common-session results after fees, and measure both drawdown and profit retention. I am particularly interested in whether R085's historical filtering advantage survives unseen market sessions, whether patient exits improve risk-adjusted outcomes, and whether E.2's add-ons contribute net profit across multiple market regimes. Improving rejected-quote diagnostics and testing execution recovery remain engineering priorities.

The central lesson is that a seemingly successful trading rule is only as credible as the data, sampling, execution assumptions, and experimental controls used to evaluate it.
