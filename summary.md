# Training log: where the calls went right and wrong

Rewritten by `scripts/training_log.js` after every run of the history workflow (last: 2027-01-01T18:53:53.626Z). Not served by the site. Every number here is recomputed from `log/*.jsonl`; README.md has the schema.

88 calls frozen, 86 judged, 91 runs logged.

## NIFTY

| | |
| --- | --- |
| Judged sessions | 42 |
| Right / wrong / no lean or flat | 18 / 19 / 5 |
| "Always up" would have been right | 25 of 42 |
| Close off the line, average | 204 points (0.81%) |
| Net miss (market minus line) | +0.10%, the market closed above the line |
| Close inside its likely range (68%) | 23 of 42 |
| Close inside its wide range (95%) | 33 of 42 |
| Open off the call, average | 154 points |

The last 20 sessions, newest first (the call each session is judged on):

| Session | Call | Odds up | Line said | Closed | Off by | Verdict | First reason |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2027-01-01 | no lean (advance) | 47% | 25,297 | 25,276 (-0.14%) | -22 | no-call | Most of the miss was there at the open: it opened at 25,206.30, the call said 25,290.55 (-84 pts). |
| 2026-12-31 | up (advance) | 57% | 25,174 | 25,310 (+0.69%) | +136 | right |  |
| 2026-12-30 | no lean (advance) | 47% | 25,211 | 25,079 (-0.57%) | -133 | no-call | The lines parted at 12:20 and did not meet again. |
| 2026-12-29 | down (advance) | 32% | 25,331 | 25,223 (-0.66%) | -107 | right |  |
| 2026-12-28 | up (advance) | 65% | 25,345 | 25,391 (+0.44%) | +46 | right |  |
| 2026-12-24 | up (advance) | 55% | 25,543 | 25,280 (-0.96%) | -262 | wrong | A bigger move than the call allowed for: it closed outside even the wide range (25,309.35 to 25,776.08). |
| 2026-12-23 | down (advance) | 38% | 25,410 | 25,526 (+0.24%) | +116 | wrong | After the call was frozen, Nasdaq futures rose 1.2%, Brent crude fell 2.8%, Hang Seng rose 1.6%. |
| 2026-12-22 | up (advance) | 69% | 25,665 | 25,465 (-0.38%) | -199 | wrong | Most of the miss was there at the open: it opened at 25,570.90, the call said 25,807.90 (-237 pts). |
| 2026-12-21 | up (advance) | 86% | 25,838 | 25,563 (-0.65%) | -275 | wrong | Most of the miss was there at the open: it opened at 25,730.15, the call said 26,012.34 (-282 pts). |
| 2026-12-18 | up (advance) | 66% | 25,767 | 25,729 (+0.27%) | -39 | right |  |
| 2026-12-17 | up (advance) | 62% | 25,721 | 25,660 (-0.03%) | -60 | wrong | Most of the miss was there at the open: it opened at 25,596.20, the call said 25,771.10 (-175 pts). |
| 2026-12-16 | up (advance) | 66% | 25,957 | 25,667 (-0.90%) | -290 | wrong | 10 strong headlines after the call pointed down. The loudest, at 14:22: "📉 Bank Nifty falls 1.4% to trade bel |
| 2026-12-15 | up (advance) | 60% | 25,982 | 25,901 (-0.12%) | -81 | wrong | Pointed the wrong way: momentum, seasonal, global cue. The right way: options positioning, price models. |
| 2026-12-14 | up (advance) | 59% | 25,964 | 25,932 (+0.04%) | -32 | right |  |
| 2026-12-11 | down (advance) | 32% | 25,612 | 25,922 (+0.79%) | +310 | wrong | Pointed the wrong way: global cue, options positioning, momentum. The right way: seasonal, price models. |
| 2026-12-10 | up (advance) | 77% | 26,042 | 25,719 (-0.94%) | -322 | wrong | After the call was frozen, S&P 500 futures fell 2.0%, Dow futures fell 2.3%, Nasdaq futures fell 1.9%. |
| 2026-12-09 | up (advance) | 62% | 25,998 | 25,963 (+0.11%) | -35 | right |  |
| 2026-12-08 | down (advance) | 38% | 25,874 | 25,935 (+0.06%) | +61 | wrong | 16 strong headlines after the call pointed up. The loudest, at 14:12: "Adani Ports shares: Jefferies sees 18%  |
| 2026-12-07 | down (advance) | 36% | 25,606 | 25,921 (+0.86%) | +315 | wrong | 16 strong headlines after the call pointed up. The loudest, at 15:09: "Tech Mahindra Shares Hit Record High as |
| 2026-12-04 | down (open) | 38% | 25,640 | 25,699 (+0.08%) | +58 | wrong | Most of the miss was there at the open: it opened at 25,677.65, the call said 25,616.88 (+61 pts). |

