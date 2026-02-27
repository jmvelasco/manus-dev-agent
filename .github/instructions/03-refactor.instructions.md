---
name: Controlled Refactoring
description: Rules for refactoring code while keeping tests green and improving quality.
applyTo: src/**/*.ts
---

# Refactoring Rules

- Refactor only when all tests are passing (green).
- Simplify duplicated code and improve variable and function names.
- Keep functionality intact during refactoring.
- Split large refactorings into small, reviewable changes.
- Use patterns and conventions agreed upon by the team (e.g., SOLID, Clean Code).
- Ensure all tests are executed after each change.
- Document significant changes in commit messages.
