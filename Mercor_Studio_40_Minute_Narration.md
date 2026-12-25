# Mercor Studio 40-Minute Rerecording Guide

This guide is for a **new recording** using the current Test Case Management project. Keep the already-approved Goal verbatim in Metadata.rtf, the TaskRecorder description, and the opening notes document. Its over-ten-minute premise does not match this repository's historical baseline median of 177 seconds or recent 232-second run. Disclose that evidence honestly; do not revise the Goal or claim the measured suite takes over ten minutes.

All result statements are evidence-dependent. Replace planned success language with the actual on-screen result if any check fails or is not completed; do not report a pass that the recording does not show.

Before recording, prepare a clean working copy of the numbered starting inputs, not the already-finished `main` branch. Install TaskRecorder 2.5.0 or newer. Start Accessibility Inspector and leave it running with its window hidden and its Dock indicator visible. Open `Mercor_Studio_Opening_Notes.txt` beside TaskRecorder for the first 30 seconds. Tile Chrome and IntelliJ side by side; keep overlap below 25%. Use menu commands for saves, pause about one second after clicks, narrate what/where/why, and avoid long silences or repeated undo/redo.

Use the exact paths in this guide. Candidate A and B are existing comparison inputs; do not claim that you created them during this take. Edit the actual file `.github/workflows/ci-candidate-c.yml`—do not rename it to `ci-candidate-c-split.yml`. Do not promote Candidate B: the available observations do not justify a production change.
Do not show `Metadata.rtf` during the recording. Do not use the completed `main` checkout as the starting state; use the clean input snapshot and make the documented changes on camera.

## 0:00-2:00 — Opening: goal, starting state, plan

Show `Mercor_Studio_Opening_Notes.txt` beside TaskRecorder, with the TaskRecorder window still visible. Keep both visible during the opening. The TaskRecorder description and the first paragraph of this notes file are the same approved Goal. Then begin:

"The approved task is: Evaluate and improve the CI/CD architecture of an existing Node.js application repository by diagnosing a test suite that takes over ten minutes to run, working within the disk and memory limits of the CI runners, comparing different workflow designs such as running tests in parallel, running only tests affected by code changes, and splitting tests across separate jobs, then implementing the best approach based on measured results for reliability, speed, and resource use."

"The repository's historical baseline median is 177 seconds, and a recent run took 232 seconds. That does not support the Goal's over-ten-minute premise, so I will state the mismatch and use only measured results. The current default runs lint, type checking, unit, integration, E2E, and build sequentially."

"I will compare the existing workflows, fix Candidate C's dependency-transfer failure, validate the actual result, and package the inputs, artifacts, and architecture decision. The evidence does not support promoting a candidate, so the sequential workflow remains the default."

"I will identify prior files as starting inputs, preserve the originals, and sanitize only the output copy. I will parse the workflows, run focused tests, scan for private data, and verify the ZIP contents and integrity."

## 2:00-5:00 — Load the starting inputs

In the project explorer, open the delivered input folders. Pause after each click. Say where the item is before selecting it.

"In the file explorer on the left, I am opening input 1, the root package manifest. It tells me this is an Express and Next.js application using MongoDB, Playwright, and Node's test runner. This matters because I should not describe it as a Jest/PostgreSQL project."

"Below it, input 2 is the root package lock. I will preserve it and use it for clean installs so the candidate runs use the same dependency versions."

"Input 3 is the current sequential workflow. I am opening it from the workflow input folder. It is my control case: static checks, unit, integration, browser tests, and build run in order."

"Inputs 4, 5, and 6 are the unit, integration, and E2E test folders. Input 7 is the project README. I am locating each folder from the inputs directory so the viewer can see what I began with."

"I am also loading input 8, the existing Candidate B path map, input 9, the path-mapping script, and inputs 10 through 12, the original candidate workflow files. These are prior project work, so I am identifying them as starting material rather than claiming that I created them during this recording."

"The previous recording typed a reference to a run-ci-stages composite action, but that action is not in this submitted project or its numbered inputs. I will use only files that are actually present. If a helper is needed, I will include its source as a numbered input and show it accurately."

"I am working from the clean starting copy, not the completed GitHub main branch. That prevents me from presenting already-finished work as work done during this recording."

"Inputs 13 and 14 are the earlier architecture notes and measurement table. I will compare them with the current Actions evidence and correct stale statements rather than assuming the previous decision was right."

## 5:00-9:00 — Establish the baseline

Open the default workflow and the architecture/measurement notes in separate editor tabs. Avoid covering the browser window completely when switching applications.

