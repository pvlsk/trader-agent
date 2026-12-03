# IDEAS — 2026-12-03 pre-market (07:06 ET, Thursday, W49)

_Market opens 09:30 ET (regular session, close 16:00). Equity $98,726 (day -0.74% indicated), 5 positions, **W49 0/3 slots.** Cash $22,510 (~22.8%); max $4,936 per position. Loss cap ok. **Actionable satellites: 0. Actionable core: 0** (core ≈60.0%, at target)._

## Stop check
`orders` 07:06 ET: all 4 satellite stops live, `new`, qty-matched, same IDs (LLY `43903482` q3, XLP `9f108b55` q48, XLF `9d41c3f6` q71, XLV `f6e70576` q24). Positions match STATE. No overnight fills.

## Market read
I found no verified news dated 12-03 or 12-02 (searches returned Nov-2026 and Dec-2025 items only), so there's **no catalyst edge today**. Tape (quotes vs the 12-02 pre-market refs): **SMH $455.04 (-2.3%, from $465.95)**, XLK $164.01 (-1.0%), NVDA $151.62 (-3.3%), XLV $183.81 (+1.7%), XLP $91.66 (+1.2%), XLF $57.21 (+0.7%), LLY $1,412.20 (+2.5%). **The two-session semis bounce failed on day 3, and money went back into defensives.** That supports yesterday's call that the bounce was a rebound and not leadership. SMH is now ~5.6% below the $482 confirmation line, so the watch stays dormant. The XLP/XLV rotation-exit worry from the last two shifts is on hold for now, since both bounced.

**Data conflict, flag for the open:** `quote SPY` shows $738.11 (≈flat), but the positions feed values SPY at ≈$731.0 (59,209/81). That ~1% gap is what drives the -0.74% indicated day P&L. The likely cause is that `quote` shows a stale last trade while positions mark pre-market weakness. I can't confirm which is right without bars or news. The open shift should check SPY's real price before reading anything into the day P&L. Since inception: **-1.27% vs SPY -1.04% → alpha -0.23%**. That's the first negative alpha since mid-Nov: the cash cushion has stopped helping as the satellite sleeve lags.

## Ranked ideas
| # | Symbol | Edge | One-line thesis | Suggested entry | Trail % | Conviction |
|---|---|---|---|---|---|---|
| — | SPY (core) | Core rebalance | Core ≈60.0% ($59,209/$98,726) is at target and inside the 50–70% band. **No action.** | — | none | — |
| W1 | SMH | Momentum / RS rotation (**conditional watch, dormant**) | Semis lead a rotation back into tech. Only valid on a **close >$482** (reclaims the mid-Nov high, turns 2-week RS vs SPY positive). The bounce failed today at $455 → further away. Thesis-break ≈7% below any entry, judged on a close, with the trail sized to that line (LESSONS 11-13/11-20). | Only after a close >$482; no chasing a >+2% gap | 7–8 | Low |
| — | Satellites | — | None qualify (screen below). | — | — | — |

**Best move:** do nothing at the open. Keep all 3 W49 slots and the ~$22.5k cash. Honest caveat: alpha is now slightly negative, so the cash is a drag rather than a cushion. The fix is still a *qualifying* idea, not a forced one. Nothing in the universe has a verifiable catalyst plus confirmed trend/RS today.

## Screen log (LESSONS 10-23/10-30: symbols screened and why each failed)
- **Sectors:** XLK $164.01 (down, not leading); XLE $63.62 (+0.8%, no catalyst, ≈ prior stop-out level); XLI $170.88 (+0.5%, no RS evidence); XLY $121.31 / XLC $110.54 / XLB $51.54 / XLRE $43.80 / XLU $44.51: single quotes only, no reference series, no catalyst → RS can't be confirmed (these are logged as today's refs for future RS comparison). XLV/XLP/XLF already held → no adds.
- **Themes:** SMH (above, dormant); QQQ $664.68 (index-like, duplicates core, down); IWM $276.64 (no trend); XBI $164.22 (+2.4% vs $160.36, but no catalyst and it would be a 3rd healthcare exposure next to XLV/LLY → fail); GLD $335.40 (+1.4%, no catalyst/trend data → fail).
- **Single names:** NVDA $151.62 (back below the old ~$152 line → watch removed); AMD $457.86 (downtrend → fail); AVGO $340.31 (no catalyst/trend data → fail); AAPL/MSFT/AMZN/GOOGL/META/TSLA/NFLX/COST/JPM/V: no verified catalyst and no trend/RS data → fail; LLY held (thesis broken, no re-entry).

## Holdings flags
- **LLY $1,412.20 (-2.5%)**: thesis BROKEN (final). Exit is the ~$1,309 trail only. Today's bounce doesn't change that: no averaging down, no re-entry.
- **XLV $183.81 (+11.5%)**: defensives bid again. It's an extended winner on a 10% trail; tightening is blocked by the cancel/replace gap.
- **XLP $91.66 (+7.4%)**: recovered after two soft sessions → the rotation-exit worry is paused. It still breaks on a close below its 50-day.
- **XLF $57.21 (+3.0%)**: firm; watch its 50-day on a close.

Sources: searched for 12-03 futures and the 12-02 close and found nothing dated 12-02/12-03 ([Finviz futures](https://finviz.com/news/414340/stock-futures-mixed-as-midterm-elections-get-underway), [TradingEconomics](https://tradingeconomics.com/united-states/stock-market/news/506382)). All prices come from `scripts/alpaca.py quote`/`positions`. Reference levels come from the 12-02 `memory/IDEAS.md`.
