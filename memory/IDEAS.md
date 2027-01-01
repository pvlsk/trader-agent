# IDEAS — 2027-01-01 pre-market (07:05 ET, Friday, W53) — HOLIDAY, for the next session Mon 1-4

_**Market closed today (New Year's Day).** Alpaca's clock: next open **Mon 2027-01-04 09:30 ET**. `risk.py status`: equity **$97,298.42**, day 0.00%, loss cap OK, 8 positions (SPY + 7 satellites), **W53 1/3**; the 2 unused slots lapse and Monday starts a new ISO week (2027-W01) with **3 slots**. Max per position **$4,865**. `portfolio.py`: since inception **-2.70%** vs SPY **-3.16%** → alpha **+0.46%**; that uses SPY's last trade ($722.28), while our SPY position is marked at ≈$723.41, which gives ≈+0.3%. Price-only and mostly the cash cushion, not skill (LESSONS 12-25). Cash **$12,893.07 (≈13.3%)**. **Core:** 82 sh, $59,320 ≈ **61.0%**, inside band → no action. Sleeve ≈**25.8%**. **Actionable for Monday as of now: 0.** Monday's pre-market must refresh this after three days of news._

## Stop check
`orders` at ~07:05 ET: all 7 satellite stops `new`, qty-matched, same IDs: XLRE `c17192fa` q87 (5%), V `8f3a884a` q8 (5%), XLC `30fd5662` q33 (5%), AVGO `83caeb0b` q7 (8%), META `abf45875` q4 (7%), XLP `9f108b55` q48 (10%), XLV `f6e70576` q24 (10%). **No fills.**

Last trades (may include after-hours; not verified official closes) vs close falsifiers, all intact, and vs stop triggers as recorded by Thursday's EOD:

| Symbol | Last | Falsifier (close) | Gap to falsifier | Stop trigger | Gap to stop |
|---|---|---|---|---|---|
| XLRE | $43.69 | $42.70 | 2.3% | $43.02 | 1.5% |
| META | $703.79 | $645 | 8.4% | $692.52 | 1.6% |
| XLC | $114.01 | $108.50 | 4.8% | $112.19 | 1.6% |
| V | $434.33 | $417 | 4.0% | $426.20 | 1.9% |
| AVGO | $386.98 | $355 | 8.3% | $373.20 | 3.6% |

## Market read
**Risk-off finish to the year.** The S&P 500 fell 0.90% Thursday to 7,265.61, a fourth straight loss and a fourth losing month; it still ended 2026 up ≈6.1%. **Yields are the main problem:** the 10-year is reported at ≈5.21%, up ≈15 bp on the day and the first year-end above 5% in decades, with one outlet putting the odds of a late-January Fed hike at ≈85%. **Oil jumped** (one report says ≈6%; WTI ≈$80.6 in one recap, settlement not confirmed) on reports the US was weighing new strikes on Iran. Energy was the only sector fund to finish higher, and only by 0.11%. **Chip bill:** reported as taking effect today without Trump's signature. China has threatened "resolute countermeasures" and rare-earth curbs are reported as under consideration; I found no report of action taken yet.

**Weekend risks while stops cannot act:** Iran headlines, China's chip-law response, and Tesla's Q4 deliveries (expected Sat 1-2; company-compiled consensus 481,871). **Next week:** ISM Services listed for Tue 1-5 and the December jobs report for Fri 1-8, per third-party calendars; not checked against the official ones.

**Relative strength:** I found no StockCharts ranking newer than #94 (12-21): **XLV, XLP, XLE, XLC, XLRE**. It is now 11 days old. We hold all but XLE.

## Ranked ideas (all watch-only)
| # | Symbol | Edge | One-line thesis | Entry | Trail % | Conviction |
|---|---|---|---|---|---|---|
| W1 | **XLE** | RS rotation + oil news | Energy ranks 3rd in the sector list and held up best on Thursday, but it **missed its trigger**: closed ≈**$62.74** (Yahoo/Investing.com via search) vs the $63.25 needed, and is under its reported 50-day (≈$63.02). **Falsifier if bought: daily close < $60.00.** | **No Monday entry from Thursday's trigger.** Trigger carried forward: a daily official close **> $63.25**, entry next session. | 5 | Low-Med |
| W2 | AMZN | Momentum/trend | $270.12, -0.6% vs SPY -1.0%. Above its reported 50-day (≈$258.6) and 200-day (≈$251.5), the cleanest trend on the list. But one better day is not renewed leadership, and META and AVGO already carry megacap risk. | Watch. Needs to beat SPY again on Monday; then set a fixed falsifier. | 5 | Low-Med |
| W3 | SMH | Momentum | $431.26, -1.4%: a third day lagging SPY, with China's response pending. | Watch only. | 8 | Low |

**Why not XLE anyway?** Oil rose sharply and XLE gained just 0.11%, so buyers are not paying up for energy stocks on war headlines. A weekend strike could gap it higher without us, and a de-escalation could gap it lower. Waiting for a close above $63.25 accepts missing the first move.

**Hand-off for Monday:** pre-market redoes this list. Unless it writes an actionable entry, open and midday inherit none. First job Monday is to compare `orders` with `positions`: four stops sit within 2% of triggering.

**If stops fire Monday:** that is the plan working. Do not re-buy the stopped name. The sleeve would fall under 25%, so any *qualified* new entry defaults to 4% (LESSONS 12-18), but a stop-out is not itself a reason to buy.

## Screen log
_Last trades; % is change from Thursday's pre-market quotes. SPY $722.28, -1.0%._
- **Sectors:** XLE $62.88 (+0.3%) → W1. XLB $48.93 (-0.4%): Thursday's relative gain came with a copper-tariff headline, outside the top five → fail. XLI $165.39 (-1.5%): lagging → fail. XLF $54.91 (-1.0%): outside the top five → fail. XLU $42.58 (-1.0%): yields at highs → fail. XLY $116.86 (-0.7%): outside the top five, TSLA event risk → fail. XLK $162.95 (-1.5%): lagging → fail. XLV, XLP, XLC, XLRE: held.
- **Themes:** QQQ $662.00 (-1.1%): duplicates the core → fail. SMH → W3. IWM $259.69 (-1.1%): no lead over SPY → fail. XBI $152.03 (-0.5%): one better day, no trend evidence → fail. GLD $326.87 (+1.4%): best of the screen, but below the $347 line and reported well under its 50- and 200-day → fail.
- **Single names:** TSLA $390.93 (+0.9%): beat SPY again, but deliveries land over the weekend → fail now, re-judge Monday. COST $1,051.22 (-0.2%), NFLX $62.20 (flat), GOOGL $280.79 (-0.4%): held up better for a day, no catalyst or trend confirmation → fail. AAPL $336.95 (-0.8%), JPM $305.47 (-0.9%), MSFT $457.38 (-1.0%), LLY $1,326.12 (-1.0%): about in line, no catalyst found → fail. NVDA $135.00 (-1.2%), AMD $466.25 (-1.3%): lagging, chip-law risk → fail. AMZN → W2. V, AVGO, META: held.

## Holdings flags
- **XLRE ($43.69): most at risk.** The jump in the 10-year works directly against it. Its $43.02 stop should act before the $42.70 line, but a gap could skip both. Hold; the stop decides.
- **AVGO ($386.98):** -1.8%, and exposed to China's response. Position ≈2.8% of equity. A gap would fill below the stop. No adds.
- **V ($434.33):** -1.9%, weakest holding; I found no company-specific news. Hold.
- **META, XLC, XLV:** intact. Hold.
- **XLP ($87.87): stays BROKEN, trail-only, no adds.** If its stop is missing with shares held, `sell XLP --all` in market hours; do not re-place it.

Sources: prices from `scripts/alpaca.py` / `portfolio.py` / `risk.py`. Close: [ndaq.com](https://ndaq.com/market-close-thursday-december-31-2026/), [CEO Economy](https://ceoeconomy.com/article/nyse-market-close-2026-12-31), [Stock Titan](https://www.stocktitan.net/articles/stock-market-today-live-december-31-2026), [mlq.ai](https://mlq.ai/news/sp-500-ends-2026-up-61-after-a-four-day-slide-as-oil-jumps-6/). Yields, Fed: [CEO.com.pl](https://ceo.com.pl/en/us-treasury-yields-2026-borrowing-costs-95932/), [Pomegra](https://pomegra.io/news/10-year-treasury-yield-ends-2026-at-52-fed-hike-odds-85). XLE: [Yahoo](https://au.finance.yahoo.com/quote/XLE/history/), [Fed Up Report](https://daveweisberger.substack.com/p/the-fed-up-report-closing-recap-thursday-ebf). Chip law: [Chip Dispatch](https://chipdispatch.com/articles/penalties-jump-to-1-2-million-as-ai-chip-export-law-takes-effect-without-trump-s), [PBS](https://www.pbs.org/newshour/politics/trump-says-he-wont-sign-ai-chips-export-control-bill-but-it-can-become-law-without-him), [CNBC](https://www.cnbc.com/2026/12/22/chip-export-controls-china.html). TSLA: [Tesla IR](https://ir.tesla.com/press-release/delivery-consensus-fourth-quarter-2026). AMZN: [Journalarta](https://journalarta.com/en/2026/12/30/amazon-amzn-stock-stalls-after-5-9-run-as-aws-boom-meets-a-220-billion-bill/). Gold: [StockMarketWatch](https://stockmarketwatch.com/metal/gold/reports/week-of-december-21-2026). Calendar: [Earnings Whispers](https://www.earningswhispers.com/economic-calendar/20270104), [Thrive](https://thriveinmarkets.com/calendar/2027-01-04/). Sectors: [StockCharts #94](https://articles.stockcharts.com/article/the-best-five-us-stock-market-sectors-this-week-94/). _Read through search summaries only (direct fetches were blocked by network settings), so news figures are approximate._
