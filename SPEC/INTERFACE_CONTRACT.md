# SPEC/INTERFACE_CONTRACT.md

## 0. Purpose

Define API, CLI, function, UI, AI, storage, and external interface contracts.

Agents must not guess request/response shapes or command behavior.

## 1. Interface Decision

```txt
Primary interface: CLI / HTTP_API / LIBRARY_API / UI / FILE_IO / AI_PROVIDER / EXTERNAL_API / NONE / UNKNOWN
Reason:
```

Default: prefer the simplest interface required for the core goal.

## 2. Contract Rules

Every P0 interface must define name, input shape, output shape, error shape, validation rules, examples, related AC, and tests.

Parallel work across interface boundaries is discouraged until relevant contracts are defined.

## 3. Contract Summary

| Contract ID | Type | Name | MVP Required? | Status | Related AC |
|---|---|---|---|---|---|
| IF-001 | TBD | TBD | TBD | DRAFT | TBD |

Types: CLI_COMMAND, INTERNAL_FUNCTION, HTTP_API, LIBRARY_API, UI_EVENT, DATABASE_ACCESS, AI_PROVIDER, EXTERNAL_API, LOCAL_STORAGE, FILE_IO, MOCK_INTERFACE.

## 4. CLI Contract Template

```md
## IF-XXX: [Command name]

### Command
```bash
...
```

### Input
Arguments, flags, stdin, files, or environment variables.

### Success Output
What should be printed/returned/written.

### Error Output
Controlled error shape and exit code.

### Validation Rules
-

### Tests Required
- [ ] valid input succeeds
- [ ] invalid input returns controlled error
- [ ] output matches expected shape
```

## 5. Function/API Contract Template

```md
## IF-XXX: [Interface name]

### Type
INTERNAL_FUNCTION / HTTP_API / LIBRARY_API / OTHER

### Input Shape
```json
{}
```

### Success Shape
```json
{ "ok": true, "data": {} }
```

### Error Shape
```json
{ "ok": false, "error": { "code": "INVALID_INPUT", "message": "..." } }
```

### Tests Required
- [ ] valid request/input returns success
- [ ] invalid request/input returns controlled error
- [ ] response matches schema
```

## 6. AI / External Dependency Contract

If AI or external services are used, define input, prompt/request contract, required output schema, output validation, failure behavior, fallback behavior, mock mode, and cost controls.

Live AI/API calls in automated tests are forbidden by default unless explicitly accepted.

## 7. No-Interface Declaration

If no interface contract is needed:

```txt
Interface contract required: NO
Reason:
Data flow:
Validation:
Impact:
```
