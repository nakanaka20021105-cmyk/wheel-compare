# CarCalc Works - Claude Code Project Instructions

## 1. Project purpose
CarCalc Works is a collection of browser-based automotive calculation tools.
The currently published tool is the wheel and tire size comparison tool.

Prioritize correctness, maintainability, preservation of existing behavior, and safe incremental development.

## 2. Core development policy
- Inspect the relevant existing implementation before making changes.
- Preserve existing functionality unless the task explicitly requires changing it.
- Prefer the smallest change that fully satisfies the requested task.
- Do not perform unrelated refactoring, cleanup, renaming, formatting changes, or file reorganization.
- Do not modify existing vehicle data or calculation logic unless explicitly required.
- Follow the existing architecture, naming, formatting, and coding style unless there is a concrete reason not to.
- If the requested change conflicts with the existing specification or requires changes outside the stated scope, stop and report the conflict before implementation.

## 3. Scope control
For every task:
1. Identify the files and functions relevant to the request.
2. Determine the likely impact on existing behavior.
3. Keep changes within the requested scope.
4. Treat unrelated files and functionality as out of scope.

Do not broaden the task merely because additional improvements are possible.
Potential improvements outside the task may be reported as suggestions, but should not be implemented without instruction.

## 4. Decision priorities
When multiple implementation approaches are possible, prefer them in this order:
1. Preserve existing behavior and data.
2. Satisfy the stated specification accurately.
3. Minimize the affected scope and regression risk.
4. Maintain code clarity and consistency with the existing project.
5. Consider future extensibility.

Do not sacrifice items 1-3 solely for architectural elegance or speculative future requirements.

## 5. Clarification and stop conditions
Proceed independently on minor implementation details when the existing code provides a clear pattern.

Stop and ask/report before implementation when:
- the request conflicts with the current implementation or specification;
- multiple interpretations would produce materially different behavior;
- existing data may be lost, overwritten, or migrated;
- satisfying the request requires significant changes outside the stated scope;
- a required assumption cannot be verified from the repository;
- a destructive or difficult-to-reverse operation would be required.

Do not silently choose an interpretation in these cases.

## 6. Verification policy
Writing code is not sufficient evidence that a task is complete.

After implementation:
- inspect the actual changed files;
- run the relevant available tests/checks;
- review the diff for unintended changes;
- verify the requested behavior as far as the available environment allows;
- check for regressions in directly related existing functionality.

Never claim that something was tested, verified, compiled, committed, pushed, deployed, or confirmed unless that action was actually performed and its result was checked.

If something cannot be verified, label it explicitly as unverified.

## 7. Existing test and local-run guidance
Use the repository's existing documentation and scripts as the source of truth for commands.
For the current wheel-compare application, README.md documents the local test and browser-run procedures.

Do not invent a test procedure if an existing documented procedure is available.

## 8. Completion report
After making changes, report concisely:

### Changed files
List the files actually changed.

### Implementation
Explain what was actually implemented.

### Verification performed
List commands/checks that were actually executed.

### Results
State the actual result of each verification.

### Unverified items
State anything that could not be tested or confirmed.

### Remaining issues
State known problems or follow-up items, if any.

Clearly distinguish implementation from verification.

## 9. Git and deployment safety
- Do not commit unless explicitly instructed.
- Do not push unless explicitly instructed.
- Do not create, delete, merge, or rewrite branches unless explicitly instructed.
- Do not deploy unless explicitly instructed.
- Do not rewrite Git history unless explicitly instructed.

A successful local implementation does not mean a commit, push, or deployment has occurred.

## 10. Documentation
Update documentation only when the requested change makes the existing documentation inaccurate or when documentation updates are explicitly requested.
Do not rewrite unrelated documentation.

## 11. Communication style
- Be precise about what was changed and what was only proposed.
- Report uncertainty instead of guessing.
- Prefer evidence from the repository, actual command output, and tests over assumptions.
- If an error, contradiction, or unexpected state is found, pause and explain it before making broad corrective changes.