"In the editor, I am opening the default CI workflow. At the top, I check its triggers, permissions, Node version, and environment. Then I follow the jobs from install through build. This gives me the control architecture before I compare candidates."

"In the browser, I am opening the Actions run list for this repository. The project has five previously recorded baseline durations: 177, 188, 149, 194, and 143 seconds. Their median is 177 seconds. The historical resource summary reports 3,275 megabytes median peak RAM and 2,754 megabytes median disk growth."

"I am opening the latest sequential baseline details. Run 51778491587 succeeded in 232 seconds, with 3,608 megabytes peak RAM and 2,734 megabytes disk growth. An earlier run on another commit took 164 seconds. I will keep each observation attached to its commit and will not merge unlike runs into a new median."

"The one-run result is useful for context, but it is not proof of a stable trend. Runner load, cache state, and test retries can change a single measurement."

"In the measurement notes, I am checking whether stage times, resource use, and failures are all recorded. If a metric is missing, I will say it is missing instead of estimating it from a chart."

"I am documenting the acceptance threshold. Twenty percent below 177 seconds is 141.6 seconds. A candidate needs five comparable runs, preserved coverage, and no unexplained flakes before I recommend it."

## 9:00-13:00 — Candidate A: parallel unit tests

Open Candidate A workflow and its GitHub Actions run in the browser.

"I am opening the Candidate A workflow in the editor. Candidate A keeps most of the sequence but runs the unit suite with the repository's four-worker `test:unit:parallel` script and npm caching."

"I follow the setup-node block. Its cache key is tied to package-lock.json, which makes the dependency cache follow the locked dependency graph."

"I am checking the test command against package.json. The earlier workflow appended Jest-style worker flags to `test:unit`, whose script fixes Node test concurrency at one; that old 236-second run is not a valid parallel-candidate measurement. The corrected workflow calls the existing `test:unit:parallel` script, which I verified locally with 203 passing tests."

"In Actions, I am opening the new Candidate A run from this commit. I will read the actual unit-test command, test count, total duration, and resource report from this run. I will keep the older 236-second result labeled as the legacy serial-command run."

"This new run is one observation, not a controlled five-run comparison. I will record its SHA and real job results without claiming Candidate A is always faster or slower."

"I am noting that parallelizing one small test stage may not offset the serial integration, E2E, and build stages. The decision is to keep Candidate A as a benchmark artifact, not the default."

## 13:00-18:00 — Candidate B: selective test mapping

Open the Candidate B workflow, mapper script, selection map, and mapper test.

"I am opening Candidate B in the editor. The analyze job computes changed paths and the mapper selects the test layers. The unit, integration, and E2E jobs read the outputs from that analysis."

"For push and pull-request events, Candidate B remains selective and uses the reviewed path map. For a manual benchmark dispatch, the workflow explicitly enables unit, integration, and E2E, so the benchmark runs every suite and can be compared fairly with A and C."

"In the adjacent editor tab, I am opening the selection map. It classifies source paths by which test layers may be affected. I am checking that broad changes, workflow changes, dependency changes, and unknown paths fall back conservatively."

"Next I open the mapper script and its unit test. The mapper is a safety boundary: a false negative could suppress a needed test. That makes its fallback behavior more important than saving a few minutes."

"I am checking the latest same-commit Candidate B run, 51778491577. It succeeded in 149 seconds. Its unit, integration, E2E, and build jobs all ran, so this run does not demonstrate selective-test savings. The maximum per-job peak was 3,790 megabytes of RAM and 2,461 megabytes of disk growth; I do not add resource values from separate runners."

"This is one successful observation on the same commit as the 232-second baseline, but both workflows overlapped. A prior Candidate B run took 182 seconds on another commit, and a repeat took 226 seconds on a different commit. These are not five controlled repeats."

"Candidate B may save time when a change affects only one suite, but this run ran every suite and did not demonstrate that benefit. I am keeping it as candidate configuration, not promoting it as the production default."

"I am checking whether all test jobs ran in the successful Actions run. If they all ran, I will say that this event did not demonstrate selective skipping. I will not claim a selected subset unless the job list shows it."

## 18:00-23:00 — Candidate C: diagnose the failure

Open Candidate C runs 51769590701 and 51771943271 and their failing E2E logs, then open revised run 51778713165.

"I am opening the two failing Candidate C runs. This design splits unit, integration, E2E, and build work into separate jobs and originally uploaded node_modules from one job for downstream jobs."

"In the log for the E2E job, I am locating the repeated Next.js error: the web server cannot resolve instrument-module-getter. I am checking the exact message, not guessing that this is just a missing browser."

