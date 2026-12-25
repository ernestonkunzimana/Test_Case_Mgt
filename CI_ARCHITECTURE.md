# CI Architecture

## Goal and constraints

Compare the existing sequential workflow with three GitHub Actions alternatives for this Node.js/MongoDB project. Preserve full test coverage, compare runtime and runner resources, and promote an alternative only when repeated runs demonstrate a reliable improvement.

The repository's existing five-run baseline has durations of 177, 188, 149, 194, and 143 seconds (median 177 seconds). Its recorded median peak RAM is 3,275 MB and median disk growth is 2,754 MB. A 20% runtime reduction would require a median at or below 141.6 seconds.

## Candidate designs

- **A — parallel unit workers:** cached dependency install, static checks, four-worker unit tests via `npm run test:unit:parallel`, then integration, E2E, and build.
- **B — changed-test selection:** map changed paths to unit, integration, and E2E jobs on pushes and pull requests; manual benchmark dispatch runs all suites.
- **C — independent split jobs:** run static/unit, integration, and Playwright E2E jobs independently with cached clean installs; run the production build only after all three pass.

Candidate C previously transferred `node_modules` between jobs. The E2E runner repeatedly failed to resolve a Next.js internal module (`instrument-module-getter`), so the dependency artifact was removed. Each job now runs `npm ci` from the lockfile; the revised workflow passed its first Actions validation.

## Available Actions evidence

These are individual observations, not a controlled five-run comparison:

| Workflow | Run | Wall time | Result | Peak RAM / disk growth |
|---|---:|---:|---|---:|
| Sequential baseline | [51764263350](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51764263350) | 164s | Success | 3,680 / 2,730 MB |
| Candidate A (legacy; unit concurrency 1) | [51767743697](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51767743697) | 236s | Success; not a valid parallel benchmark | 3,683 / 2,732 MB |
| Candidate B | [51769143334](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51769143334) | 182s | Success | Max per-job: 3,735 / 2,463 MB |
| Candidate C, original artifact transfer | [51769590701](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51769590701) | 401s | E2E failed | Not captured |
| Candidate C, original artifact transfer | [51771943271](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51771943271) | 422s | E2E failed | Not captured |

The earlier Candidate A run above completed, but its workflow invoked `test:unit`, whose package script fixes Node test concurrency at 1. The trailing Jest-style worker flags did not establish the intended parallel design, so that duration is not a valid measurement of the corrected four-worker Candidate A. The workflow now calls the repository's `test:unit:parallel` script. Candidate B's manual dispatch also explicitly runs all suites for benchmarking; push and pull-request events retain path-based selection.

Candidate B also completed successfully in 226 seconds on a different commit, so it is not directly comparable to the baseline and first candidate runs. The existing five-run baseline median remains the most reliable comparison set; none of the alternatives has five comparable runs. These observations do not establish the 20% improvement or zero-flake targets.

### Latest same-commit validation

The following workflows all passed on commit `a5cfada`:

| Workflow | Run | Wall time | Result | Peak RAM / disk growth |
|---|---:|---:|---|---:|
| Sequential baseline | [51778491587](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51778491587) | 232s | Success | 3,608 / 2,734 MB |
| Candidate B | [51778491577](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51778491577) | 149s | Success; all suites and build ran | Max per-job: 3,790 / 2,461 MB |
| Revised Candidate C (before per-job sampling) | [51778713165](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51778713165) | 135s | Success | Not sampled |

These are single observations, not repeated benchmarks. Candidate B ran all three test suites, so this run does not demonstrate savings from selective execution. The baseline and B runs overlapped; Candidate C also overlapped the baseline. Candidate C's 135-second run is below the 141.6-second historical target as a single observation, but that run had no resource sample. The current Candidate C workflow now reports per-job resource measurements.

## Decision

Keep the sequential workflow as the production default for now. The revised Candidate C has passed once and is the fastest latest observation, but one run—without resource measurements—is not enough to promote it. Candidate B also passed once on the same commit, but ran every suite. Collect at least five comparable runs per candidate before making a promotion decision.

Do not describe Candidate B as a measured winner. Its path mapper remains a candidate and must be tested for false negatives, including workflow, lockfile, shared-helper, and unmapped-path changes. Record at least five comparable runs per candidate before selecting an optimized default.

## Validation and maintenance

Run `npm run lint:ci`, `npm run frontend:typecheck`, `npm run test:unit`, `npm run test:integration`, `npm run test:e2e`, and `npm run build`. For workflow comparisons, use the same commit, Node version, runner class, cache conditions, and resource-sampling scripts. Record all results, including failures and retries, in `docs/ci-measurements.md`.
