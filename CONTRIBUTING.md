# Contributing to Ribera del Ebro v8

This repository is a paused snapshot. Other people can pick up the open PASSes. Every PASS has a full brief in [`docs/PLAN.md`](docs/PLAN.md) and a checkbox. This file explains how to send a PR.

## 1. Pick a PASS

- Read [`docs/PLAN.md`](docs/PLAN.md).
- Pick one PASS that is still unchecked. PASS 6 is the next one.
- Open an issue with the title `PASS 6 — Reflections and water` and a short plan. Wait for a maintainer to confirm so two people do not work on the same PASS.
- One PR should cover one PASS.

## 2. Work on a branch

- Fork the repository.
- Create a branch named `pass-6-reflections-and-water`.
- Keep the project as one self-contained HTML file. Do not split it into a server or a bundler.
- Preserve the systems listed in [`docs/PLAN.md`](docs/PLAN.md) section 3. Add layers on top, do not rewrite what works.

## 3. Follow the full brief

- Implement the requirements of the PASS in [`docs/PLAN.md`](docs/PLAN.md).
- Keep PASS 1, 2, 3, 4, 5 and 10 working.
- Keep the detailed Lada, the roof access, the flicker fix, the fall protection, the elevator and the collision system working.
- Use the official Three.js passes when they exist. Custom shaders only when strictly necessary.
- The game interface is in Spanish. Repository text, commit messages and PRs are in English.

## 4. Test the PASS

- Open the page in Chrome and check the console. There must be no `console.error`, no pageerror and no WebGL error.
- Take screenshots of the result, including the required test from the PASS brief.
- Measure FPS in the relevant views and report the numbers.
- Run the existing checks if you have the local scripts. Otherwise, test the PASS 4 decals, the PASS 5 atmosphere, the PASS 10 vegetation, the Lada and the roof access by hand.

## 5. Update the checklist

- Only mark the PASS as done in [`docs/PLAN.md`](docs/PLAN.md) when the work is complete and tested.
- Do not mark the PASS in the README until the PR is merged.
- If the PASS is partial, leave the checkbox open and explain what is missing.

## 6. Send the PR

Include:

- The PASS number and title.
- What is done.
- What is not done.
- How it was tested, with screenshots and FPS.
- Any assumption or known limitation.
- The changes to `docs/PLAN.md` if a checkbox was updated.

## Status

The current state is PASS 1, 2, 3, 4, 5 and 10 closed. PASS 6, 7, 8, 9, 11, 12, 13, 14 and 15 are open. The latest fixes are in [`docs/FIXES.md`](docs/FIXES.md). The gate report is in [`docs/GATE.md`](docs/GATE.md).
