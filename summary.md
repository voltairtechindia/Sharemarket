# Training log: where the calls went right and wrong

Rewritten by `scripts/training_log.js` after every run of the history workflow (last: 2026-12-04T19:44:46.334Z). Not served by the site. Every number here is recomputed from `log/*.jsonl`; README.md has the schema.

50 calls frozen, 48 judged, 51 runs logged.

## NIFTY

| | |
| --- | --- |
| Judged sessions | 23 |
| Right / wrong / no lean or flat | 12 / 8 / 3 |
| "Always up" would have been right | 16 of 23 |
| Close off the line, average | 249 points (1.00%) |
| Net miss (market minus line) | +0.33%, the market closed above the line |
| Close inside its likely range (68%) | 12 of 23 |
| Close inside its wide range (95%) | 18 of 23 |
| Open off the call, average | 184 points |

The last 20 sessions, newest first (the call each session is judged on):

| Session | Call | Odds up | Line said | Closed | Off by | Verdict | First reason |
| --- | --- | --- | --- | --- | --- | --- | --- |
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
| 2026-11-06 | down (advance) | 5% | 24,257 | 25,030 (+2.01%) | +773 | wrong | After the call was frozen, the rupee (USD/INR) strengthened 0.61%, Nasdaq futures rose 1.1%. |
| 2026-11-05 | no lean (advance) | 52% | 23,919 | 24,537 (+2.61%) | +618 | no-call | Most of the miss was there at the open: it opened at 24,378.05, the call said 23,979.43 (+399 pts). |

By the situation the call was made in (two or more sessions):

| Situation | Sessions | Right |
| --- | --- | --- |
| FII buying | 18 | 11 (61%) |
| mixed news | 17 | 10 (59%) |
| an uptrend | 14 | 9 (64%) |
| VIX normal | 14 | 7 (50%) |
| RSI overbought | 13 | 8 (62%) |
| a gap-up open | 10 | 7 (70%) |
| VIX elevated | 6 | 5 (83%) |
| a gap-down open | 6 | 2 (33%) |
| a flat open | 4 | 3 (75%) |
| a downtrend | 4 | 2 (50%) |
| RSI oversold | 4 | 2 (50%) |
| positive news | 3 | 2 (67%) |
| RSI mid-range | 3 | 2 (67%) |
| FII flat | 2 | 1 (50%) |
| a range-bound tape | 2 | 1 (50%) |

## SENSEX

| | |
| --- | --- |
| Judged sessions | 23 |
| Right / wrong / no lean or flat | 8 / 6 / 9 |
| "Always up" would have been right | 16 of 23 |
| Close off the line, average | 865 points (1.07%) |
| Net miss (market minus line) | +0.34%, the market closed above the line |
| Close inside its likely range (68%) | 15 of 23 |
| Close inside its wide range (95%) | 21 of 23 |
| Open off the call, average | 663 points |

The last 20 sessions, newest first (the call each session is judged on):

| Session | Call | Odds up | Line said | Closed | Off by | Verdict | First reason |
| --- | --- | --- | --- | --- | --- | --- | --- |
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
| 2026-11-06 | down (advance) | 23% | 78,339 | 81,028 (+2.17%) | +2689 | wrong | After the call was frozen, the rupee (USD/INR) strengthened 0.60%. |
| 2026-11-05 | up (advance) | 82% | 78,040 | 79,310 (+2.60%) | +1270 | right |  |

By the situation the call was made in (two or more sessions):

| Situation | Sessions | Right |
| --- | --- | --- |
| mixed news | 13 | 8 (62%) |
| FII buying | 12 | 7 (58%) |
| RSI mid-range | 11 | 7 (64%) |
| VIX normal | 10 | 5 (50%) |
| a gap-up open | 9 | 7 (78%) |
| an uptrend | 8 | 5 (63%) |
| a downtrend | 5 | 3 (60%) |
| VIX elevated | 4 | 3 (75%) |
| a gap-down open | 4 | 0 (0%) |
| RSI overbought | 3 | 1 (33%) |
| FII flat | 2 | 1 (50%) |

## Why the wrong calls missed

- most of the miss was already there at the open: 14
- its own inputs pointed the wrong way: 14
- a bigger move than its own range: 10
- the overnight cues moved after the freeze: 8
- strong news after the freeze: 7
- an event on the calendar: 5
- FII flows that day: 2
- the session turned against the line: 1

## Inputs: pointed the way the session went

| Input | Right way | Wrong way | Rate |
| --- | --- | --- | --- |
| momentum | 30 | 14 | 68% |
| global | 24 | 19 | 56% |
| seasonal | 27 | 14 | 66% |
| levels | 21 | 17 | 55% |
| flow | 16 | 16 | 50% |
| options | 14 | 16 | 47% |
| kronos | 9 | 10 | 47% |
| structure | 5 | 12 | 29% |
| news | 5 | 10 | 33% |
| crowd | 3 | 7 | 30% |

## The five biggest gaps between line and close

- SENSEX 2026-11-06 (advance): +2689 points. Wrong: said down (-1.22%), closed +2.17%. Cues moved after the freeze. Widest at 15:30 (+2689). id `SENSEX:2026-11-06:1S:advance:wf`
- SENSEX 2026-11-02 (advance): +1639 points. Wrong: said down (-0.55%), closed +1.66%. Most of it was at the open. Widest at 15:30 (+1639). id `SENSEX:2026-11-02:1S:advance:wf`
- SENSEX 2026-12-02 (advance): -1488 points. Wrong: said up (+0.75%), closed -1.01%. Most of it was at the open. Widest at 12:15 (-1842). id `SENSEX:2026-12-02:1S:advance:wf`
- SENSEX 2026-11-27 (advance): -1354 points. No lean called: said flat (+0.43%), closed -1.17%. News after the freeze. Widest at 15:15 (-1388). id `SENSEX:2026-11-27:1S:advance:wf`
- SENSEX 2026-11-30 (advance): +1301 points. Right: said up (+0.46%), closed +2.02%. Widest at 15:30 (+1301). id `SENSEX:2026-11-30:1S:advance:wf`

## What the record had learned at the last run

- judged sessions behind the fit: 23
- opening gap gain: 0.858 from 24 opens
- session move size: 0.4, lean 0.00% from 23 sessions (raw slope -0.032, lean t 1.35)
- lane weights: news 0.1664, momentum 0.1524, global 0.1107, structure 0.0899, seasonal 0.0832, levels 0.0554, flow 0.0485, options 0.0769, model 0.0669, kronos 0.0534, history 0.0568, crowd 0.0395

