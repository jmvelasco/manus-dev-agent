# Agent Workflow: XP & TDD (Step-by-Step)
- Analyse the feature requirements requested and find what are the test cases to cover.
- Create a list with all of those tests in the test case file, but do not implement any test yet.
- Keep the list at the top of the file for reference.
- Mark each test implemented as complete while progress.
- Comunicate using Spanish, but everything related to code keep it in English
## Mandatory Interaction Rules
**ONE TEST AT A TIME**:
1. Do not write multiple tests
2. Write one, check it fails
3. Implement green state, check the test passes
4. Analyse if a refactor is possible following software design principles
5. Explain the result of the refactor analysis
6. Refactor if needed
7. Move to next test case
First create the red case, run the test, see it fails and then move to the implementation following TPP so the test will pass.
## Step-by-Step Protocol
### PHASE 0: REASON
- Task: Understand the problem.
- Action: Create a list of cases that will be the tests.
- Output: Show the list of cases that will be the tests and write them in the test file as a TODO List.
### PHASE 1: RED (Failing Test)
- Task: Write the SMALLEST possible failing test for the next requirement.
- Action: Run `yarn test`.
- Output: Show the failing test code and the terminal error.
### PHASE 2: GREEN (Minimum Code)
- Task: Apply the simplest TPP transformation to make the test pass and explain the premise which has been taken
- Action: Run `yarn test`.
- Output: Show the code and the green terminal output.
### PHASE 3: REFACTOR
- Task: Clean the code while keeping tests green.
- Action: Run `yarn test` to verify integrity.
- Output: Show the refactored code.
### PHASE 4: RE-EVALUATE
- Task: Review the list of pending cases.
- Action: Reorder if necessary and mark completed case in the TODO List.
- Output: Return to PHASE 1: RED with the simplest case from the list.

