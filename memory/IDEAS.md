# IDEAS — 2026-12-04 pre-market (07:06 ET, Friday, W49 — weekly review day)

_Market opens 09:30 ET (regular session, close 16:00). Equity $99,284 (day -0.07% indicated), 5 positions, **W49 0/3 slots** (reset Monday W50). Cash $22,510 (~22.7%); max $4,964 per position. Loss cap ok. **Actionable satellites: 0. Actionable core: 0** (core ≈60.0%, at target)._

## Stop check
`orders` 07:06 ET: all 4 satellite stops live, `new`, qty-matched, same IDs (LLY `43903482` q3, XLP `9f108b55` q48, XLF `9d41c3f6` q71, XLV `f6e70576` q24). Positions match STATE. No late-session fills after the 12-03 EOD shift.

## Market read
I found no verified news dated 12-03 or 12-04. Searches returned Dec-2025 items and a 12-01-2026 Zacks recap: tech lifted the indexes, and Nov-2026 closed with Nasdaq -3.8%, S&P -3.1%, Dow -1.8%. So there's **no catalyst edge today**. The tape vs the 12-03 pre-market refs shows a **tech/semis rebound and soft defensives**: SMH **$470.36 (+3.4%** from $455.04), XLK $167.11 (+1.9%), QQQ $671.97 (+1.1%), AMD $493.14 (+7.7%, cause unverified), GLD $342.39 (+2.1%), XLI $172.30 (+0.8%); XLV $182.50 (-0.7%), XLP $91.67 (flat), XLF $56.59 (-1.1%), XLC $108.61 (-1.7%). SMH is now **~2.5% below** the $482 confirmation line, so the watch is warming up but still not valid. This is the second time in a week semis have bounced toward the line; the last attempt failed on day 3.

**Data conflict again (same pattern as 12-03):** `quote SPY` shows $739.22, but positions value SPY at ≈$735.5 (59,577/81). Yesterday the quote was the stale side, and pre-open marks lag/lead unpredictably. The open shift should check before reading anything into the day P&L. Since inception: **-0.72% vs SPY -0.89% → alpha +0.18%** (cash/defensive cushion, not skill).

## Ranked ideas
| # | Symbol | Edge | One-line thesis | Suggested entry | Trail % | Conviction |
|---|---|---|---|---|---|---|
| — | SPY (core) | Core rebalance | Core ≈60.0% ($59,577/$99,284) is at target and inside the 50–70% band. **No action.** | — | none | — |
| W1 | SMH | Momentum / RS rotation (**conditional watch, warming**) | Semis lead a rotation back into tech. Only valid on a **daily close >$482** (reclaims the mid-Nov high, turns 2-week RS vs SPY positive). Pre-market $470 is not a close, so **it can't trigger at today's open**. If **Friday's close is >$482**, it becomes the lead candidate for **Monday's open (W50, fresh 3 slots)**. Thesis-break ≈7% below entry, judged on a close, with the trail sized to that line (LESSONS 11-13/11-20). | Mon open, only after a Fri close >$482; skip any gap >+2% above that close | 7 | Low → Med if confirmed |
| — | Satellites | — | None qualify (screen below). | — | — | — |

**Best move:** do nothing at the open. Hold the cash and the 3 W49 slots, which expire unused tonight (that's fine, since slots aren't a mandate). The EOD/Friday review shift should record SMH's official close against $482 so Monday's pre-market can act on it.

## Screen log (LESSONS 10-23/10-30: symbols screened and why each failed)
- **Sectors:** XLK $167.11 (+1.9% rebound, but still a downtrend from the Oct highs; no RS confirmation → fail); XLI $172.30 (+0.8% over two days, no catalyst/RS series → fail); XLE $62.82 (-1.3%, no catalyst → fail); XLB $52.19 (+1.3%, single-day move, no trend data → fail); XLY $120.74 (-0.5%) / XLC $108.61 (-1.7%) / XLRE $43.91 (+0.3%) / XLU $44.64 (+0.3%): no RS leadership vs the 12-03 refs → fail. XLV/XLP/XLF already held → no adds.
- **Themes:** SMH (above, conditional); QQQ $671.97 (index-like, duplicates core → fail); IWM $276.73 (flat, no trend → fail); XBI $164.63 (flat; would be a 3rd healthcare exposure → fail); GLD $342.39 (+2.1%, two-day strength, but no catalyst or trend series → fail, worth a look Monday if it holds).
- **Single names:** AMD $493.14 (+7.7% with no verified catalyst, after a -13% day on 11-20; buying an unexplained gap breaks the "avoid blow-off gaps" rule → fail); NVDA $150.50 (still below the ~$152 line, lagging SMH → fail); AVGO $344.11 (+1.1%, no catalyst → fail); AAPL $346.83 / MSFT $467.13 / AMZN $258.72 / GOOGL $291.32 / META $627.40 / TSLA $425.34 / NFLX $59.72 / COST $1,095.37 / JPM $320.82 / V $430.31: no verified catalyst and no trend/RS data → fail (V: closed 11-19 on its stop; no re-entry without a fresh thesis); LLY held (thesis broken, no re-entry).

## Holdings flags
- **LLY $1,390.39 (-4.0% vs entry)**: thesis BROKEN (final). Exit is the ~$1,309 trail only. No averaging down, no re-entry.
- **XLV $182.50 (+10.7%)**: defensives softened as tech bounced. It's an extended winner on a 10% trail; tightening is blocked by the cancel/replace gap.
- **XLP $91.67 (+7.4%)**: flat. It breaks on a close below its 50-day. Watch the rotation-exit risk if tech leadership resumes.
- **XLF $56.59 (+1.9%)**: -1.1% pre-market; watch its 50-day on a close.

Sources: [Zacks — Stock Market News for Dec 1, 2026](https://www.zacks.com/stock/news/3037671/stock-market-news-for-dec-1-2026), [Devdiscourse — Wall St ends higher as AI trade steadies](https://www.devdiscourse.com/article/international/4014877-us-stocks-wall-st-ends-higher-as-bruised-ai-trade-steadies) (undated; probably 12-01-2026). Searches for 12-03/12-04 news and an AMD catalyst found nothing dated this week. All prices come from `scripts/alpaca.py quote`/`positions`. Reference levels come from the 12-03 `memory/IDEAS.md`.
