# manus-dev-agent

Repository scaffold and operating guidelines for an XP/TDD-driven coding agent.

## Current Repository Contents

- `AGENTS.md`: Defines the working protocol (XP + TDD), including one-test-at-a-time flow, RED/GREEN/REFACTOR cadence, and communication rules.
- `.github/copilot-instructions.md`: Defines the assistant role, strategic pre-flight expectations, risk/audit mindset, and testing principles.
- `LICENSE`: GNU General Public License v3.0.

## Purpose

This repository currently acts as a **process and governance baseline** for an agent-assisted development workflow.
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
