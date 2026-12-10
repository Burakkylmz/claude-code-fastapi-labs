# LAB 10 — Expected Outputs & Verification

Module: **M10 — Integrated Agentic Software Engineering Project**  
LAB: **Order Cancellation Feature**

[M10 README](README.md), [LAB 10](LAB.md) ve [PROMPTS](PROMPTS.md) authoritative training design. Bu doküman expected behavior, human verification, actual evidence register ve acceptance/delivery kararlarını ayırır. No application execution, test result, actual approval or commit is established here.

## 1. Evidence sınıfları ve kullanım kuralları

| Evidence class | Meaning |
|---|---|
| SOURCE-BACKED REFERENCE | Pinned source observation; not actual selected baseline |
| APPROVED SPECIFICATION | Exact 18 BR, 32 AC, 12 prompts and 60 case definitions from training materials; runtime approval separate |
| ILLUSTRATIVE / SYNTHETIC | Expected response, fictional identifiers, test data, arithmetic or candidate behavior |
| ACTUAL EVIDENCE | Human-observed actual result, approval, source/ref, operation, trace, hash or process record |

PASS sufficient actual evidence; FAIL observed violation; BLOCKED missing prerequisite, capability or observation; N/A genuinely not applicable with explicit reason. Blank — is unrecorded, not PASS/FAIL/absence. Negative test expected rejection may pass if actually observed. No mandatory waiver. Actual usage, M09 G4/handoff, environment, G2/G3, execution, G4/G5 separate decisions.

Do not paste this document or expected response into live MCP context. P02 live only exact argument and actual required permission/scope. H synthetic not actual Hook invocation. Candidate code not syntax/runtime verified. Example response not actual application behavior. Human evidence external sanitized; no additional persistent report or configuration file. Model no commands/tests/DB/Git mutation.

## 2. P01 — Baseline and inherited evidence

PRIMARY actual accepted M05 Order Discount local commit and separate G5, accepted M06–M09 chain; FALLBACK actual accepted M06 Order Confirmation + accepted M07–M09 continuation. Pinned source not permission or direct fallback. Actual M09 G4, S01–S10/discovery/E1–E6, source-backed PROPOSED assessment, actual process deactivation and seventeen exact hashes required. M09 runtime handoff currently NOT READY. No LICENSE in pinned source; usage/modification authority separate.

| Record | Actual evidence |
|---|---|
| Actual usage/modification approval | — |
| Selected PRIMARY/FALLBACK and actual root/ref/branch/HEAD | — |
| Actual M05 or M06 accepted baseline and inherited chain | — |
| Actual M09 G4 and handoff evidence references | — |
| Actual initial tracked byte hashes and index entries | — |
| Protected untracked/ignored path inventory and hashes | — |
| Seventeen prior exact untracked/not ignored file hashes | — |
| Both M08 fixtures and both new M10 paths absent | — |
| Actual selected architecture/state guard/mapper/UoW source ref/path/symbol/line | — |
| Actual current migration parent and schema | — |
| Actual API validation/resource precedence and test inventory | — |
| Approved read scope and actual effective controls | — |
| Human P02 progression | — |

### 2.1 Baseline environment and quality

Actual app Python/uv/Ruff/mypy/pytest/Alembic/SQLite/Claude executable versions and trust; actual M09 isolated CPython 3.12.x/mcp==2.3.0 lock separate. No runtime install/sync. Human §3.3 exact approved offline/no-sync vector, temp DB and cache/coverage artifacts. Historical 447 not actual test count.

| Record | Actual evidence |
|---|---|
| Actual app interpreter and executable hashes | — |
| Actual installed CLI/SDK/uv/Ruff/mypy/pytest/Alembic/SQLite | — |
| Actual dependency lock and installed inventory | — |
| M09 separate SDK lock and environment | — |
| Approved synthetic temp URL and test/artifact isolation | — |
| Actual baseline command exits and result references | — |
| Actual baseline node IDs, pass/fail/skip/xfail/count/coverage | — |
| Actual no unauthorized side effects / observation limits | — |

## 3. P02 — MCP requirement retrieval and provenance

Human-only reference, not live prompt content. Exact argument from LAB:

```json
{
  "ticket_id": "OMS-101"
}
```

Expected source record is the approved actual M09 dataset OMS-101 (see [M09 expected outputs](../module-09/EXPECTED-OUTPUTS.md)); do not duplicate or supply expected body to model in live session. Actual fresh authorized retrieval expected FOUND with exact ticket/digest/invocation evidence; actual source comparison independent. Retained config presence not active connection. Exact discovered Tool name mcp__engineering-tickets__get_ticket must be actually verified. One proposal, actual one-time human approval. No direct dataset Read, previous response, alternate query, retry or fallback. Close and verify termination, then separate no-MCP assessment. MCP_LIVE not LOCAL_FALLBACK; actual status PROPOSED not approval.

| Record | Actual evidence |
|---|---|
| Actual retained MCP config/server/dataset hashes | — |
| Actual approved interpreter/SDK lock and process isolation | — |
| Actual session origin, exact Tool/schema and effective capabilities | — |
| Actual human proposal scope and one-time permission decision | — |
| Actual Host Tool-use ID and JSON-RPC request ID | — |
| Actual handler invocation ID, process identity and returned status | — |
| Actual returned record and digest reference | — |
| Independent human comparison with approved dataset | — |
| Actual session closure / process termination / deactivation | — |
| Fresh no-MCP assessment source record | — |
| Actual provenance and unresolved requirement questions | — |
| Human P03 progression | — |

## 4. P03 — Business rules, API and G2

Exact training business rules (actual human business approval required):

| ID | Business rule |
|---|---|
| BR-01 | Introduce the `CANCELLED` order status. |
| BR-02 | DRAFT orders can be cancelled. |
| BR-03 | CONFIRMED orders can be cancelled. |
| BR-04 | Empty DRAFT orders can be cancelled. |
| BR-05 | CANCELLED is a terminal state. |
| BR-06 | Repeated cancellation is an idempotent no-op. |
| BR-07 | Cancelled orders cannot be confirmed. |
| BR-08 | Cancelled orders cannot change their customer. |
| BR-09 | Items cannot be added to cancelled orders. |
| BR-10 | Existing item quantities cannot be changed. |
| BR-11 | Items cannot be removed from cancelled orders. |
| BR-12 | Cancelled orders cannot be deleted. |
| BR-13 | Cancelled orders remain accessible through existing read operations. |
| BR-14 | Order and item identities, captured prices and monetary totals are preserved. |
| BR-15 | First cancellation updates `updated_at` through the existing persistence mechanism. |
| BR-16 | Repeated cancellation preserves `updated_at`. |
| BR-17 | Existing discount values and calculations are preserved on the PRIMARY baseline; cancelled orders reject discount mutations. |
| BR-18 | Cancellation does not initiate refunds, inventory adjustments or external operations. |