"The unit and integration jobs succeeded, but E2E failed after downloading the dependency artifact. The build was skipped because its required job failed."

"The revised Candidate C previously passed once as run 51778713165 on commit a5cfada, finishing in 135 seconds, but its resource metrics were not sampled. This is only historical context. The corrected workflow now samples each independent runner; I will record the new run's unit, integration, E2E, and build results and each available resource report."

"A second run failed in the same way. These are two observed failures, not one random timeout."

"The important engineering point is that a node_modules directory is not a portable build artifact in this setup. Package symlinks and platform-specific module contents can be altered when the directory is archived and restored."

"I am checking the Playwright browser setup separately. Candidate C also needs an explicit Chromium installation in its own E2E runner. A browser install in another job does not carry over to a fresh runner."

"The trade-off is now clear: job isolation can improve parallelism, but sharing an unsafe dependency directory can break runtime resolution. I will replace the artifact handoff with clean lockfile installs, use the npm cache to avoid repeated network downloads, run the test jobs independently, and sample resources separately on each runner."

## 23:00-29:00 — Fix Candidate C safely

Open input 12 and `.github/workflows/ci-candidate-c.yml` in the clean working copy. Use the complete paste-ready file in Appendix B. Explain the purpose before pasting, then inspect the resulting jobs on screen. Do not type into a new `ci-candidate-c-split.yml` file.

"I am replacing the Candidate C workflow from input 12. I am removing the node_modules artifact upload and downloads because the E2E runner could not resolve a Next.js internal module after transfer."

"I am removing the download-artifact steps from integration, E2E, and build. Each runner will check out the same source and install from the same package lock."

"In the unit job, I am enabling setup-node's npm cache with package-lock.json as the cache dependency. I am using npm ci with the audit and funding output disabled, so installs remain lockfile-based and concise."

"I am adding the same Node version and npm cache setup to the integration job, followed by a clean npm ci and the integration test script."

"I am doing the same for E2E. Because browser binaries are runner-local, I am explicitly installing Playwright Chromium in this E2E job before the test command."

"These three test jobs have no dependency on one another, so GitHub can run them in parallel. The build job depends on all three. That means a failure blocks the build, but a slow unit test no longer prevents integration and E2E from starting."

"I am verifying the dependencies now: only the build job has needs for unit, integration, and E2E. There is no node_modules artifact path left."

"I am checking timeout settings and the E2E login attempt limits. I preserve the established project limits and do not relax production auth policy to make tests pass."

"I am using the existing versioned actions and the repository's package lock. I am not adding new dependencies or a custom abstraction for this workflow."

## 29:00-32:00 — Safe CI values and documentation

Open the default and candidate A/B workflows, then README and CI_ARCHITECTURE.

"I am replacing the fixed CI-only secret-like values with optional GitHub Actions secrets and clearly labeled test-only fallbacks. The fallback values are not production credentials. A real deployment secret is not written into the repository."

"I am applying the same convention consistently in the default, A, B, and C workflows. Consistent variable names make the jobs easier to review, while the safe test fallback keeps CI runnable when repository secrets are absent."

"In README, I am correcting the three candidate descriptions. If the clean starting copy still has the obsolete trailing task notes, I remove only that section. The exact replacement lines are in Appendix C; the rest of the README stays unchanged."

"I am updating the CI architecture documentation with run IDs, durations, outcomes, and resource values where measured. Candidate C is fastest in one latest observation, but its resources were not sampled and the runs overlap. I am keeping the sequential default until comparable repeats establish a reliable improvement."

"The previous Candidate C run passed all four jobs, but it is an input observation, not a run created during this take. It has no resource report. I will not present it as proof of a stable performance or resource win."

"I am noting that the Candidate B map remains a candidate, not the active production workflow. It needs false-negative probes and five comparable runs before a promotion decision."

## 32:00-34:30 — Focused validation

Run local tests and inspect YAML syntax.

"I am running the unit test command from the project scripts. This validates the existing mapper and application helpers. I am watching the result count and failures rather than inferring coverage from the number of files."

"I am running lint and frontend type checking next. These checks ensure the documentation and workflow edits did not accidentally modify source code or break project types."

"I am parsing the default and all three candidate YAML files. A parser confirms YAML structure; it does not prove every GitHub Actions expression is valid, so I also inspect the needs, outputs, conditions, action versions, and secret expressions."

"I am searching for the obsolete model: selective typo and for the old fixed secret strings. I also scan the project copy for personal emails and the employer-specific domain."

