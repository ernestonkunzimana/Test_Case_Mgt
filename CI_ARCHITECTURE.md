# CI Architecture

## Goal and constraints

Compare the existing sequential workflow with three GitHub Actions alternatives for this Node.js/MongoDB project. Preserve full test coverage, compare runtime and runner resources, and promote an alternative only when repeated runs demonstrate a reliable improvement.

The repository's existing five-run baseline has durations of 177, 188, 149, 194, and 143 seconds (median 177 seconds). Its recorded median peak RAM is 3,275 MB and median disk growth is 2,754 MB. A 20% runtime reduction would require a median at or below 141.6 seconds.

## Candidate designs

- **A — parallel unit workers:** cached dependency install, static checks, unit tests with three workers, then integration, E2E, and build.
- **B — changed-test selection:** map changed paths to unit, integration, and E2E jobs, with full-suite fallbacks for workflow/configuration and unmapped changes.
- **C — independent split jobs:** run static/unit, integration, and Playwright E2E jobs independently with cached clean installs; run the production build only after all three pass.

Candidate C previously transferred `node_modules` between jobs. The E2E runner repeatedly failed to resolve a Next.js internal module (`instrument-module-getter`), so the dependency artifact was removed. Each job now runs `npm ci` from the lockfile; the new version still needs a fresh Actions run.

## Available Actions evidence

These are individual observations, not a controlled five-run comparison:

| Workflow | Run | Wall time | Result | Peak RAM / disk growth |
|---|---:|---:|---|---:|
| Sequential baseline | [51764263350](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51764263350) | 164s | Success | 3,680 / 2,730 MB |
| Candidate A | [51767743697](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51767743697) | 236s | Success | 3,683 / 2,732 MB |
| Candidate B | [51769143334](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51769143334) | 182s | Success | Max per-job: 3,735 / 2,463 MB |
| Candidate C, original artifact transfer | [51769590701](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51769590701) | 401s | E2E failed | Not captured |
| Candidate C, original artifact transfer | [51771943271](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51771943271) | 422s | E2E failed | Not captured |

Candidate B also completed successfully in 226 seconds on a different commit, so it is not directly comparable to the baseline and first candidate runs. The existing five-run baseline median remains the most reliable comparison set; none of the alternatives has five comparable runs. These observations do not establish the 20% improvement or zero-flake targets.

## Decision

Keep the sequential workflow as the production default for now. Candidate A and the observed Candidate B runs were slower than the 164-second baseline run, and the original Candidate C failed. The revised Candidate C removes the failing dependency handoff, but must pass and be benchmarked before it can be considered for promotion.

Do not describe Candidate B as a measured winner. Its path mapper remains a candidate and must be tested for false negatives, including workflow, lockfile, shared-helper, and unmapped-path changes. Record at least five comparable runs per candidate before selecting an optimized default.

## Validation and maintenance

Run `npm run lint:ci`, `npm run frontend:typecheck`, `npm run test:unit`, `npm run test:integration`, `npm run test:e2e`, and `npm run build`. For workflow comparisons, use the same commit, Node version, runner class, cache conditions, and resource-sampling scripts. Record all results, including failures and retries, in `docs/ci-measurements.md`.