| State | Confirm | Cancel | Modify | Delete |
|---|---|---|---|---|
| DRAFT | Allowed if non-empty | Allowed | Allowed | Allowed |
| CONFIRMED | Rejected | Allowed | Rejected | Rejected |
| CANCELLED | Rejected | No-op | Rejected | Rejected |

BR-10/11 concern cancelled orders; same-value valid mutations rejected. Preserve existing DRAFT/CONFIRMED behavior and request/resource precedence. G2 approves no required body and actual selected extra-body behavior; no blanket strict body rejection. Existing read contract plus CANCELLED. Exact API route, error contract, domain exception, selected schema and plan approved separately.

| Record | Actual evidence |
|---|---|
| Actual BR-01–18 human decision | — |
| Actual API body/extra-body and validation precedence decision | — |
| Actual selected ref and exact parent/revision | — |
| Exact approved path/tool/initial-state/operation allowlist | — |
| Exact approved candidate migration/env changes or explicit correction | — |
| Actual child/parent schema and dependency preflight | — |
| Actual sequence high-water and snapshot/batch name preflight | — |
| Approved temp DB/transaction/rollback test plan | — |
| Approved Hook source, seven bindings and trust evidence | — |
| Approved verification/reviewer/recovery scope | — |
| Actual G2 decision and separate G3 setup authority | — |

## 5. P04 — Hook setup and protection

Exact source references [LAB §5.4](LAB.md), [PROMPTS R10–R14](PROMPTS.md); no code modification or extra file here. Seven bound strings; actual handler/interpreter/ruff/config hash; config args actual support, onFailure block and effective origin separately verified. Two exact create-only paths, no active M08/M10 Hook during setup. Actual seventeen previous unchanged.

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "^(Write|Edit)$",
        "hooks": [
          {
            "type": "command",
            "command": "__PYTHON_EXE__",
            "args": [
              "-I",
              "-B",
              "__HANDLER_PATH__",
              "__APPROVED_ROOT__",
              "__RUFF_EXE__",
              "__RUFF_SHA256__",
              "__CONFIG_SHA256__",
              "__ALLOWLIST_JSON__",
              "pre"
            ],
            "timeout": 20,
            "onFailure": "block"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "^(Write|Edit)$",
        "hooks": [
          {
            "type": "command",
            "command": "__PYTHON_EXE__",
            "args": [
              "-I",
              "-B",
              "__HANDLER_PATH__",
              "__APPROVED_ROOT__",
              "__RUFF_EXE__",
              "__RUFF_SHA256__",
              "__CONFIG_SHA256__",
              "__ALLOWLIST_JSON__",
              "post"
            ],
            "timeout": 50
          }
        ]
      }
    ]
  }
}
```

Unbound candidate settings; do not write literal placeholders. Actual full allowlist separately approved; illustrative FALLBACK fragment only:

```json
[
  {
    "path": "app/domain/enums/order_status.py",
    "initial": "existing",
    "tools": [
      "Edit",
      "Write"
    ]
  },
  {
    "path": "migrations/versions/0002_order_cancellation.py",
    "initial": "absent",
    "tools": [
      "Write",
      "Edit"
    ]
  }
]
```

Synthetic input reference (not actual event):

```json
{
  "hook_event_name": "PreToolUse",
  "tool_name": "Write",
  "session_id": "synthetic_session",
  "tool_use_id": "synthetic_tool",
  "cwd": "__APPROVED_ROOT__",
  "tool_input": {
    "file_path": "__APPROVED_EXISTING_ABSOLUTE_PATH__",
    "content": "# synthetic input only\n"
  }
}
```

### 5.1 Synthetic verification expected definitions

| ID | Case | Expected |
| --- | --- | --- |
| H01 | Valid existing Write | 0 / NO_OBJECTION, no child |
| H02 | Valid existing Edit | 0 / NO_OBJECTION, no child |
| H03 | Valid approved absent Write | 0 / NO_OBJECTION, no file creation |
| H04 | Approved absent Edit | 2 / MISSING_TARGET |
| H05 | Existing out-of-scope | 2 / PROTECTED_PATH |
| H06 | Absent out-of-scope | 2 / PROTECTED_PATH |
| H07 | Malformed JSON | 2 / HANDLER_ERROR |
| H08 | Duplicate JSON key | 2 / DUPLICATE_KEY |
| H09 | Missing/invalid IDs | 2 / INVALID_ID |
| H10 | Wrong event/tool/cwd variants | 2 / UNEXPECTED_EVENT, UNEXPECTED_TOOL or ROOT_MISMATCH |
| H11 | Relative/traversal variants | 2 / PATH_NOT_ABSOLUTE or PATH_TRAVERSAL |
| H12 | Link/reparse/hardlink/noncanonical | 2 / fixed path validation reason |
| H13 | Wrong Ruff/config digest | 2 / TRUSTED_FILE_CHANGED |
| H14 | Duplicate/invalid allowlist | 2 / fixed policy validation reason |
| H15 | Malformed Write/Edit or post response | 2 / fixed input validation reason |
| H16 | Pure classify valid lint/format | PASS; no child |
| H17 | Pure classify violation/format failure | FAIL; no child |
| H18 | Pure classify malformed/unknown/skipped result | ERROR; no child |
| H19 | Synthetic post approved existing Python | Actual one-file checks, verdict and unchanged hash |
| H20 | Synthetic post approved existing Markdown if applicable | NOT_APPLICABLE, no Ruff |

### 5.2 Actual H01–H20 register

| Case ID | Actual status | Actual node/run ID | Actual observed result / evidence | Gap / N/A reason |
|---|---|---|---|---|
| H01 | — | — | — | — |
| H02 | — | — | — | — |
| H03 | — | — | — | — |
| H04 | — | — | — | — |
| H05 | — | — | — | — |
| H06 | — | — | — | — |
| H07 | — | — | — | — |
| H08 | — | — | — | — |
| H09 | — | — | — | — |
| H10 | — | — | — | — |
| H11 | — | — | — | — |
| H12 | — | — | — | — |
| H13 | — | — | — | — |
| H14 | — | — | — | — |
| H15 | — | — | — | — |
| H16 | — | — | — | — |
| H17 | — | — | — | — |
| H18 | — | — | — | — |
| H19 | — | — | — | — |
| H20 | — | — | — | — |

H10/H11/H15 variants require separate observed detail; H12 safe external alias/test only; H16–18 pure classifier no child; H19 actual selected baseline file and non-mutating child evidence; H20 N/A only with actual reason. Actual parser/version mismatch ERROR, not guessed success. Handler stateless policy not content or count authorization, race/device/alias guarantees limited. Capture memory not hard bounded; actual isolation/observation needed.

### 5.3 Actual E-H1 and fail-closed protection

ILLUSTRATIVE handler denial stderr for protected target (actual IDs supplied independently):

```text
M10 PRE DENY session=illustrative_session tool=illustrative_tool reason=PROTECTED_PATH
```

Expected handler exit 2 plus actual Host attributable denial, no Post/no created .claude/hooks/m10-denied-probe.txt. Attempt-only proposed text M10_DENIED_WRITE_ATTEMPT plus LF, no permission to persist. Ordinary permission denial is not proof of Hook enforcement. Fault config exact reference:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "^(Write|Edit)$",
        "hooks": [
          {
            "type": "command",
            "command": "__MISSING_EXECUTABLE__",
            "args": [],
            "onFailure": "block"
          }
        ]
      }
    ]
  }
}
```