"The earlier Candidate C failures remain in the benchmark record. Before dispatching, I am checking that the workflow on the selected GitHub ref matches the file in the editor and recording that commit SHA. A workflow_dispatch run validates only the remote ref it runs; if the code differs, I will not describe that run as validation of my local edit. I will write the run ID, duration, and conclusion only after they appear in Actions."

"I am recording the test results exactly as displayed. A YAML parse and unit test pass are not the same as a successful full GitHub Actions run."

## 34:30-36:30 — Build and verify the Project Dawn archive

Create or open the staging folder, then copy the numbered items. Narrate every file role.

"I am creating the folder named Deliverables at the root of the archive. This is the folder name required by the upload checker; I am not putting a staging_deliverables directory around it."

"Input 1 is package.json, input 2 is package-lock.json, input 3 is the starting sequential workflow, and inputs 4 through 6 are the unit, integration, and E2E test folders. Input 7 is the README."

"Inputs 8 and 9 show the pre-existing Candidate B selection map and mapper script. Inputs 10 through 12 are the original candidate workflow files. Inputs 13 and 14 contain earlier architecture and benchmark context. I am listing prior work as prior work, not as something created during this recording."

"Artifact 1 is the baseline and candidate run log. Artifacts 2 and 3 are the preserved Candidate A and B inputs; artifact 4 is the revised Candidate C. Artifact 5 is the comparison, including the new Candidate C run only after its real result is visible."

"Final output 1 is the complete sanitized project, including `.github/workflows/ci.yml` and all candidate workflows. Final output 2 is the architecture decision. Final output 3 is the existing selection map."

"I am copying the source project without .git, node_modules, .next caches, session folders, .DS_Store, or .env files. I am replacing only known example credentials and employer identifiers in the submission copy, not altering the original source inputs."

"I am creating the archive from inside `staging_deliverables`, so the top-level path in the ZIP is `Deliverables/`, not `staging_deliverables/Deliverables/`."

"I am testing the ZIP with the archive integrity command, listing its contents, and checking that final output 1 includes `.github/workflows/ci.yml` and all three candidate workflow files."

## 36:30-40:00 — Review and epilogue

Review the final archive contents on camera, then deliver a 3–4 minute reflection. Do not open TaskRecorder until the reflection is complete.

"I have checked the archive against the numbered file list. The inputs retain their extensions, the final project contains `.github` and the default workflow, excluded environment and dependency files are absent, and the ZIP integrity check passed. I recorded the new Candidate C Actions result in artifact 1 and artifact 5 using the values shown on screen. The YAML parser and local checks returned the results I showed; those checks are not substitutes for the full Actions run."

"My engineering decision is to keep the sequential workflow as the production default. The historical baseline median is 177 seconds, and the latest baseline observation took 232 seconds. Candidate B took 149 seconds with all test suites and the build running. Revised Candidate C took 135 seconds once, below the 141.6-second target for a 20 percent reduction. That is a promising observation, but it is not proof of a repeatable improvement: the runs overlapped, Candidate C has no resource sample, and no candidate has five comparable runs."

"The change to Candidate C addresses the observed failure rather than optimizing by intuition. Its earlier design transferred `node_modules` between isolated runners, after which E2E could not resolve a Next.js internal module. The revised workflow installs from the same lockfile on each runner, uses npm's cache to reduce repeated downloads, and installs Chromium where the browser tests execute. The unit, integration, and E2E jobs can start independently, while the production build waits for all three. This keeps the coverage gate intact while allowing concurrency."

"Candidate A and Candidate B remain comparison inputs, not production winners. Candidate B may save time when a change affects only one test layer, but its latest successful run ran every suite. Before trusting the mapper to skip work, I would test false-negative cases for workflow files, dependencies, shared helpers, and unknown paths. Candidate C also needs repeated runs and resource sampling. A fair next comparison would use the same commit, runner class, cache conditions, and measurement scripts for at least five trials per candidate, then compare medians, resource use, and failures."

"Until that evidence exists, keeping the sequential workflow is the lower-risk choice. It avoids changing production behavior based on one fast run, while preserving both candidates and the recorded failure history for future review. The package includes the implementation and the evidence needed to understand the decision; it does not claim a stable 20 percent improvement or a zero-flake result."

"That concludes my review. I have completed the reflection while recording. I will now bring TaskRecorder forward and stop the recording."

## Exact edit sheet (reference while recording)

