# IDEAS — 2026-12-31 pre-market (07:06 ET, Thursday, W53)

_Market closed at run time; opens **09:30 ET**, closes 16:00 per Alpaca's clock. **CLOSED Fri 1-1; next session Mon 1-4.** `risk.py status`: equity **$97,779.25**, day **-0.27%** (pre-market marks), loss cap OK, 8 positions (SPY + 7 satellites), **W53 1/3 → 2 slots**, max per position **$4,889**. `portfolio.py`: since inception **-2.22%** vs SPY **-2.17%** → alpha **-0.05%**, i.e. level with SPY. Cash **$12,893.07 (≈13.2%)**. **Core:** 82 sh, $59,632 ≈ **61.0%**, inside band → no action. Sleeve ≈**25.8%**. **Actionable today: 0. Doing nothing is the plan.**_

## Stop check
`orders` at ~07:06 ET: all 7 satellite stops `new`, qty-matched, same IDs: XLRE `c17192fa` q87 (5%), V `8f3a884a` q8 (5%), XLC `30fd5662` q33 (5%), AVGO `83caeb0b` q7 (8%), META `abf45875` q4 (7%), XLP `9f108b55` q48 (10%), XLV `f6e70576` q24 (10%). No fills.
**Last trades vs close falsifiers** (≈ Wednesday's close, not verified as official closes): XLRE $44.29 vs $42.70, V $442.78 vs $417, XLC $114.52 vs $108.5, AVGO $394.08 vs $355, META $704.63 vs $645. All intact.

## Market read
**Weak tape into a long weekend.** The S&P 500 fell 0.84% Wednesday to 7,331.44, a third straight loss, with all 11 sectors down, materials weakest and health care most resilient. It is ≈6.2% below its 10-6 record. The Fed's December minutes were hawkish: almost all officials see rates likely needing to rise again, and markets price an ≈85% chance of a January hike. Reports put the 10-year yield at 5.06% to 5.14%. Futures are reported slightly lower to mixed (S&P about -0.1% in one report). **Oil has reversed up** after settling ≈3% lower Wednesday: WTI is reported up between ≈2.5% and 4%, ≈$78–80, on Houthi strikes on Saudi Arabia and Hormuz incidents. **Chip bill:** Trump says he won't sign it but will let it become law, reported as effective **Fri 1-1**, while we are closed. Bloomberg reports China is likely to go slow on retaliation; rare-earth curbs are reported as under consideration.

**Relative strength:** I found no StockCharts ranking newer than #94 (12-21): **XLV, XLP, XLE, XLC, XLRE**. That list is now 10 days old. We hold all but XLE.

## Ranked ideas (all watch-only)
| # | Symbol | Edge | One-line thesis | Entry | Trail % | Conviction |
|---|---|---|---|---|---|---|
| W1 | **XLE** | RS rotation + oil news | Energy ranks 3rd in the sector list and crude is rebounding, but XLE closed at **$62.67**, back under the $63 breakout line and its reported 50-day (≈$63.23, as of about 12-29). **Falsifier if bought: daily close < $60.00.** | **Not today.** Trigger: today's official close **> $63.25** → Monday's pre-market drafts an entry for Mon 1-4. | 5 | Low-Med |
| W2 | AMZN | Momentum/trend | $271.70, -0.8% Wednesday, in line with SPY. Above its last reported 50-day (~$257), but its lead over SPY has stopped. | Watch. Needs to beat SPY again. | 5 | Low |
| W3 | SMH | Momentum | $437.55, -1.4%: a second day lagging SPY. | Watch. Re-judge after 1-1. | 8 | Low |

**Why not XLE today, when oil is up?** Yesterday's entry required XLE to hold $63 and lead SPY. It did neither, and the offer expired. Buying today would mean chasing an overnight war headline that can reverse as fast as Wednesday's 3% drop, just before a three-day closure when the stop cannot act. A close above $63.25 would show buyers held it, at the cost of possibly paying more on Monday. If energy gaps up and runs without us, that is the accepted cost.

**Hand-off to open and midday: no entries, no core action owed (61.0%, inside band). Verify the 7 stops and hold. Do not improvise an entry.** The 2 unused W53 slots lapse; Monday starts a new week with 3.

**EOD / W53 review:** the Friday trigger falls on a holiday, so today is the last session it can grade. EOD should record XLE's price against $63.25; Monday's pre-market confirms the official close.

## Screen log
_Last trades; % is change from yesterday's pre-market quotes. SPY ≈$729.65, ≈-0.9%._
- **Sectors:** XLE $62.67 (-0.7%) → W1. XLB $49.15 (-1.7%): weakest sector → fail. XLI $167.91 (-0.7%): outside the top five, last reported below its 200-day → fail. XLF $55.49 (-0.8%): outside the top five, stopped out 12-14 → fail. XLU $43.02 (-1.4%): lagging, yields high → fail. XLY $117.74 (-0.6%): outside the top five, no trend evidence → fail. XLK $165.35 (-0.6%): reported as this quarter's one losing sector → fail. XLV, XLP, XLC, XLRE: held.
- **Themes:** QQQ $669.61 (-0.7%): duplicates the core, no trend → fail. SMH → W3. IWM $262.52 (-1.5%), XBI $152.75 (-1.3%): lagging → fail. GLD $322.21 (-0.6%): below the $347 line → fail.
- **Single names:** TSLA $387.39 (+0.9%): beat SPY, but Q4 deliveries are expected around 1-2, a binary event over the closure → fail. MSFT $462.17 (+0.1%): beat SPY for one day, no trend confirmation → fail. COST $1,053.77 (-0.3%): beat SPY, no catalyst found → fail. LLY $1,339.76 (-0.8%): in line, no catalyst found → fail. JPM $308.21 (-1.0%): below its last reported 50- and 200-day → fail. AAPL $339.75 (-1.1%), GOOGL $281.78 (-1.3%), NFLX $62.22 (-1.3%): lagging → fail. NVDA $136.60 (-2.4%), AMD $472.56 (-0.8%): exposed to the chip bill → fail. AMZN → W2. V, AVGO, META: held.

## Holdings flags
- **XLRE ($44.29, ≈-2.1% vs entry):** nearest its falsifier (≈3.7% above $42.70) and most exposed to rising yields. Hold; the 5% stop decides, and should fire before the line.
- **AVGO ($394.08):** the bill is due to take effect during the closure, so Monday gap risk is real and a trailing stop would fill at the gap price. Position is ≈2.8% of equity. No adds; if stopped, no re-entry.
- **META ($704.63):** down with big tech; I found no company-specific news for Wednesday. ≈9.2% above $645. Hold.
- **V, XLC, XLV:** intact. Hold.
- **XLP ($88.13): stays BROKEN, trail-only, no adds.** If its stop is missing with shares held, `sell XLP --all` in market hours; do not re-place it.

Sources: prices from `scripts/alpaca.py` / `portfolio.py` / `risk.py`. Wednesday's close: [BNN Bloomberg](https://www.bnnbloomberg.ca/investing/investor-outlook/2026/12/30/wall-streets-losses-mount-in-final-stretch-of-2026-as-us-stocks-fall-for-third-straight-day/), [US News/AP](https://www.usnews.com/news/business/articles/2026-12-30/how-major-us-stock-indexes-fared-wednesday-12-30-2026), [CEO Economy](https://ceoeconomy.com/article/nyse-market-close-2026-12-30). Fed, futures: [Benzinga](https://www.benzinga.com/markets/equities/26/12/64523881/stock-market-today-dow-jones-sp-500-futures-fall-after-fed-minutes-hint-at-further-rate-hikes-fcx-net-cai-in-focus), [Liberty One](https://libertyonenews.com/stock-futures-slip-as-fed-minutes-point-to-another-rate-increase/). Oil: [Business Recorder](https://www.brecorder.com/news/40456135/oil-prices-rise-more-than-2-after-fresh-houthi-strikes-on-riyadh), [FXStreet](https://fxstreet.com/news/8000-wti-oil-rallies-on-higher-geopolitical-risks-escalating-hormuz-incidents-202612310935), [Arbiterz](https://arbiterz.com/oil-prices-today-wti-climbs-to-79-71-brent-rises-to-87-72). XLE: [Yahoo](https://finance.yahoo.com/quote/XLE/), [Cestrian](https://www.cestriancapitalresearch.com/cestrian-daily-market-review-wednesday-30-december-2026/). Chip bill: [CBS](https://cbsnews.com/news/export-controls-modernization-act-ai-chips-china), [CNBC](https://www.cnbc.com/2026/12/27/trump-chip-export-control-bill.html), [Bloomberg](https://bloomberg.com/news/newsletters/2026-12-30/china-chip-retaliation-may-turn-on-trump-evening-briefing-americas). Sectors: [StockCharts #94](https://articles.stockcharts.com/article/the-best-five-us-stock-market-sectors-this-week-94/) (from earlier runs). _Articles were read through search summaries only (one direct fetch was blocked by network settings), so news figures are approximate._
