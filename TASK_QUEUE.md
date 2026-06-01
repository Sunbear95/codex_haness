# TASK_QUEUE.md

## 0. Purpose

Track task sequencing, ownership, dependencies, and validation state.

## 1. Task Rules

A task is not DONE until its exit criteria are satisfied and validation evidence is recorded when applicable.

## 2. Task Status Values

```txt
TODO
IN_PROGRESS
BLOCKED
VALIDATING
DONE
FAILED
DEFERRED
```

## 3. Active Task Queue

| Task ID | Title | Owner | Phase | Status | Related AC | Validation |
|---|---|---|---|---|---|---|
| T-001 | Repository/context inspection | Coordinator | PHASE_0 | TODO | N/A | STATUS.md |
| T-002 | Fill project context | Human + Spec Agent | PHASE_0 | TODO | N/A | PROJECT_CONTEXT.md |
| T-003 | Generate PRD | Spec Agent | PHASE_1 | TODO | N/A | SPEC/PRD.md |
| T-004 | Generate acceptance criteria | Spec Agent | PHASE_1 | TODO | AC-* | SPEC/ACCEPTANCE_CRITERIA.md |
| T-005 | Freeze architecture/contracts | Architect | PHASE_2 | TODO | TBD | ARCHITECTURE.md |
| T-006 | Create test plan | Test Engineer | PHASE_3 | TODO | All P0 | TEST/TEST_PLAN.md |
| T-007 | Implement scoped task | Builder | PHASE_4 | TODO | TBD | VALIDATION_REPORT.md |
| T-FINAL | Final validation/handoff | Validator | PHASE_6 | TODO | All P0 | VALIDATION_REPORT.md |

## 4. Task Template

```md
## T-XXX: [Task title]

### Status
TODO / IN_PROGRESS / BLOCKED / VALIDATING / DONE / FAILED / DEFERRED

### Owner
Coordinator / Spec Agent / Architect / Builder / Test Engineer / Validator

### Related Documents
-

### Related Acceptance Criteria
AC-XXX

### Allowed Files
-

### Exit Criteria
- [ ] implementation or document update complete
- [ ] tests or validation steps updated if needed
- [ ] validation evidence recorded if applicable
- [ ] STATUS.md updated
```
