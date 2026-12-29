# META-Robot experimental results

[Main results](../README.md#simulation-results) · [Machine-readable tables](../assets/meta_robot/simulation-results.json)

These are manuscript results. No experiments were rerun for this update. LIBERO-Pro tables here list Task before Pos within each suite. The main README uses the reverse order. Unless stated otherwise, development used seeds 51–65 and testing used seeds 1–50 on frozen artifacts.

## Predicate and proprioception ablations

**Action-level predicates — manuscript Table 2.**

| Split | Full META-Robot | Without predicates |
| :--- | ---: | ---: |
| Object–Task | **99.00** | 85.00 |
| Object–Pos | **99.60** | 91.00 |
| Goal–Task | **69.80** | 56.00 |
| Goal–Pos | **85.80** | 69.00 |
| Spatial–Task | **95.80** | 76.00 |
| Spatial–Pos | **91.40** | 72.00 |

**Proprioceptive evidence — a separate rigid thin-object grasping simulation (§5.2, Fig. 11).**

| Feedback | Success rate (%) |
| :--- | ---: |
| Without proprioception | 50.00 |
| With proprioception | **78.00** |

## RoboCasa365 · target50 · Table 8

Success rates (%) over four runs. Each method used seed 0 on each target task for development, excluded from testing. Seeds 1–5 yield 360, 320 and 320 episodes respectively across 18, 16 and 16 tasks. Composite-Unseen denotes a benchmark split. Target access precludes a zero-shot interpretation.

| Method | Atomic-Seen | Composite-Seen | Composite-Unseen |
| :--- | ---: | ---: | ---: |
| META-Robot / GPT-6 Astra | 94.44 | 86.25 | 85 |
| Harness VLA – Codex / GPT-6 Astra | 87.78 | 43.75 | 42.5 |
| Harness VLA – Claude Opus 4.7 | 80 | 47.5 | 15 |

## Matched backbone · Table 4

LIBERO-Pro success (%) with GPT-6 Astra. Against this ASPIRE control, META-Robot gains 14.6 points on Spatial–Task and 11.8 on Spatial–Pos, and trails by 0.2 on Object–Pos. The ASPIRE row in Table 1 is a separate comparison.

| System | Object–Task | Object–Pos | Goal–Task | Goal–Pos | Spatial–Task | Spatial–Pos |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| ASPIRE | 98.2 | 99.8 | 67.2 | 85 | 81.2 | 79.6 |
| META-Robot | 99 | 99.6 | 69.8 | 85.8 | 95.8 | 91.4 |

## Base models · Table 3

LIBERO-Pro success (%) before adding the full system.

| Model | Object–Task | Object–Pos | Goal–Task | Goal–Pos | Spatial–Task | Spatial–Pos |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Gemini 3.1 Pro Preview | 22 | 20.4 | 18 | 26 | 10 | 9 |
| Claude Opus 4.6 | 20 | 9 | 16 | 38 | 2 | 15 |
| DeepSeek V4-Flash | 16 | 5 | 0 | 12.8 | 0 | 10 |
| GPT-6 Astra | 88.6 | 61 | 42 | 76.6 | 43.8 | 27.6 |

## Predicate memory · Table 5

Claude Opus 4.6 success (%). All variants retain stepwise checks and failure handling.

| Variant | Object–Task | Object–Pos | Goal–Task | Goal–Pos | Spatial–Task | Spatial–Pos |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Full | 96.4 | 98.2 | 65.6 | 84.6 | 78.8 | 76.8 |
| No persistent predicate library | 90.2 | 91.2 | 45 | 72.8 | 63.2 | 59.6 |
| No explicit skill–predicate links | 94 | 95.4 | 59.8 | 79 | 70.2 | 68.2 |

## Galaxea R1 Lite · Table 6

Successful trials out of eight per task with GPT-6 Astra. Summing the rows gives 21/56 for ASPIRE and 44/56 for META-Robot.

| Task | ASPIRE | META-Robot |
| :--- | ---: | ---: |
| Tennis ball pick-and-place | 8 | 8 |
| Put-General | 5 | 7 |
| Towel folding | 0 | 5 |
| Breakfast preparation | 0 | 5 |
| Instruction-guided cup stacking | 7 | 8 |
| Plug insertion | 1 | 3 |
| Weight comparison | 0 | 8 |

## Real-robot transfer · Table 7

Successes out of eight on fixed-target cup stacking using only knowledge from tennis ball pick-and-place. No target adaptation. Columns show source knowledge retained.

| System | 0% | 25% | 50% | 75% | 100% |
| :--- | ---: | ---: | ---: | ---: | ---: |
| META-Robot | 0 | 0 | 3 | 6 | 6 |
| ASPIRE / GPT-6 Astra | 0 | 0 | 1 | 3 | 4 |

## Real-robot proprioception · Table 13

Successes out of eight. The two tasks test missed grasps and excessive grip force respectively.

| Task | With feedback | Without feedback |
| :--- | ---: | ---: |
| Towel folding | 5 | 0 |
| Breakfast preparation | 5 | 0 |

## Original LIBERO → LIBERO-Pro · Table 17

No target access. Mean success across six settings is 47.60% for META-Robot and 12.83% for π₀.₅.

| System (%) | Object–Task | Object–Pos | Goal–Task | Goal–Pos | Spatial–Task | Spatial–Pos |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| META-Robot | 50.4 | 58.2 | 34.8 | 52.8 | 42.6 | 46.8 |
| π₀.₅ | 1 | 17 | 0 | 38 | 1 | 20 |

## LIBERO-Pro Long transfer · Figure 5

Random source subsets fixed per ratio. Ten held-out tasks, 50 seeds, four runs, no target updates. More retained knowledge did not consistently improve transfer.

| Success (%) | 25% | 50% | 75% | 100% |
| :--- | ---: | ---: | ---: | ---: |
| Task | 0 | 31.8 | 40.2 | 37 |
| Swap | 0 | 21.2 | 8 | 8.2 |

## Chronological retention · Table 12

Claude Opus 4.6 success (%) with the earliest fraction of accumulated knowledge retained.

| Retained | Object–Task | Object–Pos | Goal–Task | Goal–Pos | Spatial–Task | Spatial–Pos |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| 25% | 30.8 | 28.6 | 22.4 | 40 | 27.2 | 26 |
| 50% | 45.6 | 40.2 | 33.8 | 46.2 | 41.8 | 39.2 |
| 75% | 85.6 | 88.2 | 52.3 | 71.6 | 67.2 | 65 |
| 100% | 96.4 | 98.2 | 65.6 | 84.6 | 78.8 | 76.8 |

## Reusable library · Table 9

Claude Opus 4.6 accumulated 34 reusable skills and 224 predicates.

| Category | Skills | Predicates |
| :--- | ---: | ---: |
| Localization | 11 | 50 |
| Grasp and acquisition transaction | 6 | 54 |
| Proprioception and dynamic-action predicate | 5 | 46 |
| Transport with recovery | 5 | 29 |
| Manipulation and release ready | 4 | 27 |
| Long-horizon closure | 3 | 18 |

## Task-specific knowledge and reuse · Tables 10–11

Claude Opus 4.6. The 82 task-specific skills and 435 task-specific predicates supplement the shared library. Reuse divides reused predicates by all available predicates for that setting.

| Setting | Specific skills | Specific predicates | Reused | Available | Reuse (%) | Admission errors |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Object–Task | 13 | 71 | 203 | 295 | 68.81 | 5 |
| Object–Pos | 13 | 67 | 192 | 291 | 65.98 | 8 |
| Goal–Task | 11 | 68 | 130 | 292 | 44.52 | 30 |
| Goal–Pos | 9 | 42 | 126 | 266 | 47.37 | 31 |
| Spatial–Task | 18 | 96 | 218 | 320 | 68.13 | 12 |
| Spatial–Pos | 18 | 91 | 210 | 315 | 66.67 | 16 |

## Time and step budgets · Table 14

Claude Opus 4.6. Times are in minutes.

| System and unit | Object–Task | Object–Pos | Goal–Task | Goal–Pos | Spatial–Task | Spatial–Pos |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| META-Robot minutes | 8–24 | 6–18 | 12–34 | 10–26 | 14–42 | 12–34 |
| META-Robot steps | 7700 | 5500–6300 | 9400 | 8300 | 12400 | 11300 |
| ASPIRE minutes | 10–30 | 10–26 | 14–38 | 12–34 | 16–50 | 14–38 |
| ASPIRE steps | 8200 | 5800–6500 | 9400 | 8800 | 12800 | 12000 |

## Held-out variability · Table 15

Four runs of 500 episodes per setting. Mean, minimum and maximum are percentages. Sample SD is in percentage points. GPT-6 Astra Spatial–Pos rates were 91.40%, 90.20%, 92.00% and 92.00% (1,828/2,000).

| Backbone and statistic | Object–Task | Object–Pos | Goal–Task | Goal–Pos | Spatial–Task | Spatial–Pos |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| GPT-6 Astra mean | 99 | 99.6 | 69.8 | 85.8 | 95.8 | 91.4 |
| GPT-6 Astra min | 98 | 99.4 | 67.4 | 83 | 95 | 90.2 |
| GPT-6 Astra max | 100 | 100 | 74 | 89.2 | 98 | 92 |
| GPT-6 Astra SD | 0.82 | 0.28 | 2.89 | 2.56 | 1.47 | 0.85 |
| Claude Opus 4.6 mean | 96.4 | 98.2 | 65.6 | 84.6 | 78.8 | 76.8 |
| Claude Opus 4.6 min | 95 | 97 | 63.4 | 82 | 77.2 | 76 |
| Claude Opus 4.6 max | 98 | 99 | 68 | 86.8 | 80.8 | 78 |
| Claude Opus 4.6 SD | 1.23 | 0.91 | 1.97 | 1.98 | 1.57 | 0.91 |
| DeepSeek V4-Flash mean | 88.6 | 98 | 64.6 | 72.2 | 88.4 | 83 |
| DeepSeek V4-Flash min | 87.6 | 97.4 | 62.6 | 70 | 87.6 | 82.4 |
| DeepSeek V4-Flash max | 89.6 | 98.6 | 66.8 | 75.8 | 90 | 84 |
| DeepSeek V4-Flash SD | 0.95 | 0.52 | 1.72 | 2.54 | 1.08 | 0.71 |

## Development only · Table 16

Success (%) during development on seeds 51–65. These observations informed the frozen programs and libraries and are excluded from held-out scores.

| Backbone | Object–Task | Object–Pos | Goal–Task | Goal–Pos | Spatial–Task | Spatial–Pos |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Claude Opus 4.6 | 100 | 100 | 95 | 98 | 100 | 99 |
| GPT-6 Astra | 100 | 100 | 100 | 100 | 100 | 100 |
| DeepSeek V4-Flash | 100 | 100 | 94 | 96 | 100 | 100 |