By the situation the call was made in (two or more sessions):

| Situation | Sessions | Right |
| --- | --- | --- |
| mixed news | 34 | 16 (47%) |
| VIX normal | 31 | 13 (42%) |
| FII buying | 26 | 13 (50%) |
| RSI overbought | 21 | 10 (48%) |
| an uptrend | 19 | 10 (53%) |
| a gap-up open | 18 | 11 (61%) |
| a gap-down open | 10 | 3 (30%) |
| RSI mid-range | 10 | 6 (60%) |
| a flat open | 9 | 4 (44%) |
| a range-bound tape | 9 | 4 (44%) |
| a downtrend | 9 | 4 (44%) |
| FII flat | 6 | 2 (33%) |
| RSI oversold | 6 | 2 (33%) |
| VIX elevated | 6 | 5 (83%) |
| FII selling | 5 | 3 (60%) |
| positive news | 3 | 2 (67%) |

## SENSEX

| | |
| --- | --- |
| Judged sessions | 42 |
| Right / wrong / no lean or flat | 10 / 11 / 21 |
| "Always up" would have been right | 25 of 41 |
| Close off the line, average | 703 points (0.86%) |
| Net miss (market minus line) | +0.09%, the market closed above the line |
| Close inside its likely range (68%) | 32 of 42 |
| Close inside its wide range (95%) | 40 of 42 |
| Open off the call, average | 532 points |

The last 20 sessions, newest first (the call each session is judged on):

| Session | Call | Odds up | Line said | Closed | Off by | Verdict | First reason |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2027-01-01 | no lean (advance) | 48% | 81,955 | 82,174 (+0.07%) | +218 | no-call | 50 strong headlines after the call pointed up. The loudest, at 13:46: "Eicher Motors shares rise 5% to hit rec |
| 2026-12-31 | no lean (advance) | 51% | 81,759 | 82,115 (+0.58%) | +357 | no-call | FII bought ₹1,493 crore in cash that day. |
| 2026-12-30 | down (advance) | 42% | 81,618 | 81,643 (-0.32%) | +25 | right |  |
| 2026-12-29 | no lean (advance) | 48% | 82,431 | 81,906 (-0.74%) | -525 | no-call | The lines parted at 11:02 and did not meet again. |
| 2026-12-28 | no lean (advance) | 51% | 82,299 | 82,519 (+0.46%) | +220 | no-call | 29 strong headlines after the call pointed up. The loudest, at 14:42: "Small-cap stock under ₹50 with 1:10 sto |
| 2026-12-24 | no lean (advance) | 50% | 82,872 | 82,141 (-0.81%) | -731 | no-call | FII sold ₹1,855 crore in cash that day. |
| 2026-12-23 | no lean (advance) | 47% | 82,660 | 82,815 (+0.07%) | +155 | no-call | Most of the miss was there at the open: it opened at 82,779.00, the call said 82,451.95 (+327 pts). |
| 2026-12-22 | no lean (advance) | 54% | 83,483 | 82,756 (-0.49%) | -727 | no-call | Most of the miss was there at the open: it opened at 83,232.72, the call said 83,963.85 (-731 pts). |
| 2026-12-21 | up (advance) | 69% | 84,445 | 83,166 (-0.89%) | -1279 | wrong | Most of the miss was there at the open: it opened at 83,613.89, the call said 84,837.70 (-1,224 pts). |
| 2026-12-18 | up (advance) | 70% | 83,883 | 83,912 (+0.46%) | +29 | right |  |
| 2026-12-17 | no lean (advance) | 49% | 83,308 | 83,527 (-0.00%) | +219 | no-call | After the call was frozen, S&P 500 futures rose 3.4%, Nasdaq futures rose 4.6%, Dow futures rose 2.5%. |
| 2026-12-16 | up (advance) | 55% | 84,671 | 83,528 (-1.14%) | -1143 | wrong | 10 strong headlines after the call pointed down. The loudest, at 14:22: "📉 Bank Nifty falls 1.4% to trade bel |
| 2026-12-15 | no lean (advance) | 54% | 84,627 | 84,489 (+0.17%) | -138 | no-call |  |
| 2026-12-14 | no lean (advance) | 53% | 85,300 | 84,350 (-0.32%) | -950 | no-call |  |
| 2026-12-11 | no lean (advance) | 47% | 83,673 | 84,624 (+0.78%) | +951 | no-call | The lines parted at 11:42 and did not meet again. |
| 2026-12-10 | up (advance) | 59% | 84,674 | 83,968 (-0.62%) | -706 | wrong | After the call was frozen, S&P 500 futures fell 2.0%, Dow futures fell 2.3%, Nasdaq futures fell 1.9%. |
| 2026-12-09 | up (advance) | 61% | 84,753 | 84,493 (-0.06%) | -260 | wrong | 3 strong headlines after the call pointed down. The loudest, at 15:22: "U.S. Treasury Yields Fall Ahead of Exp |
| 2026-12-08 | no lean (advance) | 50% | 84,461 | 84,539 (+0.07%) | +78 | no-call | Most of the miss was there at the open: it opened at 84,438.34, the call said 84,310.11 (+128 pts). |
| 2026-12-07 | down (advance) | 35% | 83,562 | 84,478 (+0.81%) | +916 | wrong | 16 strong headlines after the call pointed up. The loudest, at 15:09: "Tech Mahindra Shares Hit Record High as |
| 2026-12-04 | no lean (open) | 49% | 83,250 | 83,797 (+0.52%) | +547 | no-call | Most of the miss was there at the open: it opened at 83,623.68, the call said 83,170.06 (+454 pts). |

