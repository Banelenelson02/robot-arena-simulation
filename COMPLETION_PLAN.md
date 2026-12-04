# Robot Arena Simulation: completion plan

> Prepared 4 December 2026. Target: 31 January 2027. This is a proposed scope, not a claim of completion or a guarantee of delivery. Check the latest branch and update this checklist as work progresses.

## Release objective

Polish the existing Java OOP simulation as a compact, reproducible portfolio demonstration without expanding scope.

## Audit baseline

Main contains Maven project files, Arena/Position/Robot classes, SimulationRunner, renderer and unit tests. The audit found tracked target build output and a very brief README. This is the public robot-arena-simulation repository, not necessarily the separate WeThinkCode Robot World assignment.

Start by inspecting:
- `pom.xml`
- `src/main/java/com/robotarena/`
- `src/test/java/com/robotarena/`
- `README.md`
- `.gitignore`

## Implementation checklist

### 1. Verify and clean

- [ ] Run Maven tests and inspect the runner and current simulation behavior.
- [ ] Ensure target/ and IDE-local artifacts are ignored; remove tracked generated artifacts only after confirming they are reproducible and not required source files.
- [ ] Check license and any coursework sharing restrictions before publishing new material.

**Acceptance criteria:** Fresh checkout compiles and tests pass; no unnecessary generated output tracked.

### 2. Validate simulation behavior

- [ ] Review movement, bounds, collisions and invalid positions against the intended rules; add missing deterministic tests without inventing new mechanics.
- [ ] Review encapsulation, object responsibilities and error messages. Keep the implementation simple.

**Acceptance criteria:** Documented simulation rules match code and regression tests.

### 3. Present and release

- [ ] Add a Maven test CI workflow and a runnable example using the actual main class and configured JDK version.
- [ ] Write a README covering problem, OOP design, package layout, setup, test commands, sample output and limitations.
- [ ] Add a short terminal screenshot or demo using non-sensitive data.

**Acceptance criteria:** A recruiter can build, run and understand the Java simulation from a fresh checkout.

## Verification commands

```sh
mvn clean test
# Determine the supported JDK and actual run command from pom.xml and SimulationRunner.java.
```

## Out of scope for this release

Network multiplayer, new game engines, graphics overhaul and merging unrelated Robot World coursework.

## Copy this prompt into Codex

```text
You are helping me finish Robot Arena Simulation for my portfolio. Read COMPLETION_PLAN.md and the current repository instructions, README, tests, git status and relevant source files. Compare the plan against the actual current branch; do not repeat completed work. Start with the first incomplete phase only. Report the baseline and proposed files to change. Work on a feature branch, preserve existing behavior, and make small testable changes. Use installed skills only where useful: Agent Skills for engineering, Ponytail for simplicity, Graphify for architecture and Playwright for applicable browser checks. Do not install tools, use paid APIs, expose secrets, push, merge, deploy, change production data or perform destructive actions without my explicit approval. Use synthetic data and an isolated test environment. Run relevant tests, report exact commands and results (including failures or unavailable checks), update the checklist only for verified work, and explain your engineering decisions so I can learn. Stop after the phase and recommend the next step.
```

For later sessions: tell Codex to read this file again, review the current branch and continue from the first unchecked acceptance criterion. Never mark a task complete just because code exists.

## Definition of done

- [ ] The core workflow works from a fresh checkout using documented setup.
- [ ] Relevant automated tests pass and actual results are recorded.
- [ ] Known limitations and security/privacy considerations are documented.
- [ ] README, screenshots or demo accurately describe implemented functionality.
- [ ] No secrets, personal data or paid dependencies are needed for the portfolio demo.

## Progress log

| Date | Phase / commit | Tests and outcome | Next step |
| --- | --- | --- | --- |
| 2026-12-04 | Completion plan added | Implementation not started by this documentation change | Verify baseline |
