# IDEAS — 2026-12-02 pre-market (07:06 ET, Wednesday, W49)

_Market opens 09:30 ET (regular session, close 16:00). Equity $99,328 (day +0.11% indicated), 5 positions, **W49 0/3 slots.** Cash $22,510 (~22.7%); max $4,966 per position. Loss cap ok. **Actionable satellites: 0. Actionable core: 0** (core ≈60.2%, at target)._

## Stop check
`orders` 07:06 ET: all 4 satellite stops live, `new`, qty-matched, same IDs (LLY `43903482` q3, XLP `9f108b55` q48, XLF `9d41c3f6` q71, XLV `f6e70576` q24). Positions match STATE. No overnight fills.

## Market read
Again I found no verified news dated 12-02 or 12-01. Searches return only Dec-2025 or older 2026 items, so there's **no catalyst edge today**. Tape (quotes vs the 12-01 pre-market refs): SPY $738.82 (+0.8%), **SMH $465.95 (+3.9%; +7.1% over two sessions from $435.13)**, XLK $165.62 (+2.4%), NVDA $156.75, XLV $180.80 (-1.4%), XLP $90.53 (-0.7%), XLF $56.83 (flat). The one-day rotation out of defensives and into semis/tech flagged yesterday continued for a second session. **But on the multi-week view it's a rebound, not leadership.** Using the prior IDEAS snapshots: SMH was $481.74 (11-16), $469.25 (11-18) and $435.13 (11-30), and it's $465.95 now. That's still *below* its mid-November level, while SPY went from $733.26 to $738.82 (+0.8%) over the same stretch. So SMH's ~2-week RS vs SPY is still slightly negative (about -1.5%). It's a V-shaped bounce, not a confirmed leader. Since inception: **-0.67% vs SPY -0.95% → alpha +0.27%**. That's still a cash cushion, and it's eroding as SPY rises.

## Ranked ideas
| # | Symbol | Edge | One-line thesis | Suggested entry | Trail % | Conviction |
|---|---|---|---|---|---|---|
| — | SPY (core) | Core rebalance | Core ≈60.2% ($59,827/$99,328) is at target and inside the 50–70% band. **No action.** (Not a skipped rebalance under LESSONS 11-27, since it's already at target.) | — | none | — |
| W1 | SMH | Momentum / RS rotation (**conditional watch, not actionable today**) | Semis lead a rotation back into tech. **Falsifiable:** the idea is only valid if SMH *closes* above ~$482 (the 11-16 level, i.e. reclaims the pre-sell-off high and turns 2-week RS vs SPY positive). Thesis-break line ≈7% below any entry, judged on a close, with the trail sized to land on it (LESSONS 11-13/11-20). Not today: two sessions only, no catalyst, no bars, and it hasn't reclaimed the mid-Nov level. | Only after a close >$482; no chasing a >+2% gap | 7–8 | Low |
| W2 | NVDA | Momentum (watch) | Post-earnings beat-and-raise name has recovered above the old ~$152 line ($145→$157). Same issue as SMH: it's a rebound from the 11-20 low, and the catalyst is ~2 weeks stale. It would duplicate SMH exposure, so pick one, not both. | — | — | Low |
| — | Satellites | — | None qualify (screen below). | — | — | — |

**Best move:** do nothing at the open. Keep all 3 W49 slots and the ~$22.5k cash. Honest caveat: cash is now a real drag in a rising tape (alpha down from +1.06% on 11-30 to +0.27%). The cure is a *qualifying* idea, not a forced one. If SMH confirms (close >$482), it becomes the top candidate.

## Screen log (LESSONS 10-23/10-30: symbols screened and why each failed)
- **Sectors:** XLK ($165.62, ≈flat vs $164.68 on 11-17; in line with SPY, not leading); XLE ($63.12, no catalyst, prior stop-out at $63.11, flat); XLI ($169.99, no RS evidence); XLY/XLC/XLB/XLRE/XLU: no reference series, no catalyst → RS unconfirmable. XLV/XLP/XLF already held, so no adds (no averaging up into an extended winner beyond the 5% cap logic, and no 2nd/3rd healthcare name).
- **Themes:** SMH (above, conditional); QQQ $669.08 (index-like, duplicates core); IWM $275.68 (≈ our Oct stop-out level, no trend); XBI $160.36 (no catalyst); GLD $330.69 (no catalyst/trend data).
- **Single names:** NVDA (W2); AMD $463.73 (≈-22% from the Oct exit at ~$593, downtrend → fail); V $425.20 (+4.6% above the 11-19 stop-out fill, still below its ~$440 HWM, no new catalyst → fail; would also be re-buying a name just stopped out); AVGO/AAPL/MSFT/AMZN/GOOGL/META/TSLA/NFLX/COST/JPM: no verified catalyst and no trend/RS data beyond a single quote → fail; LLY held (thesis broken, no re-entry).

## Holdings flags
- **LLY $1,377.62 (-3.7%)**: thesis BROKEN (final). Exit is the ~$1,309 trail only. No averaging down, no re-entry.
- **XLV $180.80 (+10.7%)**: down 1.4% vs yesterday's ref as money rotated out of defensives. It's an extended winner on a 10% trail; tightening is blocked by the cancel/replace gap.
- **XLP $90.53 (+6.9%)**: soft for a second session. The thesis breaks on a close below its 50-day (no bar data; watch).
- **XLF $56.83 (+2.6%)**: flat; watch its 50-day on a close.
- If the defensive-to-semis rotation persists for several more sessions, that's the rotation exit signal for XLP (and possibly XLV) per the strategy's rotation rule. Judge it on closes, not on one pre-market print.

Sources: searched for 12-02 futures/pre-market news and a 12-01 semis rally and found nothing dated 12-01/12-02 ([TradingEconomics](https://tradingeconomics.com/united-states/stock-market/news/506561), [Finviz](https://finviz.com/news/413288/stock-futures-signal-strong-start-to-november), [Seeking Alpha semis](https://seekingalpha.com/news/4603465-semiconductor-stocks-surge-as-the-ai-tech-rally-resumes)). All prices come from `scripts/alpaca.py quote`. SMH/SPY reference levels come from prior `memory/IDEAS.md` versions in git history.