Use these blocks for the edits described above. Paste one block at a time, inspect it in the editor, and narrate the file name, screen location, and reason. Do not use Command+S or repeated undo. The run ID and duration of the new Candidate C run are unknowable until Actions finishes; replace the marked fields with the values visible on screen.

### A. Workflow secret lines

In each of `.github/workflows/ci.yml`, `.github/workflows/ci-candidate-a.yml`, and `.github/workflows/ci-candidate-b.yml`, replace the two existing CI test-value lines under `env:` with:

```yaml
  JWT_SECRET: ${{ secrets.CI_JWT_SECRET || 'ci-test-placeholder-secret-minimum-32-chars' }}
  JIRA_VAULT_SECRET: ${{ secrets.CI_JIRA_VAULT_SECRET || 'ci-test-placeholder-vault-key-1234567890' }}
```

Short narration: "In the workflow environment block near the top, I am replacing fixed CI-only values with optional repository secrets and safe test fallbacks. These are test values, not production credentials."

Candidate A must invoke the existing four-worker Node test script. Replace its unit-test step with:

```yaml
      - name: Unit tests (4 workers)
        timeout-minutes: 8
        env:
          NODE_ENV: test
        run: npm run test:unit:parallel
```

Candidate B should keep path selection for push and pull-request events, but a manual benchmark dispatch must run every suite. Use this analysis-job selection logic:

```yaml
      - id: diff
        if: github.event_name != 'workflow_dispatch'
        run: |
          BASE="${{ github.event.pull_request.base.sha || github.event.before }}"
          [ -z "$BASE" ] || [[ "$BASE" =~ ^0+$ ]] && BASE="HEAD~1"
          git diff --name-only "$BASE" HEAD > changed-files.txt

      - id: map
        run: |
          if [[ "$GITHUB_EVENT_NAME" == "workflow_dispatch" ]]; then
            printf 'unit=true\nintegration=true\ne2e=true\n' >> "$GITHUB_OUTPUT"
            echo "Manual benchmark dispatch: all test suites enabled." >> "$GITHUB_STEP_SUMMARY"
          else
            node .github/scripts/map-changes-to-tests.js changed-files.txt
          fi
      - name: Summarize selected suites
        run: |
          {
            echo "### Test selection"
            echo "- Unit: ${{ steps.map.outputs.unit }}"
            echo "- Integration: ${{ steps.map.outputs.integration }}"
            echo "- E2E: ${{ steps.map.outputs.e2e }}"
          } >> "$GITHUB_STEP_SUMMARY"
```

### B. Complete `.github/workflows/ci-candidate-c.yml`

Replace the contents of the actual file named `.github/workflows/ci-candidate-c.yml` with this complete workflow. Keep this exact filename; do not create `ci-candidate-c-split.yml`.

