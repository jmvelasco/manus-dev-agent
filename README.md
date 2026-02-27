# manus-dev-agent

Repository scaffold and operating guidelines for an XP/TDD-driven coding agent, including dedicated instruction files that define test-first development, transformation-priority, and refactoring rules.

## Current Repository Contents

- `AGENTS.md`: Defines the working protocol (XP + TDD), including one-test-at-a-time flow, RED/GREEN/REFACTOR cadence, and communication rules.
- `.github/copilot-instructions.md`: Defines the assistant role, strategic pre-flight expectations, risk/audit mindset, and testing principles.
- `.github/instructions/01-tests.instructions.md`: Defines driver rules for writing clear unit tests before implementation.
- `.github/instructions/02-tpp.instructions.md`: Defines transformation-priority rules to minimize change from red to green.
- `.github/instructions/03-refactor.instructions.md`: Defines controlled refactoring rules to keep tests green while improving quality.
- `LICENSE`: GNU General Public License v3.0.

## Purpose

This repository currently acts as a **process and governance baseline** for an agent-assisted development workflow, with explicit instruction assets for tests-first execution, TPP-guided implementation, and controlled refactoring.
At this stage, it does not include application source code (`src/`) or executable project scaffolding.

## Workflow Summary

The documented workflow emphasizes:

1. Strategic analysis before implementation.
2. Test-first development (TDD) with strict RED → GREEN → REFACTOR cycles.
3. Incremental delivery (one test case at a time).
4. Continuous risk assessment focused on integration/system stability.

## Suggested Next Step

If you want this repository to evolve into a runnable project, add:

- `src/core/` for implementation
- `src/tests/` for test suite
- package/runtime setup (`package.json`, test runner config, etc.)

## License

This project is licensed under the GNU GPL v3. See `LICENSE` for full text.
