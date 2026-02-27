---
name: Driver - Tests First
description: Rules for the driver to write clear and complete unit tests before implementing code.
applyTo: src/**/*.test.ts
---

# Rules for the Driver Role: Writing Tests

- Always write unit tests before implementing functionality.
- Cover standard, edge, and error cases.
- Use descriptive test names that explain the expected behavior.
- Prefer small, focused tests that validate one thing.
- Use Jest as the testing framework.
- Avoid complex logic inside tests; tests should be simple and deterministic.
- Ensure all tests initially fail (red) before implementing code.
