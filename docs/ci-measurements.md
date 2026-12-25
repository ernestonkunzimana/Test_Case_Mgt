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
| Candidate A | [51767743697](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51767743697) | `59fcd2a` | 236s | 3683 MB | 2732 MB | success |
| Candidate B | [51769143334](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51769143334) | `59fcd2a` | 182s | 3735 MB | 2463 MB | success |
| Candidate C (node_modules artifact) | [51769590701](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51769590701) | `59fcd2a` | 401s | not captured | not captured | E2E failed |
| Candidate B repeat | [51771201534](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51771201534) | `f8db389` | 226s | per-job only | per-job only | success; different commit |
| Candidate C repeat (node_modules artifact) | [51771943271](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51771943271) | `59fcd2a` | 422s | not captured | not captured | E2E failed |

Candidate B's per-job maximums are reported rather than summed across separate runners. Candidate C failed because the E2E runner could not resolve Next.js `instrument-module-getter` after downloading the `node_modules` artifact. Its revised independent-install workflow has not yet been measured.