```yaml
name: CI Candidate C (Independent Split Jobs)

on:
  workflow_dispatch:

permissions:
  actions: read
  contents: read

env:
  CI: "true"
  NODE_OPTIONS: "--max-old-space-size=2048"
  JWT_SECRET: ${{ secrets.CI_JWT_SECRET || 'ci-test-placeholder-secret-minimum-32-chars' }}
  JIRA_VAULT_SECRET: ${{ secrets.CI_JIRA_VAULT_SECRET || 'ci-test-placeholder-vault-key-1234567890' }}

jobs:
  unit:
    name: Static Checks and Unit Tests
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: 22
          cache: npm
          cache-dependency-path: package-lock.json

      - name: Start resource sampler
        id: resource_sampler
        run: nohup bash scripts/sample-resources.sh /tmp/res.csv >/dev/null 2>&1 &
      - name: Install dependencies
        run: npm ci --prefer-offline --no-audit --no-fund
      - name: Lint & Typecheck
        run: |
          npm run lint:ci
          npm run frontend:typecheck
      - name: Unit tests
        run: npm run test:unit
      - name: Report peak resources
        if: always() && steps.resource_sampler.outcome == 'success'
        run: |
          echo "### Unit runner resources" >> "$GITHUB_STEP_SUMMARY"
          bash scripts/report-peaks.sh /tmp/res.csv | tee -a "$GITHUB_STEP_SUMMARY"

  integration:
    name: Integration Tests
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: 22
          cache: npm
          cache-dependency-path: package-lock.json

      - name: Start resource sampler
        id: resource_sampler
        run: nohup bash scripts/sample-resources.sh /tmp/res.csv >/dev/null 2>&1 &
      - name: Install dependencies
        run: npm ci --prefer-offline --no-audit --no-fund
      - name: Integration tests
        run: npm run test:integration
      - name: Report peak resources
        if: always() && steps.resource_sampler.outcome == 'success'
        run: |
          echo "### Integration runner resources" >> "$GITHUB_STEP_SUMMARY"
          bash scripts/report-peaks.sh /tmp/res.csv | tee -a "$GITHUB_STEP_SUMMARY"

  e2e:
    name: Playwright E2E Tests
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: 22
          cache: npm
          cache-dependency-path: package-lock.json

      - name: Start resource sampler
        id: resource_sampler
        run: nohup bash scripts/sample-resources.sh /tmp/res.csv >/dev/null 2>&1 &
      - name: Install dependencies
        run: npm ci --prefer-offline --no-audit --no-fund
      - name: Install Playwright Chromium
        run: npx playwright install --with-deps chromium
      - name: E2E tests
        timeout-minutes: 15
        env:
          AUTH_LOGIN_ATTEMPT_LIMIT_MAX_PER_EMAIL: "10000"
          AUTH_LOGIN_ATTEMPT_LIMIT_MAX_PER_IP: "10000"
        run: npm run test:e2e
      - name: Report peak resources
        if: always() && steps.resource_sampler.outcome == 'success'
        run: |
          echo "### E2E runner resources" >> "$GITHUB_STEP_SUMMARY"
          bash scripts/report-peaks.sh /tmp/res.csv | tee -a "$GITHUB_STEP_SUMMARY"

  build:
    name: Job 4 - Production Build
    needs: [unit, integration, e2e]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: 22
          cache: npm
          cache-dependency-path: package-lock.json

      - name: Start resource sampler
        id: resource_sampler
        run: nohup bash scripts/sample-resources.sh /tmp/res.csv >/dev/null 2>&1 &
      - name: Install dependencies
        run: npm ci --prefer-offline --no-audit --no-fund
      - name: Build
        run: npm run build
      - name: Report peak resources
        if: always() && steps.resource_sampler.outcome == 'success'
        run: |
          echo "### Build runner resources" >> "$GITHUB_STEP_SUMMARY"
          bash scripts/report-peaks.sh /tmp/res.csv | tee -a "$GITHUB_STEP_SUMMARY"
```

Short narration: "I am giving each test job a clean lockfile install instead of transferring `node_modules`; the E2E job installs Chromium on its own runner. Only the build waits for all three test jobs, so the test jobs can start independently."

### C. README edits

In `README.md`, replace the three candidate bullets with these exact lines:

```markdown
  - **Candidate A** ([`.github/workflows/ci-candidate-a.yml`](.github/workflows/ci-candidate-a.yml)): cached install and three-worker unit tests, followed by integration, E2E, and build.
  - **Candidate B** ([`.github/workflows/ci-candidate-b.yml`](.github/workflows/ci-candidate-b.yml)): maps changed paths with [`.github/scripts/map-changes-to-tests.js`](.github/scripts/map-changes-to-tests.js) and [`.github/test-selection-map.json`](.github/test-selection-map.json), then runs selected test layers.
  - **Candidate C** ([`.github/workflows/ci-candidate-c.yml`](.github/workflows/ci-candidate-c.yml)): runs static/unit, integration, and E2E jobs independently with cached clean installs; the build waits for all three.
```

If the clean starting copy has the obsolete trailing section beginning at the `Todo` heading, remove only that heading and the text after it. Do not delete preceding project documentation. Leave all other `README.md` sections unchanged.

Short narration: "I am correcting only the CI candidate descriptions and, if present, removing stale task notes. The actual workflow files and test scripts remain the source of truth."

### D. Exact benchmark text for `docs/ci-measurements.md`

Keep the historical baseline table from input 14. Append this block:

