# Training log: where the calls went right and wrong

Rewritten by `scripts/training_log.js` after every run of the history workflow (last: 2026-12-12T04:10:33.813Z). Not served by the site. Every number here is recomputed from `log/*.jsonl`; README.md has the schema.

60 calls frozen, 58 judged, 61 runs logged.

## NIFTY

| | |
| --- | --- |
| Judged sessions | 28 |
| Right / wrong / no lean or flat | 13 / 12 / 3 |
| "Always up" would have been right | 20 of 28 |
| Close off the line, average | 242 points (0.96%) |
| Net miss (market minus line) | +0.32%, the market closed above the line |
| Close inside its likely range (68%) | 14 of 28 |
| Close inside its wide range (95%) | 22 of 28 |
| Open off the call, average | 170 points |

The last 20 sessions, newest first (the call each session is judged on):

| Session | Call | Odds up | Line said | Closed | Off by | Verdict | First reason |
| --- | --- | --- | --- | --- | --- | --- | --- |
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
| 2026-11-18 | down (advance) | 38% | 25,337 | 25,228 (-0.63%) | -109 | right |  |
| 2026-11-17 | no lean (advance) | 47% | 25,257 | 25,387 (+0.38%) | +130 | no-call | Most of the miss was there at the open: it opened at 25,323.65, the call said 25,178.66 (+145 pts). |
| 2026-11-16 | down (advance) | 38% | 25,080 | 25,291 (+0.58%) | +211 | wrong | 44 strong headlines after the call pointed up. The loudest, at 11:12: "Saw the rally coming? How India's mutua |
| 2026-11-13 | down (advance) | 36% | 25,246 | 25,144 (-0.61%) | -102 | right |  |

By the situation the call was made in (two or more sessions):

| Situation | Sessions | Right |
| --- | --- | --- |
| mixed news | 22 | 11 (50%) |
| FII buying | 20 | 11 (55%) |
| VIX normal | 19 | 8 (42%) |
| RSI overbought | 15 | 8 (53%) |
| an uptrend | 15 | 9 (60%) |
| a gap-up open | 11 | 8 (73%) |
| a gap-down open | 8 | 2 (25%) |
| a downtrend | 7 | 3 (43%) |
| a flat open | 6 | 3 (50%) |
| VIX elevated | 6 | 5 (83%) |
| RSI mid-range | 5 | 3 (60%) |
| RSI oversold | 5 | 2 (40%) |
| FII flat | 4 | 1 (25%) |
| a range-bound tape | 3 | 1 (33%) |
| positive news | 3 | 2 (67%) |

## SENSEX

| | |
| --- | --- |
| Judged sessions | 28 |
| Right / wrong / no lean or flat | 8 / 9 / 11 |
| "Always up" would have been right | 19 of 28 |
| Close off the line, average | 815 points (1.00%) |
| Net miss (market minus line) | +0.32%, the market closed above the line |
| Close inside its likely range (68%) | 19 of 28 |
| Close inside its wide range (95%) | 26 of 28 |
| Open off the call, average | 592 points |

The last 20 sessions, newest first (the call each session is judged on):

| Session | Call | Odds up | Line said | Closed | Off by | Verdict | First reason |
| --- | --- | --- | --- | --- | --- | --- | --- |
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
| 2026-11-18 | no lean (advance) | 46% | 82,465 | 82,032 (-0.61%) | -433 | no-call | After the call was frozen, FTSE fell 1.3%, Dow futures fell 1.0%. |
| 2026-11-17 | down (advance) | 41% | 81,923 | 82,532 (+0.52%) | +609 | wrong | 40 strong headlines after the call pointed up. The loudest, at 13:29: "Bank Nifty scales record high as broad  |
| 2026-11-16 | no lean (advance) | 47% | 81,135 | 82,105 (+0.63%) | +970 | no-call | Most of the miss was there at the open: it opened at 81,857.39, the call said 80,890.11 (+967 pts). |
| 2026-11-13 | no lean (advance) | 50% | 81,787 | 81,592 (-0.39%) | -194 | no-call |  |

By the situation the call was made in (two or more sessions):

| Situation | Sessions | Right |
| --- | --- | --- |
| mixed news | 16 | 8 (50%) |
| RSI mid-range | 14 | 7 (50%) |
| FII buying | 13 | 7 (54%) |
| VIX normal | 13 | 5 (38%) |
| a gap-up open | 10 | 7 (70%) |
| an uptrend | 9 | 5 (56%) |
| a downtrend | 7 | 3 (43%) |
| a gap-down open | 5 | 0 (0%) |
| VIX elevated | 4 | 3 (75%) |
| FII flat | 3 | 1 (33%) |
| RSI overbought | 3 | 1 (33%) |
| a flat open | 2 | 1 (50%) |

## Why the wrong calls missed

- its own inputs pointed the wrong way: 21
- most of the miss was already there at the open: 18
- a bigger move than its own range: 14
- the overnight cues moved after the freeze: 13
- strong news after the freeze: 11
- an event on the calendar: 8
- the session turned against the line: 4
- FII flows that day: 2

## Inputs: pointed the way the session went

| Input | Right way | Wrong way | Rate |
| --- | --- | --- | --- |
| momentum | 34 | 20 | 63% |
| global | 25 | 27 | 48% |
| seasonal | 34 | 17 | 67% |
| levels | 24 | 21 | 53% |
| options | 17 | 21 | 45% |
| flow | 16 | 18 | 47% |
| kronos | 12 | 12 | 50% |
| structure | 8 | 14 | 36% |
| news | 7 | 14 | 33% |
| crowd | 3 | 8 | 27% |

## The five biggest gaps between line and close

- SENSEX 2026-11-06 (advance): +2689 points. Wrong: said down (-1.22%), closed +2.17%. Cues moved after the freeze. Widest at 15:30 (+2689). id `SENSEX:2026-11-06:1S:advance:wf`
- SENSEX 2026-11-02 (advance): +1639 points. Wrong: said down (-0.55%), closed +1.66%. Most of it was at the open. Widest at 15:30 (+1639). id `SENSEX:2026-11-02:1S:advance:wf`
- SENSEX 2026-12-02 (advance): -1488 points. Wrong: said up (+0.75%), closed -1.01%. Most of it was at the open. Widest at 12:15 (-1842). id `SENSEX:2026-12-02:1S:advance:wf`
- SENSEX 2026-11-27 (advance): -1354 points. No lean called: said flat (+0.43%), closed -1.17%. News after the freeze. Widest at 15:15 (-1388). id `SENSEX:2026-11-27:1S:advance:wf`
- SENSEX 2026-11-30 (advance): +1301 points. Right: said up (+0.46%), closed +2.02%. Widest at 15:30 (+1301). id `SENSEX:2026-11-30:1S:advance:wf`

## What the record had learned at the last run

- judged sessions behind the fit: 28
- opening gap gain: 0.819 from 29 opens
- session move size: 0.466, lean 0.00% from 28 sessions (raw slope 0.275, lean t 1.49)
- lane weights: news 0.1658, momentum 0.1543, global 0.1103, structure 0.0896, seasonal 0.0842, levels 0.0552, flow 0.0483, options 0.0766, model 0.0666, kronos 0.0532, history 0.0566, crowd 0.0393
- notes from that run: NIFTY: 2026-12-14 already has its advance call | SENSEX: 2026-12-14 already has its advance call

