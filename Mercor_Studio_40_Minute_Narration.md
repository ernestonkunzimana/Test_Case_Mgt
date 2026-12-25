# Mercor Studio 40-Minute Narration Script

Use this script as a spoken guide. Keep a natural pace and pause about one second after each click. Do not read the script mechanically.

## 0:00-2:00 - Opening task, input, and plan

"Hello. This is a CI/CD architecture task for my Test Case Management repository. My goal is to evaluate the existing GitHub Actions workflow, compare three candidate architectures, keep test coverage intact, select the winning design, promote it to the final workflow, and prepare a clean Dawn deliverable. I am Ernesto Nkunzimana, and I am working with my own repository from the browser and a code editor."

"Before changing anything, I am going to show the starting input in the repository. The main input is the existing workflow in .github/workflows/ci.yml. It currently performs linting, type checking, unit tests, integration tests, Playwright E2E tests, and a production build in separate sequential stages. I will keep this as input 1 and preserve it unchanged."

"The second input is my pre-recording task notes. They define three design choices: Candidate A with parallel unit tests and shared npm caching, Candidate B with change-based test selection, and Candidate C with split jobs and dependency artifacts. They also require validation, five-run benchmarking where possible, privacy cleanup, and the Project Dawn folder and ZIP naming."

"My plan has four phases. First, I will establish the baseline and inspect the existing workflow. Second, I will implement and compare the three candidates. Third, I will review resource use and selection risk, promote the strongest candidate, and rerun the focused validation. Finally, I will prepare the final output folder, verify every workflow file, scan for sensitive data, create Deliverables.zip, and review the result on camera."

"I am now opening the repository input files at the project root. I will not use pre-done deliverables as the starting point. I am loading the existing repository, then the workflow and benchmark notes, from an empty project window."

## 2:00-5:00 - Baseline and repository orientation

"In the project explorer, I am locating .github/workflows/ci.yml. This is the current full workflow. I open it in the editor so that every stage and condition is visible."

"I explain why I am reading this file first. It establishes the implementation, not just the documentation. If the workflow itself omits a cache, health check, or fallback, the benchmark result could be misleading. I am checking the jobs, triggers, setup-node version, dependency installation, test scripts, and build stage."

"In the workflow, I see the Node 22 setup, sequential Lint, Type Check, Unit, Integration, E2E, and Build stages, plus resource sampling. I am not changing these baseline stages during inspection. The baseline evidence is also recorded in docs/ci-measurements.md and runs-baseline.txt."

"On the project root, I open docs/ci-measurements.md. I am using this file to understand how many runs exist, which values are verified, and whether there is enough evidence for a decision."

"The baseline has five successful runs. The median duration is 177 seconds, peak RAM is 3275 MB, peak disk is 2754 MB, and the median stage durations are 15 seconds for install, 15 seconds for lint and type checking, 6 seconds for unit tests, 44 seconds for integration tests, 51 seconds for E2E, and 11 seconds for build."

"This matters because the project needs at least a 20 percent duration reduction. With a 177-second baseline, that target would need a median below approximately 142 seconds. I will keep this threshold in mind and avoid calling a design a winner until it has evidence."

"I also open CI_ARCHITECTURE.md. It documents candidate designs and the verification gaps. I am checking whether the repository claims are supported by artifacts."

"One judgment call is to separate measured evidence from intended design. Less experienced work might label Candidate B as proven because it is designed to skip tests. I am instead marking the architecture as selected only when evidence exists and explicitly recording that candidate timing may still be pending."

## 5:00-8:00 - Candidate A

"I am now opening the Candidate A workflow in .github/workflows/ci-candidate-a.yml. Candidate A uses 4-worker unit tests with a shared dependency installation and npm cache."

"I open the workflow settings near the top. The reason for this candidate is straightforward: unit tests are one of the shorter stages, but running them on four workers could improve CPU utilization without splitting every test type across different machines."

"I inspect the setup-node action. The cache dependency path is package-lock.json, so the cache key is based on the lock file. This prevents an uncontrolled dependency graph and gives repeatable installs."

"I inspect the unit-test command. It invokes the project unit script with worker settings. I verify this project script already supports Node test execution and does not accidentally add an unsupported option."

"I am not relying on a single candidate file. I also inspect package.json at the project root to confirm that the unit script actually invokes the test files."

