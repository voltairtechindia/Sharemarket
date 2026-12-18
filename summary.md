# Training log: where the calls went right and wrong

Rewritten by `scripts/training_log.js` after every run of the history workflow (last: 2026-12-18T08:56:00.716Z). Not served by the site. Every number here is recomputed from `log/*.jsonl`; README.md has the schema.

68 calls frozen, 66 judged, 70 runs logged.

## NIFTY

| | |
| --- | --- |
| Judged sessions | 32 |
| Right / wrong / no lean or flat | 14 / 15 / 3 |
| "Always up" would have been right | 21 of 32 |
| Close off the line, average | 226 points (0.90%) |
| Net miss (market minus line) | +0.22%, the market closed above the line |
| Close inside its likely range (68%) | 17 of 32 |
| Close inside its wide range (95%) | 25 of 32 |
| Open off the call, average | 160 points |

The last 20 sessions, newest first (the call each session is judged on):

| Session | Call | Odds up | Line said | Closed | Off by | Verdict | First reason |
| --- | --- | --- | --- | --- | --- | --- | --- |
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
| 2026-12-03 | no lean (advance) | 47% | 25,651 | 25,649 (-0.08%) | -3 | no-call |  |
| 2026-12-02 | up (advance) | 68% | 25,991 | 25,670 (-0.86%) | -321 | wrong | Most of the miss was there at the open: it opened at 25,800.70, the call said 26,129.34 (-329 pts). |
| 2026-12-01 | up (advance) | 85% | 26,310 | 25,893 (-0.98%) | -417 | wrong | Most of the miss was there at the open: it opened at 26,031.70, the call said 26,295.77 (-264 pts). |
| 2026-11-30 | up (advance) | 71% | 25,723 | 26,151 (+2.12%) | +428 | right |  |
| 2026-11-27 | up (advance) | 72% | 26,003 | 25,607 (-1.07%) | -396 | wrong | 24 strong headlines after the call pointed down. The loudest, at 12:34: "Why is Indian stock market falling to |
| 2026-11-26 | down (advance) | 36% | 25,719 | 25,885 (+0.25%) | +165 | wrong | Most of the miss was there at the open: it opened at 25,873.20, the call said 25,609.56 (+264 pts). |
| 2026-11-25 | up (advance) | 72% | 25,511 | 25,819 (+1.85%) | +308 | right |  |
| 2026-11-23 | down (advance) | 42% | 25,749 | 25,350 (-1.75%) | -399 | right |  |
| 2026-11-20 | up (advance) | 86% | 25,737 | 25,801 (+1.12%) | +63 | right |  |
| 2026-11-19 | up (advance) | 65% | 25,303 | 25,514 (+1.14%) | +211 | right |  |

By the situation the call was made in (two or more sessions):

| Situation | Sessions | Right |
| --- | --- | --- |
| mixed news | 26 | 12 (46%) |
| FII buying | 23 | 11 (48%) |
| VIX normal | 23 | 9 (39%) |
| an uptrend | 17 | 9 (53%) |
| RSI overbought | 16 | 8 (50%) |
| a gap-up open | 14 | 9 (64%) |
| RSI mid-range | 8 | 4 (50%) |
| a downtrend | 8 | 4 (50%) |
| a gap-down open | 8 | 2 (25%) |
| a flat open | 7 | 3 (43%) |
| VIX elevated | 6 | 5 (83%) |
| FII flat | 5 | 2 (40%) |
| RSI oversold | 5 | 2 (40%) |
| a range-bound tape | 4 | 1 (25%) |
| positive news | 3 | 2 (67%) |

## SENSEX

| | |
| --- | --- |
| Judged sessions | 32 |
| Right / wrong / no lean or flat | 8 / 10 / 14 |
| "Always up" would have been right | 20 of 31 |
| Close off the line, average | 790 points (0.97%) |
| Net miss (market minus line) | +0.21%, the market closed above the line |
| Close inside its likely range (68%) | 23 of 32 |
| Close inside its wide range (95%) | 30 of 32 |
| Open off the call, average | 556 points |

The last 20 sessions, newest first (the call each session is judged on):