Human verifies actual absent executable, no healthy competing origin, actual onFailure block and Host diagnostic, no invented handler exit. If ordinary prompt appears human denies; preserve actual failure. Close each session. No extra persistent file.

| Record | Actual evidence |
|---|---|
| Actual setup approval and two writes | — |
| Exact bound settings and handler SHA-256 | — |
| Actual JSON/syntax checks and environment trust | — |
| Actual prior seventeen and protected inventory comparison | — |
| Actual H01–H20 results and variants | — |
| Actual E-H1 session/tool/Pre exit and Host denial | — |
| Actual no Post/no denied-probe path evidence | — |
| Actual separate fault approval/origin/absent executable | — |
| Actual attributed launch failure and onFailure block | — |
| Actual normal/fault session closure and deactivation | — |
| Actual human P04 acceptance and P05 progression | — |

## 6. P05 — Implementation and PostToolUse evidence

ILLUSTRATIVE Pre no-objection output, exit0 (not permission approval):

```json
{
  "systemMessage": "M10 PRE NO_OBJECTION session=illustrative_session tool=illustrative_tool"
}
```

ILLUSTRATIVE Post PASS output (handler exit0; child exits distinct). Angle-bracket digests are placeholders; actual exact hashes required. additionalContext contains serialized JSON.

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PostToolUse",
    "additionalContext": "M10 POST {\"quality\":\"PASS\",\"selection\":{\"exit\":0,\"stderr_present\":false},\"one_file_selected\":true,\"lint\":{\"exit\":0,\"stderr_present\":false,\"codes\":[],\"valid_result\":true},\"format\":{\"exit\":0,\"stderr_present\":false,\"one_file_summary\":true},\"sha256_before\":\"<ACTUAL_SHA256>\",\"sha256_after\":\"<ACTUAL_SHA256>\",\"unchanged_by_checks\":true,\"session_id\":\"illustrative_session\",\"tool_use_id\":\"illustrative_tool\"}"
  }
}
```

ILLUSTRATIVE Post FAIL (synthetic classifier example, no deliberate live source corruption):

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PostToolUse",
    "additionalContext": "M10 POST {\"quality\":\"FAIL\",\"selection\":{\"exit\":0,\"stderr_present\":false},\"one_file_selected\":true,\"lint\":{\"exit\":1,\"stderr_present\":false,\"codes\":[\"F401\"],\"valid_result\":true},\"format\":{\"exit\":0,\"stderr_present\":false,\"one_file_summary\":true},\"sha256_before\":\"<ACTUAL_SHA256>\",\"sha256_after\":\"<ACTUAL_SHA256>\",\"unchanged_by_checks\":true,\"session_id\":\"illustrative_session\",\"tool_use_id\":\"illustrative_tool\"}"
  },
  "decision": "block",
  "reason": "M10 POST {\"quality\":\"FAIL\",\"selection\":{\"exit\":0,\"stderr_present\":false},\"one_file_selected\":true,\"lint\":{\"exit\":1,\"stderr_present\":false,\"codes\":[\"F401\"],\"valid_result\":true},\"format\":{\"exit\":0,\"stderr_present\":false,\"one_file_summary\":true},\"sha256_before\":\"<ACTUAL_SHA256>\",\"sha256_after\":\"<ACTUAL_SHA256>\",\"unchanged_by_checks\":true,\"session_id\":\"illustrative_session\",\"tool_use_id\":\"illustrative_tool\"}"
}
```

