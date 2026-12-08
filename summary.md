# Training log: where the calls went right and wrong

Rewritten by `scripts/training_log.js` after every run of the history workflow (last: 2026-12-08T22:23:16.756Z). Not served by the site. Every number here is recomputed from `log/*.jsonl`; README.md has the schema.

54 calls frozen, 52 judged, 55 runs logged.

## NIFTY

| | |
| --- | --- |
| Judged sessions | 25 |
| Right / wrong / no lean or flat | 12 / 10 / 3 |
| "Always up" would have been right | 18 of 25 |
| Close off the line, average | 244 points (0.98%) |
| Net miss (market minus line) | +0.36%, the market closed above the line |
| Close inside its likely range (68%) | 13 of 25 |
| Close inside its wide range (95%) | 20 of 25 |
| Open off the call, average | 178 points |

The last 20 sessions, newest first (the call each session is judged on):

| Session | Call | Odds up | Line said | Closed | Off by | Verdict | First reason |
| --- | --- | --- | --- | --- | --- | --- | --- |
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
| 2026-11-18 | down (advance) | 38% | 25,337 | 25,228 (-0.63%) | -109 | right |  |
| 2026-11-17 | no lean (advance) | 47% | 25,257 | 25,387 (+0.38%) | +130 | no-call | Most of the miss was there at the open: it opened at 25,323.65, the call said 25,178.66 (+145 pts). |
| 2026-11-16 | down (advance) | 38% | 25,080 | 25,291 (+0.58%) | +211 | wrong | 44 strong headlines after the call pointed up. The loudest, at 11:12: "Saw the rally coming? How India's mutua |
| 2026-11-13 | down (advance) | 36% | 25,246 | 25,144 (-0.61%) | -102 | right |  |
| 2026-11-12 | up (advance) | 82% | 25,494 | 25,299 (+0.17%) | -194 | right |  |
| 2026-11-11 | up (advance) | 76% | 25,263 | 25,255 (+0.84%) | -8 | right |  |
| 2026-11-09 | up (advance) | 59% | 25,068 | 25,045 (+0.06%) | -23 | right |  |

By the situation the call was made in (two or more sessions):

| Situation | Sessions | Right |
| --- | --- | --- |
| mixed news | 19 | 10 (53%) |
| FII buying | 18 | 11 (61%) |
| VIX normal | 16 | 7 (44%) |
| an uptrend | 15 | 9 (60%) |
| RSI overbought | 14 | 8 (57%) |
| a gap-up open | 10 | 7 (70%) |
| a gap-down open | 7 | 2 (29%) |
| VIX elevated | 6 | 5 (83%) |
| a flat open | 5 | 3 (60%) |
| a downtrend | 5 | 2 (40%) |
| RSI oversold | 5 | 2 (40%) |
| FII flat | 4 | 1 (25%) |
| positive news | 3 | 2 (67%) |
| RSI mid-range | 3 | 2 (67%) |
| a range-bound tape | 2 | 1 (50%) |

## SENSEX

| | |
| --- | --- |
| Judged sessions | 25 |
| Right / wrong / no lean or flat | 8 / 7 / 10 |
| "Always up" would have been right | 18 of 25 |
| Close off the line, average | 836 points (1.03%) |
| Net miss (market minus line) | +0.36%, the market closed above the line |
| Close inside its likely range (68%) | 16 of 25 |
| Close inside its wide range (95%) | 23 of 25 |
| Open off the call, average | 643 points |

The last 20 sessions, newest first (the call each session is judged on):