| Session | Call | Odds up | Line said | Closed | Off by | Verdict | First reason |
| --- | --- | --- | --- | --- | --- | --- | --- |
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
| 2026-12-03 | no lean (advance) | 49% | 83,554 | 83,367 (-0.32%) | -186 | no-call | After the call was frozen, the US VIX rose 17.6%, S&P 500 futures fell 0.7%. |
| 2026-12-02 | up (advance) | 79% | 85,119 | 83,631 (-1.01%) | -1488 | wrong | Most of the miss was there at the open: it opened at 84,104.94, the call said 85,253.39 (-1,148 pts). |
| 2026-12-01 | up (advance) | 81% | 85,691 | 84,483 (-0.63%) | -1208 | wrong | Most of the miss was there at the open: it opened at 84,892.41, the call said 85,493.15 (-601 pts). |
| 2026-11-30 | up (advance) | 72% | 83,720 | 85,021 (+2.02%) | +1301 | right |  |
| 2026-11-27 | no lean (advance) | 53% | 84,693 | 83,339 (-1.17%) | -1354 | no-call | 24 strong headlines after the call pointed down. The loudest, at 12:34: "Why is Indian stock market falling to |
| 2026-11-26 | down (advance) | 38% | 83,569 | 84,329 (+0.47%) | +759 | wrong | Most of the miss was there at the open: it opened at 84,283.97, the call said 83,256.59 (+1,027 pts). |
| 2026-11-25 | up (advance) | 75% | 83,065 | 83,938 (+1.82%) | +873 | right |  |
| 2026-11-23 | no lean (advance) | 48% | 83,625 | 82,436 (-1.77%) | -1189 | no-call | 27 strong headlines after the call pointed down. The loudest, at 13:12: "Dalal Street under pressure: Sensex d |
| 2026-11-20 | no lean (advance) | 54% | 84,082 | 83,920 (+1.08%) | -162 | no-call | Most of the miss was there at the open: it opened at 82,479.52, the call said 83,653.60 (-1,174 pts). |
| 2026-11-19 | up (advance) | 63% | 82,287 | 83,022 (+1.21%) | +735 | right |  |

By the situation the call was made in (two or more sessions):

| Situation | Sessions | Right |
| --- | --- | --- |
| mixed news | 17 | 8 (47%) |
| RSI mid-range | 15 | 7 (47%) |
| FII buying | 14 | 7 (50%) |
| VIX normal | 14 | 5 (36%) |
| a gap-up open | 10 | 7 (70%) |
| an uptrend | 9 | 5 (56%) |
| a downtrend | 8 | 3 (38%) |
| a gap-down open | 5 | 0 (0%) |
| VIX elevated | 4 | 3 (75%) |
| a flat open | 3 | 1 (33%) |
| FII flat | 3 | 1 (33%) |
| RSI overbought | 3 | 1 (33%) |

## Why the wrong calls missed

- its own inputs pointed the wrong way: 25
- most of the miss was already there at the open: 21
- the overnight cues moved after the freeze: 16
- a bigger move than its own range: 15
- strong news after the freeze: 13
- an event on the calendar: 9
- the session turned against the line: 5
- FII flows that day: 2

## Inputs: pointed the way the session went

| Input | Right way | Wrong way | Rate |
| --- | --- | --- | --- |
| momentum | 37 | 23 | 62% |
| seasonal | 36 | 22 | 62% |
| global | 27 | 31 | 47% |
| levels | 25 | 24 | 51% |
| options | 20 | 25 | 44% |
| flow | 19 | 18 | 51% |
| kronos | 14 | 14 | 50% |
| news | 11 | 15 | 42% |
| structure | 9 | 16 | 36% |
| crowd | 3 | 8 | 27% |

## The five biggest gaps between line and close

- SENSEX 2026-11-06 (advance): +2689 points. Wrong: said down (-1.22%), closed +2.17%. Cues moved after the freeze. Widest at 15:30 (+2689). id `SENSEX:2026-11-06:1S:advance:wf`
- SENSEX 2026-11-02 (advance): +1639 points. Wrong: said down (-0.55%), closed +1.66%. Most of it was at the open. Widest at 15:30 (+1639). id `SENSEX:2026-11-02:1S:advance:wf`
- SENSEX 2026-12-02 (advance): -1488 points. Wrong: said up (+0.75%), closed -1.01%. Most of it was at the open. Widest at 12:15 (-1842). id `SENSEX:2026-12-02:1S:advance:wf`
- SENSEX 2026-11-27 (advance): -1354 points. No lean called: said flat (+0.43%), closed -1.17%. News after the freeze. Widest at 15:15 (-1388). id `SENSEX:2026-11-27:1S:advance:wf`
- SENSEX 2026-11-30 (advance): +1301 points. Right: said up (+0.46%), closed +2.02%. Widest at 15:30 (+1301). id `SENSEX:2026-11-30:1S:advance:wf`

## What the record had learned at the last run

- judged sessions behind the fit: 32
- opening gap gain: 0.828 from 33 opens
- session move size: 0.453, lean 0.00% from 32 sessions (raw slope 0.282, lean t 1.38)
- lane weights: news 0.1653, momentum 0.1539, global 0.11, structure 0.0894, seasonal 0.0865, levels 0.0551, flow 0.0482, options 0.0764, model 0.0664, kronos 0.0531, history 0.0565, crowd 0.0392
- notes from that run: NIFTY: 2026-12-18 already has its advance call | SENSEX: 2026-12-18 already has its advance call

