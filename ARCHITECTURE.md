# ARCHITECTURE.md

## 0. Purpose

Define the smallest stable architecture that can support the current goal and validation loop.

Architecture must be small, boring, testable, recoverable, and aligned with the project context.

## 1. Architecture Status

```txt
Document status: DRAFT
Project type: UNKNOWN
Architecture frozen: NO
Validator decision: NOT_RUN
```

## 2. Architecture Principle

```txt
Choose the simplest architecture that can pass validation and support the user goal.
```

Prefer one app or module over multiple services, local state over a database when possible, deterministic logic over complex AI behavior, mock/fallback over live dependency, and sequential verified work over uncontrolled parallel work.

## 3. Project Type

```txt
[ ] CLI tool
[ ] Single-page frontend app
[ ] Frontend app with API routes
[ ] Full-stack web app
[ ] API-only service
[ ] Mobile app
[ ] Library/package
[ ] Script/automation
[ ] Documentation-only project
[ ] Hybrid / other:
```

## 4. High-Level Architecture

```txt
User / Caller
  -> Entry Point
  -> Input Validation
  -> Core Logic
  -> Storage / API / External dependency, if needed
  -> Output Rendering / Return Value
  -> Verified Result
```

## 5. ADR Summary

| ADR ID | Decision | Status |
|---|---|---|
| ADR-001 | Prefer the smallest viable architecture | ACCEPTED |
| ADR-002 | Avoid authentication unless required | ACCEPTED |
| ADR-003 | Prefer deterministic fallback for AI/API | ACCEPTED |
| ADR-004 | Prefer simple storage | ACCEPTED |
| ADR-005 | Validate before expanding scope | ACCEPTED |

## 6. Module Responsibility Map

| Module | Responsibility | Owner | Tests |
|---|---|---|---|
| Entry Point | User-facing command/UI/API/library entry | Builder | Smoke/integration |
| Core Logic | Main product behavior | Builder | Unit/integration |
| Validation | Input/schema validation | Builder/Test Engineer | Unit |
| Storage | Persistence/local state if any | Builder | Data tests |
| Interface | CLI/API/function/UI contract | Builder | Contract/integration |
| Tests | Test harness and validation mapping | Test Engineer | Test validation |
| Reports | Evidence/pass-fail/risk records | Validator | Manual review |

## 7. Freeze Gate

```txt
[ ] Project type selected
[ ] High-level architecture defined
[ ] Major ADRs accepted or deferred
[ ] Module responsibilities clear
[ ] Interface decision made
[ ] Data persistence decision made
[ ] Test architecture defined
[ ] Recovery path defined
[ ] Validator approves or accepted risk recorded
```