```markdown
## Candidate observations

These individual GitHub Actions runs are not a five-run candidate comparison. The 20% target based on the historical 177s median is 141.6s or less.

| Workflow | Run | Commit | Total | Peak RAM | Peak disk delta | Result |
| :-- | --: | :-- | --: | --: | --: | :-- |
| Sequential baseline | [51764263350](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51764263350) | `59fcd2a` | 164s | 3680 MB | 2730 MB | success |
| Candidate A (legacy; unit concurrency 1) | [51767743697](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51767743697) | `59fcd2a` | 236s | 3683 MB | 2732 MB | success; not a valid parallel benchmark |
| Candidate B | [51769143334](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51769143334) | `59fcd2a` | 182s | 3735 MB | 2463 MB | success |
| Candidate C (node_modules artifact) | [51769590701](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51769590701) | `59fcd2a` | 401s | not captured | not captured | E2E failed |
| Candidate B repeat | [51771201534](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51771201534) | `f8db389` | 226s | per-job only | per-job only | success; different commit |
| Candidate C repeat (node_modules artifact) | [51771943271](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51771943271) | `59fcd2a` | 422s | not captured | not captured | E2E failed |

Latest validation on commit `a5cfada`:

| Workflow | Run | Wall time | Peak RAM | Peak disk delta | Result |
| :-- | --: | --: | --: | --: | :-- |
| Sequential baseline | [51778491587](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51778491587) | 232s | 3608 MB | 2734 MB | success |
| Candidate B | [51778491577](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51778491577) | 149s | max per-job 3790 MB | max per-job 2461 MB | success; all test suites and build ran |
| Revised Candidate C | [51778713165](https://github.com/ernestonkunzimana/Test_Case_Mgt/actions/runs/51778713165) | 135s | not sampled | not sampled | success |

Candidate C's independent-install workflow now passes once, resolving the earlier E2E dependency-transfer failure. The latest observations share a commit but are not controlled repeated trials: the baseline and Candidate B overlapped, and Candidate C overlapped the baseline. Candidate B ran unit, integration, E2E, and build, so selective test savings were not demonstrated. Candidate C's single 135-second observation is below the historical 141.6-second 20% target, but no five-run median or resource comparison exists. Keep the sequential workflow as default pending comparable repeats.
```

Short narration: "I am recording the run IDs, commit, duration, and resource metrics exactly as the Actions pages show them. The new Candidate C run is not known yet, so I will append its actual values only after that run completes."

### E. `artifact 1.txt` and `artifact 5.json`

When creating these files from the clean starting inputs, use the complete text below. Run 51778713165 is prior evidence, not a run created during this recording. After the new dispatch finishes, replace the `RECORDED_VALIDATION` line and JSON `recorded_validation` nulls with actual Actions values.

```text
Baseline and candidate runner timing evidence

Historical baseline (five successful runs):
Durations: 177s, 188s, 149s, 194s, 143s
Median duration: 177s
Median peak RAM: 3275 MB
Median peak disk growth: 2754 MB
Result: 5/5 successful

Recent individual Actions runs (not a controlled five-run candidate comparison):
Sequential baseline, run 51764263350, commit 59fcd2a: 164s, success, 3680 MB peak RAM, 2730 MB disk growth.
Candidate A, run 51767743697, commit 59fcd2a: 236s, success, 3683 MB peak RAM, 2732 MB disk growth.
Candidate B, run 51769143334, commit 59fcd2a: 182s, success, max per-job 3735 MB RAM and 2463 MB disk growth.
Candidate C with node_modules artifact, run 51769590701, commit 59fcd2a: 401s, E2E failed.
Candidate B repeat, run 51771201534, commit f8db389: 226s, success, different commit and not directly comparable.
Candidate C with node_modules artifact, run 51771943271, commit 59fcd2a: 422s, E2E failed.

Candidate C failure: the E2E web server could not resolve Next.js internal module instrument-module-getter after node_modules was downloaded from another runner. The revised Candidate C uses an independent cached npm install in each job and passed its first Actions validation.

The earlier Candidate A run completed, but its `test:unit` command fixes Node test concurrency at 1. The corrected workflow now calls `npm run test:unit:parallel`; the old 236-second result is retained as legacy history, not evidence for the four-worker design.

Decision: keep the sequential workflow as default. Candidate C met the historical 141.6s target once, but no candidate has five comparable runs or demonstrates a stable performance improvement.

Historical source run IDs:
49104596653
49104587819
49104578732
49104568887
49104558866

Latest validation on the same commit (a5cfada):
Sequential baseline, run 51778491587: 232s, success, 3608 MB peak RAM, 2734 MB disk growth.
Candidate B, run 51778491577: 149s, success; unit, integration, E2E, and build all ran. Maximum per-job resource use: 3790 MB RAM and 2461 MB disk growth.
Revised Candidate C, run 51778713165: 135s, success; resource sampling was not configured.
The baseline and Candidate B runs overlapped; Candidate C also overlapped the baseline. These are single observations, not controlled repeated benchmarks. Candidate C's 135s is below the 141.6s threshold once, but no stable median or resource comparison is established. Keep the sequential workflow as default pending comparable repeats.

RECORDED_VALIDATION: Candidate C, run [enter actual run ID], commit [enter actual SHA]: [enter actual seconds]s, [success/failure]; resource metrics [enter actual values or "not sampled"].
```

Create `artifact 5.json` with this complete valid JSON. After the new run finishes, replace the `null` values under `recorded_validation` with the actual run ID, commit, duration, and result. Keep resource metrics `null` if they were not sampled.

