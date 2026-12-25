| Run        | Total     | Install | Lint/Type | Unit | Integr. | E2E    | Build | Peak RAM | Peak disk | Result |
| :--------- | :---:     | :-----: | :-------: | :--: | :-----: | :-:    | :---: | :------: | :-------: | :----: |
| 1          | 177s      | 15s     | 15s       | 6s   | 44s     | 51s    | 11s   | 3305 MB  | 2754 MB   | success |
| 2          | 188s      | 15s     | 17s       | 7s   | 50s     | 59s    | 12s   | 3210 MB  | 2755 MB   | success |
| 3          | 149s      | 12s     | 13s       | 5s   | 37s     | 43s    | 9s    | 3211 MB  | 2754 MB   | success |
| 4          | 194s      | 17s     | 16s       | 8s   | 53s     | 62s    | 13s   | 3372 MB  | 2754 MB   | success |
| 5          | 143s      | 11s     | 13s       | 5s   | 40s     | 43s    | 10s   | 3275 MB  | 2755 MB   | success |
| **Median** | 177s      | 15s     | 15s       | 6s   | 44s     | 51s    | 11s   | 3275 MB  | 2754 MB   | 5/5 pass |

## Candidate observations

These individual GitHub Actions runs are not a five-run candidate comparison. The 20% target based on the historical 177s median is 141.6s or less.

| Workflow | Run | Commit | Total | Peak RAM | Peak disk delta | Result |
| :-- | --: | :-- | --: | --: | --: | :-- |
| Sequential baseline | [51764263350](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51764263350) | `59fcd2a` | 164s | 3680 MB | 2730 MB | success |
| Candidate A (legacy command; unit concurrency 1) | [51767743697](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51767743697) | `59fcd2a` | 236s | 3683 MB | 2732 MB | success; not a valid parallel benchmark |
| Candidate B | [51769143334](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51769143334) | `59fcd2a` | 182s | 3735 MB | 2463 MB | success |
| Candidate C (node_modules artifact) | [51769590701](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51769590701) | `59fcd2a` | 401s | not captured | not captured | E2E failed |
| Candidate B repeat | [51771201534](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51771201534) | `f8db389` | 226s | per-job only | per-job only | success; different commit |
| Candidate C repeat (node_modules artifact) | [51771943271](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51771943271) | `59fcd2a` | 422s | not captured | not captured | E2E failed |

The earlier Candidate A run completed, but its workflow invoked `test:unit`, whose package script fixes Node test concurrency at 1. The trailing worker flags did not establish the intended parallel design, so that duration is not a valid measurement of the corrected four-worker Candidate A. The workflow now calls the repository's `test:unit:parallel` script. Candidate B's manual dispatch explicitly enables all suites for benchmarking; push and pull-request events retain path-based selection.

Latest validation on commit `a5cfada`:

| Workflow | Run | Wall time | Peak RAM | Peak disk delta | Result |
| :-- | --: | --: | --: | --: | :-- |
| Sequential baseline | [51778491587](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51778491587) | 232s | 3608 MB | 2734 MB | success |
| Candidate B | [51778491577](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51778491577) | 149s | max per-job 3790 MB | max per-job 2461 MB | success; all test suites and build ran |
| Revised Candidate C (before per-job sampling) | [51778713165](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51778713165) | 135s | not sampled | not sampled | success |

Candidate C's independent-install workflow passed once, resolving the earlier E2E dependency-transfer failure. That run predates per-job resource sampling, which is now enabled in the workflow. The latest observations share a commit but are not controlled repeated trials: the baseline and Candidate B overlapped, and Candidate C overlapped the baseline. Candidate B ran unit, integration, E2E, and build, so selective test savings were not demonstrated. Candidate C's single 135-second observation is below the historical 141.6-second 20% target, but no five-run median or resource comparison exists. Keep the sequential workflow as default pending comparable repeats.