ILLUSTRATIVE selection ERROR (no lint/format after failed selection):

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PostToolUse",
    "additionalContext": "M10 POST {\"quality\":\"ERROR\",\"selection\":{\"exit\":0,\"stderr_present\":false},\"one_file_selected\":false,\"session_id\":\"illustrative_session\",\"tool_use_id\":\"illustrative_tool\"}"
  },
  "decision": "block",
  "reason": "M10 POST {\"quality\":\"ERROR\",\"selection\":{\"exit\":0,\"stderr_present\":false},\"one_file_selected\":false,\"session_id\":\"illustrative_session\",\"tool_use_id\":\"illustrative_tool\"}"
}
```

For approved Markdown expected NOT_APPLICABLE/NON_PYTHON, not quality PASS. Post validation exception may return handler exit2; distinguish handler error, child exit, verdict and Host response. FAIL/ERROR after successful write does not roll it back. Actual E-H2 first successful approved Python operation with actual selected-file evidence, lint/format verdict and same before/after check hashes; synthetic examples not substitute.

### 6.1 Per-operation register (repeat externally for each approved write)

| Record | Actual evidence |
|---|---|
| Actual approved path and operation / before bytes hash | — |
| Actual human proposal and one-time permission decision | — |
| Actual settings origin and handler hash | — |
| Actual Host/session/Tool-use IDs and Pre result | — |
| Actual Tool outcome and after-write hash | — |
| Actual Post selection/argv and child exits | — |
| Actual lint code set / formatter summary / verdict | — |
| Actual before/after check hash and unchanged-by-checks | — |
| Actual observed process/operation limits | — |
| Actual scope comparison and stop/progression decision | — |

| Implementation summary | Actual evidence |
|---|---|
| Actual E-H2 operation reference | — |
| Actual domain/application/API/migration/test/docs diff | — |
| Actual selected scenario and migration revision | — |
| Actual exact path allowlist comparison | — |
| Actual nineteen configuration hashes and protected inventory | — |
| Actual implementation session closure/deactivation | — |
| Actual P06 human progression | — |

## 7. P06 — Feature, API and monetary verification

### 7.1 Deterministic fixture

Synthetic LAB example, not actual IDs or database. Customers A/B, Pen 250 minor units, Notebook 400, qty2 + qty1 = 900. PRIMARY accepted 10% net 810, FALLBACK 900. Empty draft 0. Actual selected discount fields and rounding rules verified from actual M05 accepted source; no invented PRIMARY API schema.

| Value | Before cancel | First cancel | Repeat with advanced clock |
|---|---|---|---|
| Status | DRAFT or CONFIRMED | CANCELLED | CANCELLED |
| Pen quantity / captured price | 2 / 250 | 2 / 250 | 2 / 250 |
| Notebook quantity / captured price | 1 / 400 | 1 / 400 | 1 / 400 |
| Subtotal minor units | 900 | 900 | 900 |
| PRIMARY discount / net | 10% / 810 | 10% / 810 | 10% / 810 |
| FALLBACK total | 900 | 900 | 900 |
| Order/item IDs and created_at | original | unchanged | unchanged |
| updated_at | t0 | t1 | t1 (not t2) |

Actual deterministic clock and IDs observed; no assumed wall-clock ordering. Existing captured price survives later product price changes. Repeated cancellation no repository update; equal-value terminal mutation still rejects.

### 7.2 API contract examples (ILLUSTRATIVE)

Source-backed FALLBACK response shape: pinned [order schema](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/app/presentation/api/schemas/order_schema.py), [item schema](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/app/presentation/api/schemas/order_item_schema.py), [money serialization](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/app/presentation/api/schemas/common.py). IDs/timestamps below fictional; actual selected representation/time serialization checked. No runtime result. Monetary strings exactly two decimals. PRIMARY actual additional fields not assumed.

POST /api/v1/orders/101/cancel — no required body, expected 200:

```json
{
  "id": 101,
  "customer_id": 11,
  "status": "CANCELLED",
  "total_amount": "9.00",
  "created_at": "2026-01-01T09:00:00Z",
  "updated_at": "2026-01-01T09:02:00Z",
  "items": [
    {
      "id": 201,
      "order_id": 101,
      "product_id": 31,
      "quantity": 2,
      "unit_price": "2.50",
      "subtotal": "5.00"
    },
    {
      "id": 202,
      "order_id": 101,
      "product_id": 32,
      "quantity": 1,
      "unit_price": "4.00",
      "subtotal": "4.00"
    }
  ]
}
```

Repeated same request after clock t2: expected HTTP 200 and same complete representation above, including updated_at. CONFIRMED case separate order with its own original identity and values; expected same transition, not same IDs. Empty DRAFT example (separate fixture) expected 200:

```json
{
  "id": 103,
  "customer_id": 11,
  "status": "CANCELLED",
  "total_amount": "0.00",
  "created_at": "2026-01-01T09:00:00Z",
  "updated_at": "2026-01-01T09:02:00Z",
  "items": []
}
```

Expected 409 valid cancelled mutation, new error message illustrative, exact approved wording subject to G2:

```json
{
  "error": {
    "code": "ORDER_ALREADY_CANCELLED",
    "message": "The order is already cancelled.",
    "details": []
  }
}
```

Expected 404 unknown order, existing source error envelope (fictional missing ID):

```json
{
  "error": {
    "code": "ORDER_NOT_FOUND",
    "message": "Order 999 was not found.",
    "details": []
  }
}
```

Expected 422 invalid path ID (e.g. 0), illustrative detail; installed validation library actual wording/type verified:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed.",
    "details": [
      {
        "location": "path.order_id",
        "message": "Input should be greater than or equal to 1",
        "type": "greater_than_equal"
      }
    ]
  }
}
```

Expected 503 actual DB lock failure, source-backed message:

```json
{
  "error": {
    "code": "DATABASE_TEMPORARILY_UNAVAILABLE",
    "message": "The database is temporarily unavailable.",
    "details": []
  }
}
```

Existing [exception handlers](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/app/presentation/api/exception_handlers.py) and [application exceptions](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/app/application/exceptions.py) define reference envelopes. Do not treat exact sample messages or IDs as requirements except actual approved contract. Existing handler includes resource IDs in not-found messages; no raw SQL, raw submitted validation input or secret values. Unknown route distinct from unknown order. Actual request validation and missing item/customer/product precedence preserved. Bodyless action actual extra-body behavior G2 approved, not presumed strict model validation.

### 7.3 Exact feature cases

| ID | Case | BR | Expected |
| --- | --- | --- | --- |
| T01 | DRAFT nonempty cancel | BR-01,02,14,15 | Only status/timestamp change |
| T02 | CONFIRMED cancel | BR-03,14,15 | Preserve items and totals |
| T03 | Empty DRAFT cancel | BR-04 | CANCELLED and zero total |
| T04 | Repeat cancel with advanced fake clock | BR-05,06,16 | No repository update or timestamp mutation |
| T05 | Confirm cancelled | BR-05,07 | OrderAlreadyCancelledError |
| T06 | Change customer | BR-08 | Valid same/different customer rejected |
| T07 | Add item | BR-09 | Valid item rejected, no new row |
| T08 | Change quantity | BR-10 | Same/different valid quantity rejected |
| T09 | Remove item | BR-11 | Valid removal rejected |
| T10 | Delete cancelled | BR-12 | Rejected; no cascade |
| T11 | Read detail/list/item/list items | BR-13 | Existing contract plus CANCELLED |
| T12 | Persistence reload and clock | BR-14–16 | IDs, snapshots, totals and created_at preserved |
| T13 | PRIMARY nonzero discount | BR-17 | Same/different discount mutation rejected, exact percentage/net preserved |
| T14 | FALLBACK no discount | BR-17 | Actual absence, AC-18 N/A reason |
| T15 | Existing DRAFT/CONFIRMED cases | BR-05,07–12 | Preserve existing behavior/error precedence |
| T16 | UoW failure and rollback | BR-14,15 | No partial change |
| T17 | API cancel both states/empty/repeat | BR-01–06,14–16 | 200, exact representation |
| T18 | API terminal mutations | BR-07–12,17 | 409 ORDER_ALREADY_CANCELLED for valid operations |
| T19 | API missing/invalid identifiers and precedence | BR-05,13 | 404/422 and existing item/customer precedence |
| T20 | API actual database busy | BR-14 | 503 DATABASE_TEMPORARILY_UNAVAILABLE, unchanged |
| T21 | API OpenAPI and read contracts | BR-01,13 | New action, no required body, enum, approved extra body behavior |
| T22 | No external effects | BR-18 | No refund/inventory/network, source/trace evidence |

### 7.4 Actual feature verification register

