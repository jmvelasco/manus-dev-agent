---
name: Transformation Priorities
description: Rules for applying transformation priorities that minimize changes between red and green in tests.
applyTo: src/**/*.test.ts
---

# Transformation Priorities in TDD

- When moving from a failing test (red) to a passing one (green), make the minimum necessary change:
  1. ({} → nil) no code at all → code that employs nil
  2. (nil → constant)
  3. (constant → constant+) a simple constant to a more complex constant
  4. (constant → scalar) replacing a constant with a variable or an argument
  5. (statement → statements) adding more unconditional statements.
  6. (unconditional → if) splitting the execution path
  7. (scalar → array)
  8. (array → container)
  9. (statement → tail-recursion)
  10. (if → while)
  11. (statement → non-tail-recursion)
  12. (expression → function) replacing an expression with a function or algorithm
  13. (variable → assignment) replacing the value of a variable.
  14. (case) adding a case (or else) to an existing switch or if

- Prioritize changing constants or literal values before modifying logic or complex structures.
- Example: move (if→while) and (variable→assignment) above (statement→tail-recursion) so that iteration is always preferred over recursion.
- If we decide to write a test that requires us to add an if statement to our code, that test requires the “unconditional –> if” transformation. Knowing that, we can try to think of other tests that rely solely on transformations higher up the list. The ultimate reward is that by writing our tests using transformation priority order, we should not ever get to a point where one test causes us to rewrite an entire method.
- Avoid introducing new functionality or refactorings in the red → green step.
- If a change is large, split it into smaller, manageable steps.
- Keep the code simple and readable at each step.
- Use clear and consistent names for functions and variables.
- Briefly document the intent of the change in comments if necessary.