By the situation the call was made in (two or more sessions):

| Situation | Sessions | Right |
| --- | --- | --- |
| mixed news | 20 | 10 (50%) |
| RSI mid-range | 18 | 9 (50%) |
| FII buying | 17 | 9 (53%) |
| VIX normal | 17 | 7 (41%) |
| a gap-up open | 12 | 8 (67%) |
| an uptrend | 11 | 6 (55%) |
| a downtrend | 8 | 3 (38%) |
| a gap-down open | 6 | 1 (17%) |
| VIX elevated | 4 | 3 (75%) |
| a flat open | 3 | 1 (33%) |
| FII flat | 3 | 1 (33%) |
| RSI overbought | 3 | 1 (33%) |
| a range-bound tape | 2 | 1 (50%) |

## Why the wrong calls missed

- its own inputs pointed the wrong way: 30
- most of the miss was already there at the open: 24
- a bigger move than its own range: 19
- the overnight cues moved after the freeze: 17
- strong news after the freeze: 13
- an event on the calendar: 10
- FII flows that day: 6
- the session turned against the line: 6

## Inputs: pointed the way the session went

| Input | Right way | Wrong way | Rate |
| --- | --- | --- | --- |
| momentum | 46 | 33 | 58% |
| seasonal | 45 | 33 | 58% |
| global | 37 | 40 | 48% |
| levels | 34 | 30 | 53% |
| options | 26 | 32 | 45% |
| flow | 24 | 28 | 46% |
| kronos | 18 | 19 | 49% |
| structure | 12 | 21 | 36% |
| news | 15 | 18 | 45% |
| crowd | 3 | 8 | 27% |

## The five biggest gaps between line and close

- SENSEX 2026-11-06 (advance): +2689 points. Wrong: said down (-1.22%), closed +2.17%. Cues moved after the freeze. Widest at 15:30 (+2689). id `SENSEX:2026-11-06:1S:advance:wf`
- SENSEX 2026-11-02 (advance): +1639 points. Wrong: said down (-0.55%), closed +1.66%. Most of it was at the open. Widest at 15:30 (+1639). id `SENSEX:2026-11-02:1S:advance:wf`
- SENSEX 2026-12-02 (advance): -1488 points. Wrong: said up (+0.75%), closed -1.01%. Most of it was at the open. Widest at 12:15 (-1842). id `SENSEX:2026-12-02:1S:advance:wf`
- SENSEX 2026-11-27 (advance): -1354 points. No lean called: said flat (+0.43%), closed -1.17%. News after the freeze. Widest at 15:15 (-1388). id `SENSEX:2026-11-27:1S:advance:wf`
- SENSEX 2026-11-30 (advance): +1301 points. Right: said up (+0.46%), closed +2.02%. Widest at 15:30 (+1301). id `SENSEX:2026-11-30:1S:advance:wf`

## What the record had learned at the last run

- judged sessions behind the fit: 42
- opening gap gain: 0.741 from 42 opens
- session move size: 0.4, lean 0.00% from 42 sessions (raw slope 0.207, lean t 1.28)
- lane weights: news 0.1653, momentum 0.1539, global 0.11, structure 0.0894, seasonal 0.0865, levels 0.0551, flow 0.0482, options 0.0764, model 0.0664, kronos 0.0531, history 0.0565, crowd 0.0392
- notes from that run: NIFTY: 2027-01-04 already has its advance call | SENSEX: 2027-01-04 already has its advance call