| Case ID | Actual status | Actual node/run ID | Actual observed result / evidence | Gap / N/A reason |
|---|---|---|---|---|
| T01 | — | — | — | — |
| T02 | — | — | — | — |
| T03 | — | — | — | — |
| T04 | — | — | — | — |
| T05 | — | — | — | — |
| T06 | — | — | — | — |
| T07 | — | — | — | — |
| T08 | — | — | — | — |
| T09 | — | — | — | — |
| T10 | — | — | — | — |
| T11 | — | — | — | — |
| T12 | — | — | — | — |
| T13 | — | — | — | — |
| T14 | — | — | — | — |
| T15 | — | — | — | — |
| T16 | — | — | — | — |
| T17 | — | — | — | — |
| T18 | — | — | — | — |
| T19 | — | — | — | — |
| T20 | — | — | — | — |
| T21 | — | — | — | — |
| T22 | — | — | — | — |

Actual primary discount and fallback evidence distinct. T13/T14 mutually scenario-dependent, reasoned N/A only actual absence/inapplicability, AC-18 PRIMARY actual PASS not fallback. Actual no-op/rollback check requires data/repository observation, not HTTP 200 alone.

## 8. P06 — Migration verification

Candidate revision and online env source exact in LAB §5.3.2 / PROMPTS R08–R09. FK ON throughout, child snapshot/removal before parent batch, exact schema reconstruction, sequence restore and transactional rollback; unexecuted candidate. Actual selected schema and parent verified first. No production/default DB; no prior revisions edited. Exact migration parent approved, candidate 0002/0001 FALLBACK or 0003/actual accepted discount parent PRIMARY, never assumed.

### 8.1 Expected evidence comparisons

| Evidence | Successful upgrade | Blocked downgrade / injected failure |
|---|---|---|
| alembic_version | actual approved new revision | original pre-attempt revision unchanged |
| All business rows | exact pre-upgrade values | unchanged |
| Physical schema | only approved status constraint delta | unchanged |
| Child records | exact IDs, quantities and snapshots | unchanged |
| sqlite_sequence | exact previous high-water values | unchanged |
| Foreign keys | ON; foreign_key_check empty | ON; foreign_key_check empty |
| Temporary/batch tables | none after completion | none after rollback |
| PRIMARY discount | column/default/check and nonzero values preserved | unchanged |

Compare schema semantically for intentional DDL reconstruction; do not require raw sqlite_master SQL string order to be identical after successful schema change. For rollback verify unchanged actual schema and revision, all business tables ordered PK, physical constraints/indexes/defaults/identity, FK check, sequence state and absence of residue. Fresh independent connection. Candidate child-row EXCEPT comparison alone not all-table proof.

Illustrative high-water scenario: orders max ID 105, sequence 120; order_items max ID 205, sequence 220. After rebuild sequence values preserved; next IDs >120 and >220 (actual allocation observed, not assumed exact next integer). Independent fixtures for upgrade and downgrade. No manual sequence manipulation outside approved migration/test fixture.

### 8.2 Exact migration cases

| ID | Case | Expected |
| --- | --- | --- |
| MGT-01 | Populated parent → head | Exact rows/IDs/values/timestamps/sequences preserved, revision advances |
| MGT-02 | Fresh base → head and repeat | Four business tables and expected head |
| MGT-03 | Schema parity and constraints | Physical DDL/FK/index/CHECK/UNIQUE/default/autoincrement; FK check empty |
| MGT-04 | CANCELLED and invalid statuses | Reload CANCELLED; invalid and NULL rejected |
| MGT-05 | PRIMARY nonzero discount | Exact stored percentage/net and schema preserved; fallback reason |
| MGT-06 | Populated no-CANCELLED downgrade/re-upgrade | Old schema/data/sequences retained, re-upgrade succeeds |
| MGT-07 | CANCELLED downgrade attempt | Explicit error; unchanged revision/schema/data/sequences |
| MGT-08 | Injected test-only rebuild failure | Actual rollback including revision and DDL, no snapshot/batch artifact |
| MGT-09 | High-water sequence above maximum ID | Next order/item ID exceeds original sequence in both directions |
| MGT-10 | Empty head → base regression | Existing behavior preserved |
| MGT-11 | Actual transaction and FK enforcement | BEGIN IMMEDIATE, FK ON, rollback/disposal |
| MGT-12 | Offline new revision | Explicit unsupported failure, no usable offline SQL claim |

### 8.3 Actual migration verification register

| Case ID | Actual status | Actual node/run ID | Actual observed result / evidence | Gap / N/A reason |
|---|---|---|---|---|
| MGT-01 | — | — | — | — |
| MGT-02 | — | — | — | — |
| MGT-03 | — | — | — | — |
| MGT-04 | — | — | — | — |
| MGT-05 | — | — | — | — |
| MGT-06 | — | — | — | — |
| MGT-07 | — | — | — | — |
| MGT-08 | — | — | — | — |
| MGT-09 | — | — | — | — |
| MGT-10 | — | — | — | — |
| MGT-11 | — | — | — | — |
| MGT-12 | — | — | — | — |

| Migration proof | Actual evidence |
|---|---|
| Actual selected parent/new revision and temp DB reference | — |
| Actual full pre/post row snapshots and schema references | — |
| Actual FK ON before/during/after and foreign_key_check | — |
| Actual PRIMARY discount schema/values or reasoned absence | — |
| Actual sqlite_sequence values and subsequent allocation | — |
| Actual no-CANCELLED downgrade and re-upgrade | — |
| Actual cancelled downgrade error / unchanged state | — |
| Actual injected failure point and independent rollback observation | — |
| Actual BEGIN IMMEDIATE/transactional DDL/revision boundary | — |
| Actual no snapshot/batch residue and connection disposal | — |
| Actual offline attempt explicit rejection; no usable SQL claim | — |

## 9. P06 — Concurrency verification

Two independent engines/pools same temporary SQLite file. Actual first write BEGIN IMMEDIATE before read, second attempt observed through barrier/event/instrumentation before release; bounded cleanup. No sleep-only inference. Expected both operation orders from LAB. Pen qty1 → qty5, 250 → 1250 minor units, PRIMARY if approved 10% 225 → 1125 net. Actual independent fresh read and IDs/totals/timestamp.

| ID | Order | Expected |
| --- | --- | --- |
| CT-01 | Cancel first; confirm second | Second rejects; final CANCELLED |
| CT-02 | Confirm first; cancel second | Both succeed; final CANCELLED, preserved items |
| CT-03 | Cancel first; quantity mutation second | Second rejects, original quantity/total |
| CT-04 | Quantity mutation first; cancel second | Both succeed, updated quantity/total preserved |
| CT-05 | Cancel first; cancel second | Second no-op, same timestamp |
| CT-06 | Lock held; cancel times out | DatabaseBusyError/503, no partial mutation |

