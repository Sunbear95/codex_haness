# SPEC/ACCEPTANCE_CRITERIA.md

## 0. Purpose

Convert requirements into testable completion conditions.

A feature is complete only when its acceptance criteria pass validation or an accepted risk is recorded.

## 1. Rules

Every P0 requirement in `SPEC/PRD.md` must map to at least one acceptance criterion and one validation method.

Preferred format:

```txt
Given [initial condition]
When [user action or system event]
Then [expected visible/system result]
```

## 2. Status

```txt
Document status: DRAFT
Validator decision: NOT_RUN
Frozen: NO
```

## 3. Core Acceptance Criteria

### AC-001: Project starts or core entry point works

```txt
Priority: P0
Related PRD Requirement: FR-001
Given the required runtime and dependencies are available.
When the documented run command or entry point is executed.
Then the project starts or returns the expected first response without crashing.
Validation: Smoke test / Fresh run / Integration test
Status: NOT_STARTED
```

### AC-002: Core successful flow works

```txt
Priority: P0
Given the project is in a valid initial state.
When the primary valid input/action is performed.
Then the system produces the expected final observable result.
Validation: Integration test / Smoke test / Manual validation
Status: NOT_STARTED
```

### AC-003: Invalid input is handled safely

```txt
Priority: P0
Given the user/caller provides empty, incomplete, malformed, or invalid input.
When the system processes the input.
Then it returns a controlled error/validation response and does not crash or create invalid data.
Validation: Unit test / Integration test
Status: NOT_STARTED
```

### AC-004: Output is understandable

```txt
Priority: P0
Given an operation succeeds or fails.
When the system shows output or returns a response.
Then the result, next action, or error reason is clear to the intended user/caller.
Validation: Smoke / Manual review / Snapshot test
Status: NOT_STARTED
```

### AC-005: Documented commands or usage instructions work

```txt
Priority: P0
Given a fresh environment with required runtime installed.
When the documented install/test/build/run steps are followed.
Then the project can be used without undocumented manual steps.
Validation: Fresh run check / Smoke test
Status: NOT_STARTED
```

## 4. Negative Acceptance Criteria

```txt
NAC-001: The system must not crash on invalid input.
NAC-002: Agent must not mark work complete without validation evidence.
NAC-003: Late feature ideas must not bypass BACKLOG.md.
NAC-004: Secrets must not be printed or committed.
```

## 5. Acceptance Criteria Table

| ID | Title | Priority | Validation Method | Status | Evidence |
|---|---|---|---|---|---|
| AC-001 | Entry point works | P0 | Smoke / Fresh run | NOT_STARTED | TBD |
| AC-002 | Core success flow works | P0 | Integration / Smoke | NOT_STARTED | TBD |
| AC-003 | Invalid input handled | P0 | Unit / Integration | NOT_STARTED | TBD |
| AC-004 | Output understandable | P0 | Smoke / Manual | NOT_STARTED | TBD |
| AC-005 | Documented usage works | P0 | Fresh run | NOT_STARTED | TBD |
