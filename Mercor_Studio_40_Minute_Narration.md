# Mercor Studio 40-Minute Rerecording Guide

This guide is for a **new recording** using the current Test Case Management project. Update the Studio task idea and Metadata before recording: the old approved idea describes a different Jest/PostgreSQL project and a baseline over ten minutes. This project is Node.js/MongoDB, its historical baseline median is 177 seconds, and one current baseline run took 164 seconds. Do not reuse the old recording or claim a result that the screen does not show.

Use TaskRecorder 2.5.0 or newer. Keep the Accessibility Inspector window closed, keep application windows visible, use menu commands instead of extra shortcuts, pause about one second after clicks, narrate what/where/why, and finish the epilogue before opening TaskRecorder to stop.

## 0:00-2:00 — Opening: goal, starting state, plan

Show the short goal note beside the TaskRecorder window for a moment. Then begin:

"This task is about CI reliability and feedback time in a real Node.js and MongoDB application. I am starting from the existing project files, not from a finished CI redesign. The current default workflow runs lint, type checking, unit tests, integration tests, Playwright E2E, and a production build sequentially."

"My deliverable is a clean project package with the starting files, three candidate workflows, baseline and candidate evidence, and a final architecture decision. My plan is to inspect the project and baseline first, compare the existing candidate approaches using the actual Actions runs, fix the specific dependency-transfer failure in Candidate C, run focused validation, and then package the result."

"I will not claim that an optimization won unless the measurements support it. The historical baseline median is 177 seconds, so a 20 percent reduction would need a comparable median of about 142 seconds or less. Right now, there are only individual candidate runs, not five comparable runs per candidate."

"I will first show the starting inputs in the file explorer, then work through the workflows in the editor. The input project is my earlier repository work. I have removed sensitive sample values from the submission copies, and I will keep test data synthetic."

"My checks at the end are: confirm the workflows parse, run the smallest relevant tests, inspect the candidate Actions results, scan the package for private data, and test the archive. I will compare the finished package with the file list before I stop recording."

## 2:00-5:00 — Load the starting inputs

In the project explorer, open the delivered input folders. Pause after each click. Say where the item is before selecting it.

"In the file explorer on the left, I am opening input 1, the root package manifest. It tells me this is an Express and Next.js application using MongoDB, Playwright, and Node's test runner. This matters because I should not describe it as a Jest/PostgreSQL project."

"Below it, input 2 is the root package lock. I will preserve it and use it for clean installs so the candidate runs use the same dependency versions."

"Input 3 is the current sequential workflow. I am opening it from the workflow input folder. It is my control case: static checks, unit, integration, browser tests, and build run in order."

"Inputs 4, 5, and 6 are the unit, integration, and E2E test folders. Input 7 is the project README. I am locating each folder from the inputs directory so the viewer can see what I began with."

"I am also loading input 8, the existing Candidate B path map, input 9, the path-mapping script, and inputs 10 through 12, the original candidate workflow files. These are prior project work, so I am identifying them as starting material rather than claiming that I created them during this recording."

"Inputs 13 and 14 are the earlier architecture notes and measurement table. I will compare them with the current Actions evidence and correct stale statements rather than assuming the previous decision was right."

## 5:00-9:00 — Establish the baseline

Open the default workflow and the architecture/measurement notes in separate editor tabs. Avoid covering the browser window completely when switching applications.

"In the editor, I am opening the default CI workflow. At the top, I check its triggers, permissions, Node version, and environment. Then I follow the jobs from install through build. This gives me the control architecture before I compare candidates."

"In the browser, I am opening the Actions run list for this repository. The project has five previously recorded baseline durations: 177, 188, 149, 194, and 143 seconds. Their median is 177 seconds. The historical resource summary reports 3,275 megabytes median peak RAM and 2,754 megabytes median disk growth."

"I am opening the current baseline run details. This run took about 164 seconds and succeeded. I will keep that as one observation. I will not combine a single current run with five older runs and call the mixture a new median."

"The one-run result is useful for context, but it is not proof of a stable trend. Runner load, cache state, and test retries can change a single measurement."

"In the measurement notes, I am checking whether stage times, resource use, and failures are all recorded. If a metric is missing, I will say it is missing instead of estimating it from a chart."