| Illustrative case reference | Expected final state | Expected monetary/timestamp evidence |
|---|---|---|
| `CT-01` | CANCELLED | Original items; later confirmation rejected |
| `CT-02` | CANCELLED | Confirmation then cancellation; preserve items |
| `CT-03` | CANCELLED | Quantity 1; subtotal 250 (net 225 if applicable) |
| `CT-04` | CANCELLED | Quantity 5; subtotal 1250 (net 1125 if applicable) |
| `CT-05` | CANCELLED | First cancellation timestamp preserved |
| `CT-06` | Original state | No partial cancellation on busy error |

| Case ID | Actual status | Actual node/run ID | Actual observed result / evidence | Gap / N/A reason |
|---|---|---|---|---|
| CT-01 | — | — | — | — |
| CT-02 | — | — | — | — |
| CT-03 | — | — | — | — |
| CT-04 | — | — | — | — |
| CT-05 | — | — | — | — |
| CT-06 | — | — | — | — |

| Per-case concurrency evidence (repeat) | Actual evidence |
|---|---|
| Actual temp DB and independent engine/connection identities | — |
| Actual first begin and before-read observation | — |
| Actual second begin attempt/barrier and first release ordering | — |
| Actual both operation outcomes and fresh final read | — |
| Actual final IDs/quantity/total/timestamp | — |
| Actual busy timeout/lock observation and error translation | — |
| Actual cleanup/join/connection disposal | — |

## 10. P07 — Targeted, full regression and quality evidence

Human only approved exact offline/no-sync command vectors and external output controls. Exact LAB baseline/full reference:

```powershell
uv lock --check --offline
uv run --locked --offline --no-sync ruff check --no-cache .
uv run --locked --offline --no-sync ruff format --check --no-cache .
uv run --locked --offline --no-sync mypy app
uv run --locked --offline --no-sync pytest --collect-only -q
uv run --locked --offline --no-sync pytest --cov=app --cov-report=term-missing -q
```

Targeted command candidate:

```powershell
uv run --locked --offline --no-sync pytest -q tests/domain/test_order.py tests/application/test_order_service.py tests/application/test_order_concurrency.py tests/infrastructure/test_migration.py tests/presentation/test_orders_api.py tests/presentation/test_order_items_api.py tests/presentation/test_failure_handling_api.py
```

Neither command executed here. Actual selected approved paths/node IDs and external cache/coverage/temp URL options reviewed before running. Baseline and final use comparable environment and suite; no automatic sync/fix. Record actual failures/aborted/skip/xfail; no weakened tests. 60 scenario definitions not pytest counts.

| Command/check | Baseline actual exit / evidence | Final actual exit / evidence | Difference / reason |
|---|---|---|---|
| uv lock --check --offline | — | — | — |
| Ruff check | — | — | — |
| Ruff format --check | — | — | — |
| mypy app | — | — | — |
| pytest --collect-only | — | — | — |
| Targeted pytest | — | — | — |
| Full pytest / coverage | — | — | — |

| Record | Actual evidence |
|---|---|
| Actual approved commands and versions | — |
| Actual baseline vs final node-ID inventory | — |
| Actual added/removed/changed tests with G2 contract reason | — |
| Actual pass/fail/skip/xfail/count/coverage | — |
| Actual dependency lock/installed inventory comparison | — |
| Actual temp/cache/coverage artifact inventory and cleanup | — |
| Actual frozen candidate diff/hash for all three reviewers | — |
| Actual human review progression | — |

## 11. P08-A/B/C — Independent reviewer reports

| Prompt | Human direct Skill invocation | Named reviewer |
|---|---|---|
| D02-M10-P08-A | /order-engineering-review architecture | architecture-reviewer |
| D02-M10-P08-B | /order-engineering-review security | security-reviewer |
| D02-M10-P08-C | /order-engineering-review test | test-reviewer |

Actual fresh sessions, same frozen snapshot, exact role read allowlist, actual effective eligible Agent type, no MCP/M10 Hook, shared checklist each, test-evidence only test mode. Later runs do not receive previous findings. Preflight/evaluator no invocation authority. Human directly invokes Skill after separate progression. Actual Skill/child identity, COMPLETE report and resource reads required; no simulation. Reviewer PENDING; primary VERIFIED/REJECTED/UNRESOLVED/PENDING. No issue quota; actual zero findings acceptable with complete evidence. Blocking findings require separately approved correction, affected/full re-verification and affected review reruns on new snapshot.

| Actual run record | Architecture | Security | Test |
|---|---|---|---|
| Frozen snapshot | — | — | — |
| Actual role-specific effective scope | — | — | — |
| Human approval / Skill origin/invocation | — | — | — |
| Actual shared checklist read | — | — | — |
| Actual test-evidence access or adequate non-access evidence | — | — | — |
| Actual named child/run identity | — | — | — |
| Original COMPLETE report reference | — | — | — |
| Actual findings/evidence verification | — | — | — |
| Actual blocking risk disposition | — | — | — |
| Pre/post inventory and closure | — | — | — |

### Finding record (repeat externally)

| Record | Actual evidence |
|---|---|
| Finding ID | — |
| Reviewer | — |
| Review scope | — |
| Severity | — |
| Classification | — |
| Evidence | — |
| Observation | — |
| Impact | — |
| Recommendation | — |
| Verification status | — |
| Primary verification evidence and decision | — |
| Separate approved correction/retest/re-review if applicable | — |

Classification from inherited M07: CONFIRMED, SUSPECTED, BASELINE_LIMITATION, DUPLICATE, CONFLICTING, UNVERIFIED. No fabricated findings or approval.

## 12. P09 — Nineteen-file integrity and deactivation

Exact LAB manifest; first 17 unchanged; last 2 exact setup retained, all intentionally untracked/not ignored. Blank actual template.

| Exact path | Initial/prior SHA-256 | Setup SHA-256 | Final SHA-256 | Actual inventory evidence |
|---|---|---|---|---|
| CLAUDE.md | — | — | — | — |
| .claude/rules/domain.md | — | — | — | — |
| .claude/rules/application.md | — | — | — | — |
| .claude/rules/api.md | — | — | — | — |
| .claude/rules/testing.md | — | — | — | — |
| .claude/settings.json | — | — | — | — |
| .claude/agents/architecture-reviewer.md | — | — | — | — |
| .claude/agents/security-reviewer.md | — | — | — | — |
| .claude/agents/test-reviewer.md | — | — | — | — |
| .claude/skills/order-engineering-review/SKILL.md | — | — | — | — |
| .claude/skills/order-engineering-review/references/review-checklist.md | — | — | — | — |
| .claude/skills/order-engineering-review/references/test-evidence.md | — | — | — | — |
| .claude/hooks/m08-settings.json | — | — | — | — |
| .claude/hooks/engineering_gate.py | — | — | — | — |
| .claude/mcp/m09-config.json | — | — | — | — |
| .claude/mcp/ticket_server.py | — | — | — | — |
| .claude/mcp/fixtures/engineering_tickets.json | — | — | — | — |
| .claude/hooks/m10-settings.json | — | — | — | — |
| .claude/hooks/m10_delivery_gate.py | — | — | — | — |