| Session | Call | Odds up | Line said | Closed | Off by | Verdict | First reason |
| --- | --- | --- | --- | --- | --- | --- | --- |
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
| 2026-11-18 | no lean (advance) | 46% | 82,465 | 82,032 (-0.61%) | -433 | no-call | After the call was frozen, FTSE fell 1.3%, Dow futures fell 1.0%. |
| 2026-11-17 | down (advance) | 41% | 81,923 | 82,532 (+0.52%) | +609 | wrong | 40 strong headlines after the call pointed up. The loudest, at 13:29: "Bank Nifty scales record high as broad  |
| 2026-11-16 | no lean (advance) | 47% | 81,135 | 82,105 (+0.63%) | +970 | no-call | Most of the miss was there at the open: it opened at 81,857.39, the call said 80,890.11 (+967 pts). |
| 2026-11-13 | no lean (advance) | 50% | 81,787 | 81,592 (-0.39%) | -194 | no-call |  |
| 2026-11-12 | up (advance) | 55% | 82,611 | 81,911 (+0.04%) | -700 | right |  |
| 2026-11-11 | up (advance) | 75% | 81,542 | 81,879 (+0.95%) | +337 | right |  |
| 2026-11-09 | no lean (advance) | 51% | 81,079 | 81,107 (+0.10%) | +27 | no-call | Most of the miss was there at the open: it opened at 81,313.44, the call said 81,163.79 (+150 pts). |

By the situation the call was made in (two or more sessions):

| Situation | Sessions | Right |
| --- | --- | --- |
| mixed news | 14 | 8 (57%) |
| RSI mid-range | 12 | 7 (58%) |
| FII buying | 12 | 7 (58%) |
| VIX normal | 11 | 5 (45%) |
| a gap-up open | 9 | 7 (78%) |
| an uptrend | 8 | 5 (63%) |
| a downtrend | 6 | 3 (50%) |
| a gap-down open | 5 | 0 (0%) |
| VIX elevated | 4 | 3 (75%) |
| FII flat | 3 | 1 (33%) |
| RSI overbought | 3 | 1 (33%) |

## Why the wrong calls missed

- its own inputs pointed the wrong way: 17
- most of the miss was already there at the open: 16
- a bigger move than its own range: 12
- strong news after the freeze: 10
- the overnight cues moved after the freeze: 10
- an event on the calendar: 6
- FII flows that day: 2
- the session turned against the line: 1

## Inputs: pointed the way the session went

| Input | Right way | Wrong way | Rate |
| --- | --- | --- | --- |
| momentum | 32 | 16 | 67% |
| global | 24 | 22 | 52% |
| seasonal | 31 | 14 | 69% |
| levels | 22 | 18 | 55% |
| options | 16 | 18 | 47% |
| flow | 16 | 17 | 48% |
| kronos | 10 | 11 | 48% |
| news | 7 | 12 | 37% |
| structure | 5 | 14 | 26% |
| crowd | 3 | 8 | 27% |

## The five biggest gaps between line and close

- SENSEX 2026-11-06 (advance): +2689 points. Wrong: said down (-1.22%), closed +2.17%. Cues moved after the freeze. Widest at 15:30 (+2689). id `SENSEX:2026-11-06:1S:advance:wf`
- SENSEX 2026-11-02 (advance): +1639 points. Wrong: said down (-0.55%), closed +1.66%. Most of it was at the open. Widest at 15:30 (+1639). id `SENSEX:2026-11-02:1S:advance:wf`
- SENSEX 2026-12-02 (advance): -1488 points. Wrong: said up (+0.75%), closed -1.01%. Most of it was at the open. Widest at 12:15 (-1842). id `SENSEX:2026-12-02:1S:advance:wf`
- SENSEX 2026-11-27 (advance): -1354 points. No lean called: said flat (+0.43%), closed -1.17%. News after the freeze. Widest at 15:15 (-1388). id `SENSEX:2026-11-27:1S:advance:wf`
- SENSEX 2026-11-30 (advance): +1301 points. Right: said up (+0.46%), closed +2.02%. Widest at 15:30 (+1301). id `SENSEX:2026-11-30:1S:advance:wf`

## What the record had learned at the last run

- judged sessions behind the fit: 25
- opening gap gain: 0.836 from 26 opens
- session move size: 0.4, lean 0.00% from 25 sessions (raw slope 0.1, lean t 1.47)
- lane weights: news 0.1659, momentum 0.1545, global 0.1104, structure 0.0897, seasonal 0.083, levels 0.0553, flow 0.0484, options 0.0767, model 0.0667, kronos 0.0533, history 0.0567, crowd 0.0394
- notes from that run: NIFTY: 2026-12-09 already has its advance call | SENSEX: 2026-12-09 already has its advance call