"The root script uses the repository test helper and Node's test runner. The four-worker setting is candidate-specific and should remain isolated from the final default until benchmarked."

"I close Candidate A and move to Candidate B. The reason for this order is to keep the comparison evidence separate. Candidate A optimizes execution, Candidate B optimizes scope, and Candidate C optimizes isolation."

## 8:00-12:00 - Candidate B and change mapping

"I open .github/workflows/ci-candidate-b.yml in the editor. Candidate B starts with a changed-file analysis job. This job calculates a diff, maps changed paths to test layers, and emits unit, integration, and E2E flags."

"I open .github/scripts/map-changes-to-tests.js next to the workflow. I inspect it to verify what it does with lock files, workflows, unmapped paths, and test configuration."

"The selection mapper is the highest-risk part of this design. If it misses a dependency, a relevant test job could be skipped. For that reason, I look for a conservative full-suite fallback."

"I open .github/test-selection-map.json. It maps source areas to test layers. I compare the map with the repository structure and tests. An experienced engineer will treat this as a behavior-sensitive allowlist, not an optimization cache."

"I inspect the CI change-selection unit test at tests/unit/ci-change-selection.test.js. It verifies mapping behavior. This test matters because a UI or utility change could require both unit and integration coverage."

"A judgment call here is to retain the full-suite fallback for lockfile changes, workflow changes, and unmapped paths. A less experienced person might optimize every line and allow unmapped paths to skip tests. That can create false negatives."

"Another judgment call is to keep build enabled as a final gate rather than skipping it during selective runs. A source change should not reach a merge if the production build has not been checked."

"I inspect the workflow outputs. The analyze job exposes unit, integration, and E2E flags. The unit, integration, and E2E jobs read those outputs. The build job depends on those test jobs and is guarded against cancellation and failure."

"I note one implementation detail: optional test jobs are skipped by the if condition. The build condition must still produce safe behavior when all test jobs are skipped."

"For a stronger implementation, I would add mapper tests for every high-risk path and a periodic full-suite run. I am not inventing benchmark evidence here; I am recording the design and its risk."

## 12:00-16:00 - Candidate C

"I open .github/workflows/ci-candidate-c.yml. Candidate C creates separate unit, integration, E2E, and build jobs."

"The unit job installs dependencies, runs static checks and unit tests, then uploads node_modules as an artifact. Integration and E2E jobs download that artifact. The build job runs after E2E."

"I inspect the artifact name and path. The unit job uses node-modules-bundle and the downstream jobs download the same name into node_modules."

"The potential benefit is isolation and stage-specific failure boundaries. The potential cost is artifact transfer and storage."

"I notice that uploading node_modules can be large and slow. In GitHub Actions, a dependency archive may be more costly than reinstalling dependencies with a cache. The candidate also requires permissions and artifact reliability."

"I inspect retention-days. One day is enough for an individual run and limits storage. I also verify that the final build has a dependency artifact before running."

"I check for node_modules permission issues and cross-job consistency. I would consider tar and permission-preserving transport or isolated installs instead of directly sharing the directory. The workflow should not assume an environment artifact is portable between runner instances."

"My judgment call is not to call Candidate C the winner automatically. Job isolation is not the same as end-to-end speed. A large node_modules artifact can erase the benefit of parallel stages."

"I return to CI_ARCHITECTURE.md and verify that the recorded Candidate C limitation is still honest: one E2E run timed out waiting for webServer, and there was no complete five-run comparison."

## 16:00-20:00 - Validation and resource evidence

"I now run a local unit test baseline. I use the repository scripts rather than creating a separate ad hoc test command."

"I open the terminal and first run npm run test:unit. This verifies the unit suite used by the candidates and confirms whether the project dependencies are installed."

"I explain why I am not starting with integration tests. Unit tests are fast and establish whether the core logic and mapping are still valid before adding database and browser setup."

"After the unit run, I run the frontend type check and lint. These are static gates in all candidates. I want to confirm that the baseline source builds in the current environment."

"I also inspect npm scripts in package.json to ensure the workflow names match real scripts. This prevents YAML syntax being correct while CI silently calls a missing command."

"For benchmark evidence, I look at the run IDs and measurements already recorded. I do not fabricate GitHub run timings. The final comparison must show which runs are real and which candidate measurements are missing."