"I am documenting the acceptance threshold. Twenty percent below 177 seconds is 141.6 seconds. A candidate needs five comparable runs, preserved coverage, and no unexplained flakes before I recommend it."

## 9:00-13:00 — Candidate A: parallel unit tests

Open Candidate A workflow and its GitHub Actions run in the browser.

"I am opening the Candidate A workflow in the editor. Candidate A keeps most of the sequence but uses three unit-test workers and npm caching. The setting is three, not four, so I am checking the actual command instead of repeating the old note."

"I follow the setup-node block. Its cache key is tied to package-lock.json, which makes the dependency cache follow the locked dependency graph."

"I am checking the test command against the package scripts. This is important because an extra runner flag can look plausible but be unsupported by the project's test runner."

"In Actions, I am opening run 51767743697 for Candidate A. The workflow completed successfully in about 236 seconds. The resource report shows a peak of 3,683 megabytes of memory and 2,732 megabytes of disk growth."

"This run is slower than the 163-second current baseline run and also slower than the historical 177-second median. It is only one run, so I will not claim Candidate A is always slower, but this result does not support promoting it."

"I am noting that parallelizing one small test stage may not offset the serial integration, E2E, and build stages. The decision is to keep Candidate A as a benchmark artifact, not the default."

## 13:00-18:00 — Candidate B: selective test mapping

Open the Candidate B workflow, mapper script, selection map, and mapper test.

"I am opening Candidate B in the editor. The analyze job computes changed paths and the mapper selects the test layers. The unit, integration, and E2E jobs read the outputs from that analysis."

"In the adjacent editor tab, I am opening the selection map. It classifies source paths by which test layers may be affected. I am checking that broad changes, workflow changes, dependency changes, and unknown paths fall back conservatively."

"Next I open the mapper script and its unit test. The mapper is a safety boundary: a false negative could suppress a needed test. That makes its fallback behavior more important than saving a few minutes."

"I am checking the Actions run 51769143334. It succeeded in about 182 seconds. The individual jobs report different memory and disk figures, so I record the maximum per-job peak rather than adding values from separate runners. The maximum observed per-job peak was 3,735 megabytes of RAM and 2,463 megabytes of disk growth."

"This was one successful run, about 19 seconds slower than the current baseline run. A later successful run took about 226 seconds on a different commit, so I cannot treat it as an apples-to-apples repeat."

"Candidate B can still be valuable when a change really affects only one test layer, but this run does not prove a speed win. I am keeping the map as candidate configuration and retaining the sequential production workflow."

"I am checking whether all test jobs ran in the successful Actions run. If they all ran, I will say that this event did not demonstrate selective skipping. I will not claim a selected subset unless the job list shows it."

## 18:00-23:00 — Candidate C: diagnose the failure

Open Candidate C run 51769590701 or 51771943271 and its failing E2E log.

"I am opening Candidate C's failing Actions run. This design splits unit, integration, E2E, and build work into separate jobs and originally uploaded node_modules from one job for downstream jobs."

"In the log for the E2E job, I am locating the repeated Next.js error: the web server cannot resolve instrument-module-getter. I am checking the exact message, not guessing that this is just a missing browser."

"The unit and integration jobs succeeded, but E2E failed after downloading the dependency artifact. The build was skipped because its required job failed."

"A second run failed in the same way. These are two observed failures, not one random timeout."

"The important engineering point is that a node_modules directory is not a portable build artifact in this setup. Package symlinks and platform-specific module contents can be altered when the directory is archived and restored."

"I am checking the Playwright browser setup separately. Candidate C also needs an explicit Chromium installation in its own E2E runner. A browser install in another job does not carry over to a fresh runner."

"The trade-off is now clear: job isolation can improve parallelism, but sharing an unsafe dependency directory can break runtime resolution. I will replace the artifact handoff with clean lockfile installs, use the npm cache to avoid repeated network downloads, and run the test jobs independently."

## 23:00-29:00 — Fix Candidate C safely

Open original Candidate C workflow and make the changes during recording. Explain before each edit and pause after each click.

"I am editing the Candidate C workflow from input 12. First, I am removing the upload-artifact step for node_modules. That is the source of the broken dependency tree in the downstream runner."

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

"In README, I am removing the appended stale task notes. They described different test counts and a different project architecture. Leaving them would mislead contributors and reviewers."

