# IDEAS — 2026-12-30 pre-market (07:05 ET, Wednesday, W53)

_Market closed at run time; opens **09:30 ET**, closes 16:00. **CLOSED Fri 1-1.** `risk.py status`: equity **$98,976.62**, day **+0.08%** (pre-market marks), loss cap OK, 8 positions (SPY + 7 satellites), **W53 1/3 → 2 slots**, max per position **$4,949**. `portfolio.py`: since inception **-1.02%** vs SPY **-1.31%** → alpha shows **+0.29%**; at the ≈$737.4 our own SPY shares are marked at, SPY is ≈-1.14% and alpha ≈**+0.12%**, i.e. level with SPY. Cash **$12,893.07 (≈13.0%)**. **Core:** 82 sh, $60,463 ≈ **61.1%**, inside band → no action. Sleeve ≈**25.9%**. **Actionable today: 1, conditional (XLE).**_

## Stop check
`orders` at ~07:06 ET: all 7 satellite stops `new`, qty-matched, same IDs: XLRE `c17192fa` q87 (5%), V `8f3a884a` q8 (5%), XLC `30fd5662` q33 (5%), AVGO `83caeb0b` q7 (8%), META `abf45875` q4 (7%), XLP `9f108b55` q48 (10%), XLV `f6e70576` q24 (10%). No fills.
**Last trades vs close falsifiers** (≈ Tuesday's close, not verified as official closes): XLRE $44.88 vs $42.70, V $446.91 vs $417, XLC $115.99 vs $108.5, AVGO $397.70 vs $355, META $722.10 vs $645. All intact.

## Market read
**Roughly flat open expected; the event is the Fed's December minutes at 14:00 ET.** Tuesday the S&P 500 fell 0.34% to 7,393.40, a second straight loss, and the Nasdaq fell 0.61%, with chips weakest. Futures reports this morning range from about -0.1% to +0.2%. The **10-year yield is ≈5.07–5.10%**, and markets are reported to price an ≈84–85% chance of a January hike. **Oil is falling:** WTI is ≈$78 (about -1% today, after -1.8% Tuesday) because the API estimated an 8.5M-barrel US crude build. That is outweighing Houthi strikes on Saudi energy sites and an evacuation warning to seven Saudi Red Sea ports. The official EIA report is due today. **Chip bill:** Trump has said he won't veto it; I found neither a signing nor a specific Chinese countermeasure.

**Relative strength:** no StockCharts ranking newer than #94 (12-21): **XLV, XLP, XLE, XLC, XLRE**. We hold all but XLE. Tuesday, energy was the best of 11 sectors, and only 3 rose. I found no full current 1–3 month table; LPL had energy behind the S&P over one month to 12-18, before most of this rebound.

## Ranked ideas
| # | Symbol | Edge | One-line thesis | Entry | Trail % | Conviction |
|---|---|---|---|---|---|---|
| **1** | **XLE** | RS rotation | Energy ranks 3rd in the sector RS list, has beaten SPY two sessions running, and closed at **$63.11** Tuesday, meeting our written "close > $63" trigger. **Falsifier: daily close < $60.00** (just under the reported ≈$60.40 200-day). | **Conditional, see below.** `buy XLE --pct 4 --trail-percent 5` | 5 | Low-Med |
| W2 | AMZN | Momentum/trend | $274.01: flat Mon and Tue while SPY fell both days, above its reported 50-day (~$257, last week). | Watch. Holding flat isn't an uptrend signal. Re-judge Thu, after the minutes. | 5 | Low |
| W3 | SMH | Momentum | $443.97, -1.7% Tuesday: Monday's strength reversed. | Watch. No entry before the bill's 1-1 date; we already hold AVGO. | 8 | Low |

### XLE entry conditions (ALL must hold)
1. **Time: after the EIA crude report (normally 10:30 ET), so midday executes, not the open shift.** The open shift is expected to fire pre-bell at 08:33 anyway; if it does run in market hours, still leave this to midday.
2. **XLE between $63.00 and $64.20.** Below $63 the breakout has failed; above $64.20 is a chase.
3. **SPY ≥ $728.70** (-1% from $736.11).
4. **XLE's % change vs $63.11 is better than SPY's vs $736.11.**

If all hold: dry-run, then buy, then record the thesis and falsifier in STATE.md. If any fails, journal which one and do not re-base. The offer expires at today's close.
- **Size and risk:** 4% (dry-run this morning: 62 sh, ≈$3,912, risk PASS). A 5% trail risks ≈0.2% of equity, barring a gap. The initial stop is ≈$59.85 at a $63.00 fill and ≈$61.00 at $64.20, so it sits at or above the $60 line except by cents at the low end (LESSONS 11-20). The live stop is the real exit.
- **Case against:** Tuesday's close beat the trigger by only $0.11. XLE rose *while crude fell*, and crude is down again. It is still slightly below its last reported 50-day (≈$63.42 on 12-24), so this is a sector-rotation trade, not a confirmed momentum one. It is already up ≈11% from $56.94 on 12-16. The minutes land after a midday entry. That is why the entry needs XLE to hold $63 after the oil data.

**Why take it at all:** the trigger was written in advance and fired on an official close, so it should be acted on or fail a stated condition, not be argued away. It also adds a sector we don't hold.

**Core:** above the 59.5% top-up line and inside the band, so nothing is owed. **Do not improvise any other entry.**

## Screen log
_Last trades; % is change from yesterday's pre-market quotes. SPY ≈-0.34%._
- **Sectors:** XLE $63.10 (+1.3%) → #1. XLB $49.98 (+0.2%): outside the top five, 50-day sources conflict → fail. XLI $169.13 (-0.3%): outside the top five, last reported below its 200-day → fail. XLF $55.95 (-0.1%): outside the top five, stopped out 12-14 → fail. XLU $43.61 (-0.1%): reported as the best sector this quarter (+10.8%), but outside the 12-21 top five and yields are rising → fail; recheck when a new ranking appears. XLY $118.45 (-0.1%): outside the top five, no trend evidence → fail. XLK $166.29 (-0.6%): reported -14% this quarter → fail. XLV, XLP, XLC, XLRE: held.
- **Themes:** QQQ $674.23 (-0.7%): lagging, duplicates the core → fail. SMH → W3. IWM $266.41 (-0.4%): no lead over SPY → fail. XBI $154.75 (-0.4%): lagging → fail. GLD $324.25 (-1.5%): below the $347 line → fail.
- **Single names:** LLY $1,350.65 (+0.4%) and COST $1,056.73 (+0.4%): beat SPY, but I found no catalyst or trend confirmation → fail. JPM $311.17 (-0.1%): below its last reported 50- and 200-day → fail. AAPL $343.42 (-0.1%): no catalyst → fail. TSLA $384.03 (-0.3%): Q4 deliveries expected around 1-2, a binary event → fail. MSFT $461.80 (-0.4%), GOOGL $285.50 (-1.6%), NFLX $63.02 (-2.4%): lagging → fail. NVDA $140.03 (-1.1%), AMD $476.59 (-1.2%): lagging and exposed to the bill → fail. AMZN → W2. V, AVGO, META: held.

## Holdings flags
- **XLRE ($44.88, ≈-0.8% vs entry):** the most exposed holding to hawkish minutes with the 10-year near 5.1%. ≈5.1% above $42.70. Hold; the 5% stop decides.
- **AVGO ($397.70):** risk is a signing or a Chinese response. No adds; if stopped, no re-entry.
- **XLC, META:** both lagged Mon and Tue. ≈6.9% and ≈12.0% above their falsifiers. Hold.
- **V, XLV:** steady. Hold.
- **XLP ($89.22): stays BROKEN, trail-only, no adds.** If its stop is missing with shares held, `sell XLP --all` in market hours; do not re-place it.

Sources: prices from `scripts/alpaca.py` / `portfolio.py` / `risk.py`. XLE close: [SSGA](https://www.ssga.com/us/en/intermediary/etfs/state-street-energy-select-sector-spdr-etf-xle), [Yahoo](https://finance.yahoo.com/quote/XLE/), [Fed Up Report](https://daveweisberger.substack.com/p/the-fed-up-report-closing-recap-tuesday-c84). XLE averages: [Seeking Alpha](https://seekingalpha.com/symbol/XLE), [Defense World](https://www.defenseworld.net/2026/12/12/energy-select-sector-spdr-fund-nysearcaxle-stock-price-crosses-below-200-day-moving-average-heres-what-happened.html). Oil: [Invezz](https://invezz.com/news/2026/12/30/oil-price-today-brent-wti-fall-api-crude-stock-build/), [Business Recorder](https://www.brecorder.com/news/40455979/oil-prices-dip-despite-fresh-houthi-strikes-on-saudi-energy-facilities), [3News](https://3news.com/news/world/houthis-saudi-red-sea-ports-evacuate-jazan-tanker). Futures, yields, Fed: [KFGO/Reuters](https://kfgo.com/2026/12/30/wall-st-futures-subdued-as-ai-jitters-persist-fed-minutes-on-tap/), [Premarket Daily](https://premarketdaily.com/2026/12/30/benchmark-treasury-yield-above-5-sets-the-bar-for-stocks-before-fed-minutes/), [FinScans](https://finscans.com/news/2026/12/30/us-stock-futures-steady-as-10-year-yield-tops-507-ahead-of). Sectors: [StockCharts #94](https://articles.stockcharts.com/article/the-best-five-us-stock-market-sectors-this-week-94/), [LPL](https://www.lpl.com/research/blog/weekly-market-performance-december-18-2026.html), [24/7 Wall St.](https://247wallst.com/investing/2026/12/25/every-sp-500-sector-is-up-this-quarter-except-tech-and-its-dragging-the-whole-market-down/). Chip bill: [Digital Journal](https://www.digitaljournal.com/article/china-vows-to-retaliate-against-us-chip-export-controls/), [Yahoo](https://www.yahoo.com/news/politics/articles/china-threatens-retaliation-over-us-214215470.html). _Articles were read through search summaries only; direct fetches were blocked by network settings, so news figures are approximate._