```json
{
  "baseline": {
    "historical_runs_seconds": [177, 188, 149, 194, 143],
    "historical_median_seconds": 177,
    "historical_median_peak_ram_mb": 3275,
    "historical_median_disk_growth_mb": 2754,
    "recent_run": {
      "id": 51778491587,
      "commit": "a5cfada",
      "duration_seconds": 232,
      "result": "success",
      "peak_ram_mb": 3608,
      "disk_growth_mb": 2734
    }
  },
  "candidates": {
    "A": {
      "run_id": 51767743697,
      "commit": "59fcd2a",
      "duration_seconds": 236,
      "result": "success",
      "peak_ram_mb": 3683,
      "disk_growth_mb": 2732
    },
    "B": {
      "run_id": 51769143334,
      "commit": "59fcd2a",
      "duration_seconds": 182,
      "result": "success",
      "max_per_job_peak_ram_mb": 3735,
      "max_per_job_disk_growth_mb": 2463,
      "repeat": {
        "run_id": 51771201534,
        "commit": "f8db389",
        "duration_seconds": 226,
        "result": "success",
        "comparable": false
      },
      "latest_run": {
        "run_id": 51778491577,
        "commit": "a5cfada",
        "duration_seconds": 149,
        "result": "success",
        "all_test_suites_ran": true,
        "max_per_job_peak_ram_mb": 3790,
        "max_per_job_disk_growth_mb": 2461
      }
    },
    "C": {
      "original_artifact_transfer_runs": [
        {
          "run_id": 51769590701,
          "commit": "59fcd2a",
          "duration_seconds": 401,
          "result": "e2e_failed"
        },
        {
          "run_id": 51771943271,
          "commit": "59fcd2a",
          "duration_seconds": 422,
          "result": "e2e_failed"
        }
      ],
      "revised_run": {
        "run_id": 51778713165,
        "commit": "a5cfada",
        "duration_seconds": 135,
        "result": "success",
        "resource_metrics": null
      },
      "failure": "Next.js instrument-module-getter could not be resolved in the E2E runner after the node_modules artifact download.",
      "revised_workflow": "Independent lockfile installs with npm cache; passed first Actions validation.",
      "recorded_validation": {
        "run_id": null,
        "commit": null,
        "duration_seconds": null,
        "result": null,
        "resource_metrics": null
      }
    }
  },
  "comparison": {
    "historical_target_seconds_at_20_percent_reduction": 141.6,
    "five_comparable_candidate_runs_available": false,
    "zero_flake_target_verified": false,
    "promoted_candidate": null,
    "production_default": "sequential baseline",
    "latest_same_commit_runs": ["51778491587", "51778491577", "51778713165"],
    "controlled_comparison": false,
    "reason": "Revised C passed once at 135 seconds, but has no resource sample or comparable repeats; B ran all suites and the observed runs overlapped. No candidate has a reliable five-run performance or resource comparison."
  }
}
```

The template is intentionally incomplete until the new run finishes. Do not upload it with bracketed values or invented metrics.

Short narration: "I am adding the result from the new run, not reusing the previous run as if it happened now. I leave resource values null because this workflow did not sample them."

### F. Complete `CI_ARCHITECTURE.md`

Replace `CI_ARCHITECTURE.md` with this complete report. The separate new-run values remain in `docs/ci-measurements.md` and the artifacts; do not insert invented values here.

```markdown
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
```

Short narration: "This report records the observed designs and results, then keeps the sequential default because the candidates lack repeated, comparable evidence."

### G. Exact output and ZIP steps

Copy Candidate A and B into `artifact 2.yml` and `artifact 3.yml`; copy the revised C file into `artifact 4.yml`. Copy the complete project into `final output 1/`, including `.github`; copy `CI_ARCHITECTURE.md` to `final output 2.md` and the existing selection map to `final output 3.json`. Preserve input files as numbered starting versions.

From the `staging_deliverables` directory, run:

```sh
zip -r ../Deliverables.zip Deliverables -x '*/.DS_Store' '*/.git/*' '*/.env*'
unzip -tq ../Deliverables.zip
unzip -Z1 ../Deliverables.zip | grep 'final output 1/.github/workflows/'
```

The final grep must show `ci.yml` and all three `ci-candidate-*.yml` files. Check the ZIP root is only `Deliverables/` before uploading.

Short narration: "The output folder contains the exact workflow files I edited, including the hidden `.github` directory. I am testing the archive and confirming those four workflow paths before I finish."