"I am updating the CI architecture documentation with observed run IDs, durations, failures, and resource values. The decision is to keep the baseline as default because current single-run evidence does not establish a faster, reliable alternative."

"The Candidate C fix is marked pending until it has a fresh passing Actions run. I will not label it fixed just because the YAML edit is complete."

"I am noting that the Candidate B map remains a candidate, not the active production workflow. It needs false-negative probes and five comparable runs before a promotion decision."

## 32:00-35:00 — Focused validation

Run local tests and inspect YAML syntax.

"I am running the unit test command from the project scripts. This validates the existing mapper and application helpers. I am watching the result count and failures rather than inferring coverage from the number of files."

"I am running lint and frontend type checking next. These checks ensure the documentation and workflow edits did not accidentally modify source code or break project types."

"I am parsing the default and all three candidate YAML files. A parser confirms YAML structure; it does not prove every GitHub Actions expression is valid, so I also inspect the needs, outputs, conditions, action versions, and secret expressions."

"I am searching for the obsolete model: selective typo and for the old fixed secret strings. I also scan the project copy for personal emails and the employer-specific domain."

"The earlier Candidate C failures remain in the benchmark record. I will run the revised Candidate C from the workflow_dispatch control after the edit. If that run is not complete on camera, I will mark it pending rather than claim success."

"I am recording the test results exactly as displayed. A YAML parse and unit test pass are not the same as a successful full GitHub Actions run."

## 35:00-38:00 — Build the Project Dawn archive

Create or open the staging folder, then copy the numbered items. Narrate every file role.

"I am creating the folder named Deliverables at the root of the archive. This is the folder name required by the upload checker; I am not putting a staging_deliverables directory around it."

"Input 1 is package.json, input 2 is package-lock.json, input 3 is the starting sequential workflow, and inputs 4 through 6 are the unit, integration, and E2E test folders. Input 7 is the README."

"Inputs 8 and 9 show the pre-existing Candidate B selection map and mapper script. Inputs 10 through 12 are the original candidate workflow files. Inputs 13 and 14 contain earlier architecture and benchmark context. I am listing prior work as prior work, not as something created during this recording."

"Artifact 1 is the baseline and candidate run log. Artifacts 2, 3, and 4 are the updated candidate workflows. Artifact 5 is the structured run comparison."

"Final output 1 is the entire sanitized project. Final output 2 is the architecture decision document. Final output 3 is the selection map retained as candidate configuration."

"I am copying the source project without .git, node_modules, .next caches, session folders, .DS_Store, or .env files. I am replacing only known example credentials and employer identifiers in the submission copy, not altering the original source inputs."

"I am creating the archive from the Deliverables folder itself, so the top-level path in the ZIP is Deliverables, not staging_deliverables/Deliverables."

"I am testing the ZIP with the archive integrity command, listing its contents, and checking that final output 1 includes the hidden .github folder, including the default workflow and candidate map."

## 38:00-40:00 — Review and epilogue

Review the final archive contents on camera before speaking the entire epilogue. Do not open TaskRecorder until after finishing.

"I have checked the archive structure against the numbered list. The input files have their original extensions, the test folders are present, artifact 1 records the real measurements, and final output 1 contains the project and hidden GitHub workflow files."

"My concrete decision is to keep the sequential workflow as the default for now. Candidate A's observed run took 236 seconds, Candidate B's observed run took 182 seconds, and the current baseline run took 164 seconds. Candidate C failed twice because the node_modules artifact did not preserve a working Next.js installation."

"The Candidate C workflow now uses independent cached installs and installs Chromium in the E2E runner, but it still needs a passing run. None of the alternatives has five comparable runs, so I cannot claim the 20 percent improvement or zero-flake target."

"This is a deliberate engineering result: the safest current choice is not to promote an unproven optimization. The data, failure cause, candidate workflow, and follow-up validation requirement are all in the deliverable."

"I have also checked that the final archive uses the correct root name, includes .github, omits dependency and environment files, and passes the ZIP integrity test. My next step is to upload this updated package and the corrected Metadata, then run AutoQC again after the new recording is uploaded."

"That concludes my review. I am finishing the reflection while recording. I will now bring TaskRecorder forward and stop only after this epilogue is complete."