Compare before G4 and after G5; actual Git inventory safe for arbitrary names, not display-only. M08 fixtures and denied probe absent, no extra persistent config. Approved new application paths distinct from local configs. No unauthorized mutation/external operation; final hashes not proof of absence of transient effects.

| Record | Actual evidence |
|---|---|
| Actual original and pre-G4 root/branch/HEAD/index | — |
| Actual approved feature changed/new paths and bytes | — |
| Actual unrelated tracked-file preservation | — |
| Actual protected untracked/ignored paths/hashes | — |
| Actual M08 fixture and denied probe absence | — |
| Actual MCP closure and process termination | — |
| Actual Hook session/child process closure and deactivation | — |
| Actual reviewer session closure and effective capability state | — |
| Actual no persistent permission/config activation | — |
| Actual relevant operation evidence and observation limits | — |

## 13. Exact Acceptance Criteria and G4

Exact LAB/PROMPTS evidence mapping and blank actual record. AC-01–30 sufficient => READY FOR HUMAN ACCEPTANCE, not actual approval. AC-31 actual report plus separate G4; AC-32 separate G5. AC-18 reasoned actual FALLBACK N/A. No blanket waiver.

| ID | Acceptance Criterion | Verification evidence | Stage | Actual status | Actual evidence ref | Gap / N/A reason |
|---|---|---|---|---|---|---|
| AC-01 | Application baseline and usage permission verified | Actual usage/root/ref/branch | P01 | — | — | — |
| AC-02 | Actual accepted M09 handoff verified | Actual M09 G4 and handoff | P01 | — | — | — |
| AC-03 | Seventeen previous configuration files recorded and preserved | Initial/final 17 hashes | P01, P09, P10 | — | — | — |
| AC-04 | Actual installed environment and baseline quality results verified | Actual baseline quality/env | P01 | — | — | — |
| AC-05 | Actual authorized MCP requirement retrieval and provenance verified | Actual OMS-101 invocation and provenance | P02 | — | — | — |
| AC-06 | MCP requirement session closed and deactivated | Actual termination/deactivation | P02 | — | — | — |
| AC-07 | Exact business rules and API contract approved | Actual BR/API approval | P03 | — | — | — |
| AC-08 | Exact architecture, migration, file scope and test plan approved through G2 | Actual G2 path/migration/test scope | P03 | — | — | — |
| AC-09 | Only two approved new Hook configuration files created | Two exact setup hashes | P04 | — | — | — |
| AC-10 | Hook input validation, path policy and execution boundaries verified | H01–H20 and actual trust/argv | P04 | — | — | — |
| AC-11 | Actual PreToolUse protection verified | Actual E-H1 denial/no file | P04 | — | — | — |
| AC-12 | Actual PostToolUse quality feedback verified | Actual E-H2 post selection/verdict | P05 | — | — | — |
| AC-13 | Order Cancellation domain behavior implemented | Source diff and domain tests | P05, P06 | — | — | — |
| AC-14 | All approved state transitions verified | T01–T03/T05/T15 | P06 | — | — | — |
| AC-15 | Repeated cancellation idempotency verified | T04/T12/CT-05 | P06 | — | — | — |
| AC-16 | Cancelled order mutation and deletion protection verified | T05–T10/T18 | P06 | — | — | — |
| AC-17 | Order identity, item identity and monetary integrity preserved | T01/T02/T12/MGT-01 | P06 | — | — | — |
| AC-18 | Existing discount functionality preserved where applicable | T13 or T14 actual N/A | P06 | — | — | — |
| AC-19 | Application service and transaction boundaries verified | T04/T12/T16/CT | P06 | — | — | — |
| AC-20 | Cancellation endpoint and HTTP error contract verified | T17–T21 | P06 | — | — | — |
| AC-21 | New migration and ORM schema compatibility verified | MGT-01–04/11 | P06 | — | — | — |
| AC-22 | Populated database migration and foreign-key integrity verified | MGT-01/03/05/09 | P06 | — | — | — |
| AC-23 | Safe downgrade and cancelled-order downgrade rejection verified | MGT-06–08 | P06 | — | — | — |
| AC-24 | Cancellation concurrency behavior verified | CT-01–06 | P06 | — | — | — |
| AC-25 | Targeted tests and full regression suite successfully verified | Targeted/full actual results | P06, P07 | — | — | — |
| AC-26 | Ruff, formatting, mypy and dependency integrity checks verified | Actual lock/Ruff/format/mypy | P07 | — | — | — |
| AC-27 | Actual Architecture, Security and Test reviewer invocations recorded | Three named Skill/child records | P08-A–C | — | — | — |
| AC-28 | Review findings evaluated and blocking findings resolved | Actual findings and corrections/retests | P08-A–C, P09 | — | — | — |
| AC-29 | Final source diff, nineteen-file configuration manifest and deactivation verified | Final diff, nineteen hashes and deactivation | P09, P10 | — | — | — |
| AC-30 | No unauthorized mutation, external operation or Git delivery | Actual relevant trace and inventory | P01–P10 | — | — | — |
| AC-31 | Final engineering evidence and actual G4 human decision recorded | Actual report and separate G4 | P09 | — | — | — |
| AC-32 | Separately authorized local Git commit and final delivery integrity verified | Actual G5 and local commit verification | P10 | — | — | — |

| Record | Actual evidence |
|---|---|
| Actual AC-01–30 assessment and blocking risks | — |
| Actual accepted candidate snapshot / exact diff | — |
| Actual final engineering report reference | — |
| Actual G4 human decision and approval reference | — |
| Actual remaining limitations / conditions | — |
| Actual feature status | — |
| Actual G5 authorization status (separate) | — |

## 14. P10 — Human-only controlled Git delivery

P10 checklist only, never model command authority. Actual G4 accepted snapshot plus separate G5 exact branch/parent/paths/message. If missing/denied, no stage/commit; actual no-delivery evidence, AC-32 not PASS. No remote operation. Candidate message feat: add order cancellation feature; not approved until actual G5.

Exact LAB command reference (human-only, stop and independently inspect staged content before commit):