"I calculate the baseline target manually. The median baseline is 177 seconds. A 20 percent reduction requires 141.6 seconds or less. I state this as a threshold, not as an unsupported result."

"I inspect the resource scripts at .github/scripts/sample-resources.sh and report-peaks.sh. These scripts determine peak RAM and disk data. Their implementation must remain consistent across candidates."

"I also inspect run-metrics.sh and the candidate workflow changes. The benchmark methodology should use identical runner conditions and five runs per candidate."

"My judgment call is to keep acceptance unverified until five Candidate A, B, and C runs exist. A lower one-off duration could be runner variance, cache warm-up, or a browser retry."

## 20:00-24:00 - Promote the winning architecture

"I open CI_ARCHITECTURE.md again. The repository documentation identifies Candidate B as the selected design, but it is not yet a measured performance winner."

"I copy or promote Candidate B to the default workflow only with the understanding that this is a selective architecture, not a benchmark-complete claim. Candidate B is the best fit because it reduces unnecessary test jobs while keeping lint, build, and full-suite fallbacks."

"Before changing the default workflow, I compare Candidate B with the existing ci.yml. I am looking for trigger differences, job dependencies, and cache behavior."

"A less experienced person might simply replace ci.yml with Candidate A and assume cached unit tests are fastest. Candidate B instead changes test scope based on risk. The trade-off is a mapper false-negative risk."

"I update ci.yml to match the selected Candidate B workflow. I keep the full-suite fallback logic in the mapper and selection script."

"I do not add 30 lines of unnecessary wrapper code. The implementation reuses existing scripts and workflow outputs instead of creating duplicate path detection."

"I update CI_ARCHITECTURE.md so the repository documentation explains that Candidate B was selected by design and that five-run acceptance remains pending."

"I update README.md so users can identify the default workflow and the three benchmark candidates. I keep the instructions concise and operational."

"I verify the Candidate B workflow for workflow syntax, job output names, needs expressions, if conditions, and default branch names."

"I check no typo such as model: selective appears. Candidate B uses needs.analyze.outputs, not an unsupported model field."

## 24:00-28:00 - Frontend and backend validation

"I now inspect package scripts for frontend type checking and lint. I open package.json and confirm lint:ci, frontend:typecheck, test:unit, test:integration, test:e2e, and build."

"I run lint:ci. This is a blocking gate in the workflow. I explain that lint findings should fail the change early rather than after integration tests."

"I run frontend:typecheck. This uses Next route type generation and TypeScript. If route types are stale, I regenerate them before deciding whether there is a source defect."

"I run the unit suite again after the workflow documentation changes. The unit suite includes common schemas, authentication, automation, recording, Jira helpers, and the CI selection mapper."

"I run integration tests when the unit suite passes. Integration tests require the database harness and environment variables, but they validate controllers, services, and persisted behavior."

"I run the build only after targeted tests. The build can be slower and may require network access for font downloads, so I treat it as a separate verification stage."

"I do not run Playwright E2E unless the environment is ready. A missing browser or web server is an infrastructure result, not evidence that application code is correct."

"I review test failures by module rather than treating every output line as an application defect. Missing dependencies, Node engine mismatch, and stale installs are environment failures."

"I also check package-lock.json and dependency changes. I do not commit a lockfile generated by a wrong Node version or an accidental frontend package."

## 28:00-32:00 - Privacy and naming review

"I start the delivery review. The project contains documentation and test fixtures that may resemble credentials. I am checking for hardcoded passwords, secrets, tokens, personal emails, phone numbers, real names, and employer identifiers."

"I inspect README.md and docker-compose.yml. Example passwords are replaced with placeholders in the submission copy. Test-only credentials remain in test fixtures where they are controlled and synthetic."

"I inspect REVIEW.md and REVIEW-2026-06-08.md. The older review had hardcoded values and an employer-specific JIRA domain. I replace only the copied submission data; I do not alter original source behavior."

"I replace workflow secrets with GitHub secret references. I do not add credentials to GitHub Secrets here. The final workflow is designed to receive JWT_SECRET and JIRA_VAULT_SECRET as repository or environment secrets."

"I remove employer-specific host names from the staged copy and use an example host for documentation. I preserve test behavior that references local or public-safe example domains."

