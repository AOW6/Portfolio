---
layout: project
title: "Options Paper-Trading Lab"
description: "I built a recorder and dashboard for ten Python strategies to test how sampling frequency, entry filters, and exit rules change simulated trades."
technologies:
  - Python
  - SQLite
  - JavaScript
featured: true
permalink: /projects/options-paper-trading-lab/
image: "/assets/images/options-paper-lab.svg"
imagealt: "Minute-by-minute ranges of simulated QQQ put returns. Only one of 780 observations crossed the 50 percent target."
---

*I calculated each range from the bids my recorder captured while a simulated position was open. The first and last minutes cover only part of the minute.*

## Can a bot act on a price it never saw?

At 1:36:23 PM, my recorder saw a bid that would have put a QQQ option above a 50% profit target. Five seconds later, the bid had fallen below the target. The strategy I was studying checked prices roughly once a minute.

That gap gave me a way to test the limits of my backtest. I could show that the price crossed the threshold. I couldn't show that the strategy would have seen it or sold at that price. I kept the observation out of the trade ledger.

## Building a controlled comparison

I started with a Python simulator that watches SPY and QQQ. It looks for a break of the first 15 minutes' price range and checks the direction against volume-weighted average price. Each decision uses completed five-minute candles. The simulator buys at the recorded ask and values an open contract at the bid, including a simulated fee on each side.

I developed ten versions, each with a separate process, state file, trade ledger, and log. I scheduled them with macOS LaunchAgents so I could run variants side by side without one strategy changing another's balance or positions.

| Experiment | What I changed | What I measured |
| --- | --- | --- |
| V4.1 and V4.2.1 | Fixed exits versus a profit-protection floor | How much of an earlier gain remained at exit |
| V4.3C, D, and E.2 | Trailing exits, capital-based sizing, and adding contracts | Drawdown and the contribution of each additional contract |
| V4.4 and V4.5 | Relative volume, candle strength, and directional pressure | Winning and losing entries each filter removed |
| V4.4x41 and V4.5x41 | Paired each entry filter with V4.1's fixed exits | How exit timing affected the next available entry |
| V4.5x41-R085 | Raised only the relative-volume cutoff from 0.70 to 0.85 | Whether a stricter cutoff holds up on new observations |

## Recording and replaying decisions

My recorder collects five-minute IEX candles, option chains, Greeks, and timestamped quotes. For open positions it requests a quote every five seconds. I keep both the quote timestamp and the time the response became available. During replay, a quote can only inform a decision after the response arrived.

I check quote age, bid and ask sizes, and whether the spread is valid. If a price is missing, I leave the outcome unresolved. That distinction matters when a trade approaches a stop or target between observations.

I also built a separate execution prototype with a SQLite journal. I used mocked broker events to test duplicate requests, rejected orders, lost acknowledgements, and restarts. I kept live order submission disabled throughout the project.

## What the experiments showed

On one trade, the original contract earned **$35.70** in simulation. The second contract entered later and lost **$11.30**, leaving **$24.40** for the position. A single win in the dashboard would have hidden the cost of adding that contract. I made the underlying fills expandable so I could inspect each one.

I then tested 121 combinations of relative volume and candle strength against 21 recorded paper trades. To isolate entry decisions, I kept the original fills and exits fixed. That experiment answers which recorded trades a filter would keep. It cannot reconstruct new opportunities that might appear after skipping a trade.

I lacked IEX candles for six sessions, so I used Robinhood historical bars for those dates and repeated the entire test with Robinhood bars. With the original thresholds, the two runs kept the same number of trades but disagreed on which ones to keep.

| Candle data | Trades retained | Profitable trades |
| --- | ---: | ---: |
| IEX where available, Robinhood for missing sessions | 15 | 9 |
| Robinhood throughout | 15 | 8 |

Raising the relative-volume cutoff to 0.85 removed one additional loss in the mixed-feed test. With only 21 trades and 121 combinations, a single outcome could change the ranking. I kept the original bot running and launched the alternative with a fresh ledger for forward testing.

## Monitoring the system

I built a local HTML and JavaScript dashboard that reads the ledgers and logs, separates realized and unrealized results, and tracks win rate, profit factor, and drawdown. It measures the best and worst observed movement during each position and how much profit was given back before exit. Daily reports and timestamped snapshots preserve what I knew at each review.

The comparison I watch most closely is the original V4.5x41 against R085. I restrict it to entries after both versions were running, so the newer bot gets no credit for historical trades it never made.