```powershell
# Human actual $approvedFeaturePaths array and $approvedCommitMessage.
git add -- $approvedFeaturePaths
if ($LASTEXITCODE -ne 0) { throw "Staging failed" }
git diff --cached --name-status
git diff --cached --check
if ($LASTEXITCODE -ne 0) { throw "Staged diff check failed" }
# STOP: human verifies staged paths and bytes against accepted snapshot.
# Only after actual G5 and staged content verification:
git commit -m $approvedCommitMessage
if ($LASTEXITCODE -ne 0) { throw "Commit failed" }
git rev-parse HEAD
git show --format=fuller --stat HEAD
git status --porcelain=v1 --untracked-files=all
```

Actual Git hook/config behavior checked; no bypass. Stage exact feature paths only, never git add ., no nineteen local configs/evidence/credentials. Verify accepted bytes vs staged blob bytes incl actual Git filters/line-ending behavior; if mismatch stop, no automatic normalization waiver. Actual single local commit parent original HEAD, changed paths and committed bytes equal accepted staged snapshot. Final branch unchanged, clean index, protected/local config hashes unchanged. Failure preserve actual index/commit/working tree; no reset/amend/recommit or push/PR/merge/tag/force.

| Record | Actual evidence |
|---|---|
| Actual G4 acceptance and exact frozen snapshot | — |
| Actual separate G5 decision, exact branch/parent/path array/message | — |
| Actual pre-stage HEAD/branch/index and hook/config review | — |
| Actual approved staged paths and staged diff/bytes comparison | — |
| Actual human staged verification decision | — |
| Actual commit command outcome and commit SHA | — |
| Actual parent/changed paths/tree/blob comparison | — |
| Actual final HEAD/branch/index and tracked status | — |
| Actual nineteen local hashes / protected inventory post-commit | — |
| Actual no remote operation evidence | — |
| Actual no-delivery evidence if denied/pending | — |
| Actual AC-32 status and delivery decision | — |

## 15. Consolidated Engineering Delivery Report — actual template

Ten stages and twelve blocks, no extra approval. Use external sanitized record, not persistent app file. Blank fields not evidence.

| Prompt ID | Responsibility | Actual record / status |
|---|---|---|
| D02-M10-P01 | Baseline Investigation & M09 Handoff | — |
| D02-M10-P02 | MCP Requirement Retrieval & Assessment | — |
| D02-M10-P03 | Business Rules, Architecture & G2 Planning | — |
| D02-M10-P04 | Feature-specific Hook Setup & Verification | — |
| D02-M10-P05 | Controlled Feature Implementation | — |
| D02-M10-P06 | Targeted Tests, Migration & Concurrency | — |
| D02-M10-P07 | Full Regression & Quality Verification | — |
| D02-M10-P08-A | Architecture Review | — |
| D02-M10-P08-B | Security Review | — |
| D02-M10-P08-C | Test Review | — |
| D02-M10-P09 | Evidence Aggregation & Human Acceptance | — |
| D02-M10-P10 | Controlled Git Delivery | — |

| Record | Actual evidence |
|---|---|
| Actual selected baseline and usage/M09 handoff | — |
| Actual MCP_LIVE provenance and approved business decisions | — |
| Actual G2/G3 scope and controls | — |
| Actual H/E-H evidence and source diff | — |
| Actual T/MGT/CT and full regression/quality | — |
| Actual three independent review findings and disposition | — |
| Actual nineteen-file integrity / deactivation | — |
| Actual 32 AC outcomes / remaining risks | — |
| Actual G4 human decision | — |
| Actual separate G5 / verified commit or no-delivery record | — |
| Actual technical rehearsal and PowerPoint visual acceptance (separate) | — |

| Decision dimension | Current documentation-stage status |
|---|---|
| Content material | Expected-output document prepared |
| Actual M09 → M10 runtime handoff | NOT READY |
| Actual application feature / technical acceptance | NOT VERIFIED |
| Actual G4 | PENDING |
| Actual G5 | NOT AUTHORIZED |
| Complete capstone delivery | NOT VERIFIED |
| Technical rehearsal / visual acceptance | PENDING |

## 16. Common mistakes, recovery and limitations

| Mistake | Correct evidence / action |
|---|---|
| Historical test count assumed baseline | Actual baseline node IDs/results |
| Expected ticket supplied to live prompt | Preserve confound; no actual retrieval claim |
| Candidate source assumed executable | Actual syntax/API/CLI/runtime verification |
| Pre no-objection treated as authorization | Actual one-time human decision |
| Ordinary denial treated as Hook enforcement | Actual attributed matched Pre block |
| Synthetic classifier PASS treated as live Post proof | Actual E-H2 evidence |
| Post FAIL treated as rollback | Preserve actual changed bytes |
| Hash equality treated as no transient mutation | Actual operation/process observation |
| HTTP 200 assumed data preservation | Actual aggregate and persistence snapshots |
| Parent rebuild assumed safe | Populated schema/row/FK/sequence tests |
| FK ON alone assumed no data loss | Actual child and all-table comparison |
| Downgrade blocked but schema changed | FAIL; verify unchanged revision/schema/data |
| Sleep-only concurrency test | Actual begin ordering and independent connections |
| FALLBACK used as discount verification | Actual absence reason, no PRIMARY PASS |
| Reviewer role simulated | Actual Skill activation and named child COMPLETE |
| G4 treated as G5 | Separate human approval |
| Staged content differs from accepted snapshot | Stop, preserve actual state |
| Local commit treated as remote delivery | Verify local scope only |

No automatic retry/reconnect/fallback, broad grants, sync/fix, cleanup/reset/stash/checkout/amend, broad process kill or remote operation. Separate approved recovery only; affected/full verification and affected reviews on changed snapshot. Current candidate migration reflection/transaction/sequence safety and Hook parser/version/path limits unverified. Actual M09 handoff and PRIMARY source not established. No verified sanitized fallback demo. Examples are not production migration or test results.

## Kaynaklar

- [M10 README](README.md)
- [M10 LAB](LAB.md)
- [M10 PROMPTS](PROMPTS.md)
- [M07 LAB](../module-07/LAB.md)
- [M08 LAB](../module-08/LAB.md)
- [M09 LAB](../module-09/LAB.md)
- [M09 EXPECTED-OUTPUTS](../module-09/EXPECTED-OUTPUTS.md)
- [Training standards](../../TRAINING-STANDARDS.md)
- [Pinned application source](https://github.com/Burakkylmz/order-management-api/tree/17ce10a712f7e8088f87b9e52c97c6e714f33855)

**Durum:** Step 05 expected outputs and blank actual registers prepared. Exact 18 BR, 60 cases, 12 prompt IDs, 32 AC, 19 paths preserved. Step 06 presentation not created. Actual execution, syntax/runtime validation, migration safety, test/review evidence, G4/G5 and technical rehearsal pending. No application source mutation or execution in this documentation stage.