"I create staging_deliverables and add input 1 and input 2. Input 1 keeps the original yml extension. Input 2 is a Markdown task note. These names match the submission conventions."

"I add artifact 1 for baseline timing, artifact 2, 3, and 4 for candidate workflows, and artifact 5 for the structured benchmark comparison. I keep each original extension."

"I copy the complete project into final output 1. I exclude .git, node_modules, .DS_Store, and .env files. I do not rename source files inside the project."

"I promote only the copied Candidate B workflow into final output 1/.github/workflows/ci.yml. The original repository files remain unchanged."

"I verify that the staging folder contains no copy of the Git metadata or dependency trees. I verify no session-state folder or accidental lockfile is present."

## 32:00-35:00 - Workflow syntax and archive verification

"I parse all five workflow YAML files: input 1, Candidate A, Candidate B, Candidate C, and final output 1. I use a YAML parser rather than visually scanning only."

"I also search for model: selective, unsupported fields, and known hardcoded secret values. The workflow YAML may look valid in a general parser but still contain a GitHub Actions expression typo."

"I inspect the final workflow from the staging copy. It is Candidate B with the change mapper and full-suite fallback preserved."

"I create Deliverables.zip using the requested zip command. The command recursively includes staging_deliverables and excludes .DS_Store, .git directories, and .env files."

"After creating the ZIP, I run unzip -t. This is an integrity check, not a content review. It verifies that every local entry can be read."

"I also list the archive entries and search for prohibited names. I verify that node_modules, .git, and environment files do not appear."

"I record the privacy replacements and verification result in Metadata.rtf and in the final package notes."

"I prepare Expertise_and_judgment.txt with a 1-to-2-sentence explanation of domain experience and at least three judgment calls."

## 35:00-38:00 - GitHub push and Mercor submission preparation

"I open the terminal and check the active git remote. The original repository remote pointed to another account. I replace it with the ernestonkunzimana Test_Case_Mgt repository supplied in the task."

"I set the repository-local Git identity to Ernesto Nkunzimana and the supplied email. I use a local identity rather than rewriting all historical commits."

"I check gh authentication. The CLI must authenticate as ernestonkunzimana and have write access. If it is authenticated as another account, I do not push."

"I verify the target repository with gh repo view. The target report should show the ernestonkunzimana account and write permission. Then I push the main branch."

"I explain a judgment call: I preserve existing commit history instead of rewriting it and replacing other people's identity. The user asked to ensure the work belongs to the new account. Using the local author and target remote establishes ownership going forward without falsifying past history."

"If GitHub credentials require browser approval, I complete device authorization on the ernestonkunzimana account. I do not enter a password into the terminal recording."

"After push, I open the repository in Chrome and verify that the remote URL is correct, the main branch is current, and the workflow files are visible."

"I do not include Deliverables.zip or staging_deliverables in source Git unless they are intentionally requested. The submission package remains a separate deliverable."

## 38:00-40:00 - Epilogue

"I have completed the repository packaging and submission preparation. I want to review the result against the goal before stopping."

"The final deliverable contains input 1 and input 2, artifacts 1 through 5, and final output 1. All required names keep their original extensions and follow the Project Dawn structure."

"The winning architecture is Candidate B: change-based test selection with a mapper, output flags, optional test jobs, build gating, and full-suite fallbacks. It is the strongest design for this repository, but the benchmark acceptance remains unverified until five consistent runs exist."

"The baseline evidence is clear. The median is 177 seconds, and the required 20 percent improvement would need a median below approximately 142 seconds. I have not claimed a pass for a threshold that the recorded data does not prove."

"The workflow YAML files passed parsing, the archive passed integrity validation, and sensitive values were replaced in the staged copy. The original working repository was not deleted or overwritten."

"The remaining submission blocker is the recording. The earlier recording used TaskRecorder 2.4.4 and is not acceptable. A new uninterrupted recording must use TaskRecorder 2.5.0 or newer, show the task note and input at the start, maintain 1-second click pauses, keep narration continuous, and include a complete spoken epilogue."

"I also need to upload the MP4, recording zip, Deliverables.zip, and Metadata.rtf, then run final AutoQC after all files are current."

"I have now checked the final package, Git remote, identity, workflow syntax, and privacy replacements. I am ending the task with the final deliverable ready for review."
