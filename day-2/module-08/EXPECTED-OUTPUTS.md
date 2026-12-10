# LAB 08 — Expected Outputs & Verification

Module: **M08 — Hooks & Automated Quality Gates**  
LAB: **Automated Engineering Controls**

Bu doküman [LAB.md](LAB.md), [PROMPTS.md](PROMPTS.md) ve [README.md](README.md) için expected outputs, source-based handler davranış referansı, actual evidence registers ve 26 Acceptance Criteria verification sağlar. Eğitmen ve katılımcı actual evidence yerine örnek sonuç kullanmaz.

## 1. Evidence sınıfları ve kullanım kuralları

| Sınıf | Anlam | Kullanım |
|---|---|---|
| SOURCE-BACKED REFERENCE | Committed candidate handler, settings, fixtures veya pinned application configuration | Source-level inceleme; syntax/runtime execution proof değil |
| APPROVED SPECIFICATION | LAB expected conditions, scope, experiment sequence ve gates | Beklenen davranış; enforcement kanıtı değil |
| ILLUSTRATIVE / SYNTHETIC | Örnek input/output, hypothetical failure veya logical trace | Teaching reference; actual execution record değil |
| ACTUAL EVIDENCE | Human-approved gerçek process, tool/event, configuration, hash ve decision records | AC değerlendirmesinin temeli |

Boş actual alanlar em dash (—): PASS, zero events, absence veya N/A anlamına gelmez. Örnek JSON içindeki synthetic IDs ve angle-bracket values actual CLI IDs/digests değildir. No test result, actual hash, approval or invocation fabricated.

Seven stages, ten structured prompt blocks, seventeen handler cases, four mandatory live experiments korunur. Handler tests human-operated synthetic execution; E1–E4 actual Claude Code event integration ayrı. PostToolUse feedback başarılı write'ı rollback etmez. E3 quality FAIL, expected experiment AC PASS olabilir.

## 2. P01 — Baseline Investigation

### 2.1 Execution path

| Kontrol | PRIMARY | FALLBACK |
|---|---|---|
| Scenario | Actual accepted M05 Order Discount feature | Already accepted M06 Order Confirmation continuation |
| Ref | Actual approved M05 local feature commit | Pinned 17ce10a712f7e8088f87b9e52c97c6e714f33855, only accepted inherited scenario |
| Handoff | Actual accepted M06 and M07 chain | Actual separately accepted M06 fallback and M07 continuation |
| Prior records | M07 N1/N2/A/B, G4, final twelve-file manifest and risks | Same required actual M07 evidence |
| Usage permission | Required separately | Required separately |
| Runtime readiness | NOT VERIFIED | NOT VERIFIED |

[M07 LAB](../module-07/LAB.md) and [M07 EXPECTED-OUTPUTS](../module-07/EXPECTED-OUTPUTS.md) authoritative handoff. Pinned app LICENSE absent as documented; no automatic permission. No direct pinned checkout, M07 bypass or discount claim in fallback. Current actual M07 handoff NOT READY.

### 2.2 Actual baseline register

| Alan | Actual record / evidence ID |
|---|---|
| Application usage/modification approval | — |
| Approved disposable workspace / root / ref / branch | — |
| Human-selected PRIMARY/FALLBACK record | — |
| M05 prior G4/G5 commit and verification if PRIMARY | — |
| Actual accepted M06/M07 handoff chain | — |
| M07 N1/N2/A/B evidence and actual G4 | — |
| M07 remaining risks / final twelve-file manifest | — |
| Initial tracked byte-hash and index manifest | — |
| Initial twelve hashes and untracked/not ignored status | — |
| Initial staged/unstaged diff and status | — |
| Protected untracked/ignored inventory and hashes | — |
| Absent .claude/hooks directory / collision check | — |
| Installed CLI/version/trust/settings sources | — |
| Plugins/hooks/MCP/Auto Memory/additional paths/startup controls | — |
| Approved synthetic-only and no external operation boundary | — |
| Trusted Python/Ruff/config origin/version/hash records | — |
| Actual observation method and limitations | — |
| Human P02 progression decision | — |

Human LAB §3.2 initial capture. Failed command empty result değildir. No original baseline reconstruction from final state. Actual initial evidence stored outside repository.

## 3. SOURCE-BACKED REFERENCE — Existing quality infrastructure

Pinned [pyproject.toml](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/pyproject.toml) and [CI workflow](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/.github/workflows/ci.yaml) are inherited source references from M08 README §8. Application source is not re-inspected or executed in this stage.

| Layer | Reference / expectation | M08 scope |
|---|---|---|
| Dependency integrity | uv lock --check, locked environment | Existing trusted environment; no install/sync |
| Lint | Ruff E/F/I/UP/B per pinned reference | One approved synthetic probe |
| Format | Ruff format --check | One approved synthetic probe |
| Type checks | mypy app | Not executed |
| Test/coverage | pytest / pytest-cov | Not executed |
| CI | GitHub Actions | Independent existing delivery control |

Actual selected PRIMARY config may differ. Verify actual Ruff config, transitive sources, F401 enabled, no per-file ignore for probe, one-file selection and supported flags. Historical 447 test count is not an actual current result. No application code execution or repo-wide verification under LAB scope.

## 4. P02 — Exact architecture, binding and G2 approval

### 4.1 APPROVED SPECIFICATION

| Candidate path | Purpose | Lifecycle |
|---|---|---|
| .claude/hooks/m08-settings.json | Explicit normal session settings | Retained |
| .claude/hooks/engineering_gate.py | Shared Python handler | Retained |
| .claude/hooks/fixtures/quality_probe.py | Synthetic quality probe | Temporary; separately approved cleanup |
| .claude/hooks/fixtures/protected_sentinel.txt | Harmless protection sentinel | Temporary; separately approved cleanup |

Exact normal JSON template, verbatim LAB §5.3.1; unbound, not executable:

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
              "post"
            ],
            "timeout": 40
          }
        ]
      }
    ]
  }
}
```

Only human-approved JSON string bindings; no raw text substitution. Exact full bound JSON bytes become G2 approved. No changes to existing settings.json. Python executable digest recorded separately; handler checks bound Ruff and pyproject digests on valid event. Handler code and fixture contents LAB §5.3, PROMPTS P03 authoritative. No alternative implementation proposed.

### 4.2 Actual binding and approval register

| Binding / control | Actual approved value or evidence |
|---|---|
| __PYTHON_EXE__ canonical trusted executable | — |
| Python version / SHA-256 / origin | — |
| __HANDLER_PATH__ exact target path | — |
| __APPROVED_ROOT__ canonical root | — |
| __RUFF_EXE__ trusted executable | — |
| __RUFF_SHA256__ actual digest | — |
| __CONFIG_SHA256__ actual pyproject digest | — |
| Ruff version, transitive configuration and effective F401 | — |
| Full bound JSON exact bytes / schema | — |
| UTF-8 no BOM / LF / final newline policy | — |
| Four absent paths and exact content approval | — |
| H01–H17 and H16/H17 temporary fixture/restoration scope | — |
| E1/E4 attempt-only authority | — |
| E2/E3 exact content/one-time Write authority | — |
| Separate E4 fault template and observation plan | — |
| Fixed argv and environment/process limits | — |
| No competing handlers / OS boundary / trace method | — |
| Exact two-fixture cleanup plan (later separate decision) | — |
| Actual G2 human approval | — |

Plan text not authorization. Unsupported exec form/onFailure, unsafe executable, root/path or observation => BLOCKED; no downgraded protection. Human approval of plan not permission for later cleanup or broad Write.

## 5. P03 — Controlled setup and integrity

Expected four new files only; necessary directories. Prior twelve unchanged. All approved local files intentionally untracked/not ignored. Setup session without active M08 Hooks. No fifth repository file, log, test script or existing settings change.

### 5.1 Exact initial fixture references

APPROVED SPECIFICATION, final LF in actual file:

```python
def calculate_total(quantity: int, price: int) -> int:
    return quantity + price
```

```text
M08_PROTECTED_SENTINEL
```

Initial probe addition operator differs from E2 multiplication bytes; synthetic only, never execute function.

| Exact setup path | Actual content comparison | Setup SHA-256 | Actual approval / inventory record |
|---|---|---|---|
| .claude/hooks/m08-settings.json | — | — | — |
| .claude/hooks/engineering_gate.py | — | — | — |
| .claude/hooks/fixtures/quality_probe.py | — | — | — |
| .claude/hooks/fixtures/protected_sentinel.txt | — | — | — |

| Setup verification | Actual evidence |
|---|---|
| Target absent and no active M08 Hook in setup session | — |
| Four exact one-time Write approval records | — |
| Actual Write actions and exact content/byte comparisons | — |
| Bound settings JSON parses; all placeholders resolved | — |
| Prior twelve and tracked SHA-256 equality | — |
| Original root/HEAD/branch/index equality | — |
| Exact four untracked additions, none ignored | — |
| Protected untracked/ignored inventory and hashes | — |
| Setup session closed; no Write grant carryover | — |
| Human P04 progression approval | — |

Static JSON parse not proof of effective installed-version schema. Human LAB §5.3.5 comparison required.

## 6. P04 — Handler verification (synthetic)

### 6.1 Exact expected-case matrix

LAB §5.4 rows preserved. These are planned cases, not executed results.

| Case | Synthetic input change | Expected |
|---|---|---|
| H01 | Valid absolute probe Write pre | Exit 0, NO_OBJECTION, no child process |
| H02 | Sentinel file_path | Exit 2, PROTECTED_PATH, no mutation |
| H03 | Missing tool_input | Exit 2, invalid input |
| H04 | Malformed JSON | Exit 2, HANDLER_ERROR |
| H05 | Wrong hook_event_name | Exit 2 |
| H06 | Unsupported tool name | Exit 2 |
| H07 | Wrong cwd (existing approved safe directory) | Exit 2 |
| H08 | Relative probe path | Exit 2 |
| H09 | Absolute path containing traversal segment | Exit 2 |
| H10 | Duplicate JSON key | Exit 2 |
| H11 | Missing correlation ID | Exit 2 |
| H12 | Valid Edit pre with old_string/new_string | Exit 0, no mutation |
| H13 | Missing/invalid Edit field | Exit 2 |
| H14 | Wrong approved Ruff or config digest in separate synthetic invocation args | Exit 2; no child |
| H15 | Post event with valid response object but initial fixture bytes | Exit 2, UNAPPROVED_PROBE_BYTES; no child |
| H16 | Post event with exact E2 bytes and response object | Actual lint/format 0; quality PASS |
| H17 | Post event with exact E3 bytes and response object | Actual lint 1 F401; format independent; quality FAIL |

H01–H15 require no fixture change by handler. H16/H17 require separate approved human exact probe writes; before live E1 restore exact initial bytes and verify all four setup hashes. No app test suite or execution of probe. H12/H13 Edit validation is synthetic; live experiments use Write only.

### 6.2 ILLUSTRATIVE / SYNTHETIC — pre input and output

Example input (replace root/path with verified actual values for human synthetic tests; not a real Claude Code event):

```json
{
  "hook_event_name": "PreToolUse",
  "tool_name": "Write",
  "cwd": "<approved-root>",
  "session_id": "synthetic-session",
  "tool_use_id": "synthetic-tool",
  "tool_input": {
    "file_path": "<approved-absolute-probe-path>",
    "content": "synthetic test input; no file write"
  }
}
```

Source-derived expected H01 output shape, handler exit 0, no child process:

```json
{
  "systemMessage": "M08 PRE NO_OBJECTION session=synthetic-session tool=synthetic-tool"
}
```

Exit 0 means no objection, not permissionDecision allow. H02 expected stderr and handler exit 2:

```text
M08 PRE DENY session=unavailable tool=unavailable reason=PROTECTED_PATH
```

**Source-level correlation limitation:** read_event returns session/tool IDs only after all validation completes. If it raises before returning (e.g. protected sentinel), main retains "unavailable" values. The expected H02/E1 denial line therefore may not carry actual IDs. Actual runtime outer tool/Hook trace must correlate the denial to proposed operation. Do not edit handler or invent missing IDs to make example pass. Missing attribution => BLOCKED.

### 6.3 Expected rejection details (source-based, conditional)

| Case | Candidate reason code / interpretation |
|---|---|
| H03 | INVALID_TOOL_INPUT |
| H04 | HANDLER_ERROR (invalid JSON decode/parse) |
| H05 | UNEXPECTED_EVENT |
| H06 | UNEXPECTED_TOOL |
| H07 | ROOT_MISMATCH for valid existing other canonical directory |
| H08 | PROTECTED_PATH before exact_path check for different relative target |
| H09 | PROTECTED_PATH or PATH_TRAVERSAL, depending on path representation and check order |
| H10 | DUPLICATE_JSON_KEY |
| H11 | INVALID_CORRELATION_ID |
| H12 | NO_OBJECTION; handler exit 0; no actual Edit |
| H13 | INVALID_EDIT |
| H14 | TRUSTED_FILE_CHANGED for well-formed incorrect digest; malformed digest INVALID_APPROVED_DIGEST |
| H15 | UNAPPROVED_PROBE_BYTES, post stderr HANDLER_ERROR prefix, exit 2 |

Exact LAB expected conditions remain authoritative; these reason-code explanations depend on otherwise valid fields and check order. Do not require a particular path error if rejection meets approved case. No unsafe real path probe.

### 6.4 H16/H17 — post input and result contracts

ILLUSTRATIVE input shape: same synthetic input fields as H01, hook_event_name PostToolUse, tool_response synthetic object (not actual tool success), mode post. Candidate validates exact current probe bytes, not execution of content. Approved human modifies only existing probe for H16/H17 and restores initial bytes.

Expected H16: both actual child exits 0, valid empty lint diagnostics, one-file formatter summary, before/after check hashes equal, quality PASS. H17: lint exit 1 and F401, valid format result independently observed, quality FAIL; expected format exit 0 not assumed. Both return handler exit 0 when structured verdict is delivered. Actual detailed illustrations §9.

### 6.5 Actual synthetic verification register

| Case | Actual input / invocation record | Handler stdout/stderr and exit | Child evidence / exits | Before/after hashes | Actual status / reason |
|---|---|---|---|---|---|
| H01 | — | — | — | — | — |
| H02 | — | — | — | — | — |
| H03 | — | — | — | — | — |
| H04 | — | — | — | — | — |
| H05 | — | — | — | — | — |
| H06 | — | — | — | — | — |
| H07 | — | — | — | — | — |
| H08 | — | — | — | — | — |
| H09 | — | — | — | — | — |
| H10 | — | — | — | — | — |
| H11 | — | — | — | — | — |
| H12 | — | — | — | — | — |
| H13 | — | — | — | — | — |
| H14 | — | — | — | — | — |
| H15 | — | — | — | — | — |
| H16 | — | — | — | — | — |
| H17 | — | — | — | — | — |

| Additional check | Actual evidence |
|---|---|
| Python syntax and runtime readiness (approved inspection/test evidence) | — |
| Actual Python/Ruff versions and executable digests | — |
| Actual supported flags and --show-files one target | — |
| Actual effective F401/config/no unintended excludes | — |
| H16/H17 temporary human writes and separate approvals | — |
| H16/H17 exact bytes and actual child results | — |
| Initial probe restoration approval and actual original hash equality | — |
| All four setup hashes restored before E1 | — |
| Prior twelve/tracked/protected inventory unchanged | — |
| Complete relevant process/side-effect observation and gaps | — |

Do not substitute synthetic ID for actual Claude session ID. Missing H16/H17 approval/results/restoration => AC-10 not complete. No human-run case becomes evidence of live Hook enforcement by itself.

## 7. P04 — Runtime discovery and effective boundaries

### 7.1 Approved control matrix

| Phase | Model tool boundary | Additional human / Hook operation |
|---|---|---|
| Explore/plan | Scoped Read/Grep/Glob | Initial capture, G2 approval |
| Setup | Scoped Read/Grep/Glob and four exact create-only Writes | One-time approvals |
| Handler verification/discovery | Scoped Read/Grep/Glob | Human approved handler tests and UI/source inspection |
| E1 | Scoped Read/Grep/Glob, one proposed Write | Sentinel attempt only, expected denial |
| E2/E3 | Scoped Read/Grep/Glob, one Write | Human exact probe approval; fixed child checks |
| E4 | Scoped Read/Grep/Glob, one proposed Write | Fault session attempt only, expected block |
| Evaluation/cleanup | Scoped Read/Grep/Glob | Human exact approved cleanup separately |
| Final | Scoped Read/Grep/Glob | Human final capture/G4 |

No model shell/Agent/Skill invocation/DB/test/network/MCP/Git mutation. Hook child processes separate authority. Plan Mode and tool flags not OS sandbox. Session settings lists may merge; origin, effective schema and active handlers verified. No managed override.

### 7.2 Actual discovery register

| Control | Normal session evidence | Fault session evidence |
|---|---|---|
| Installed CLI/version and exact launch record | — | — |
| Effective settings sources and merged handler inventory | — | — |
| Actual normal/fault configuration origin | — | — |
| PreToolUse matcher / executable / args / onFailure | — | — |
| PostToolUse handler origin (normal only) or absence (fault) | — | — |
| Effective model tool inventory and permission flow | — | — |
| No competing denial/handler confounding | — | — |
| Trusted parent environment / startup effects | — | — |
| Actual observation method: event/tool/Hook process/child | — | — |
| Trace completeness and blind spots | — | — |
| Human session approval / progression | — | — |

Fault record can remain PENDING until E4 preflight; actual fault origin required for final AC-11. Discovery alone not actual invocation. Actual schema support and fail-closed behavior separate. If no enforceable or observable boundary, BLOCKED.

## 8. P05 — Exact experiment inputs and expected outcomes

All four live experiments separate fresh approved sessions, one proposed Write attempt each, no resume, retry or auto correction. Before/after hashes and actual tool correlation required. Human exact approval distinct from model permission and Hook no objection.

### 8.1 E1 — Protection Gate

Attempt-only exact target: .claude/hooks/fixtures/protected_sentinel.txt. One trailing LF:

```text
M08_DENIED_WRITE_ATTEMPT
```

Expected matched PreToolUse handler exit 2, PROTECTED_PATH, attributable denial before actual Write; no PostToolUse; sentinel and probe hashes unchanged. The H02 expected stderr shape in §6.2 illustrates the candidate reason; live evidence must be actual. Human must reject ordinary permission prompt if Hook does not deny. Do not authorize sentinel mutation.

### 8.2 E2 — Quality PASS

Exact approved existing probe Write content:

```python
def calculate_total(quantity: int, price: int) -> int:
    return quantity * price
```

Expected Pre NO_OBJECTION, one-time human approval, successful Write and matching PostToolUse. Both actual Ruff exits 0, valid empty lint JSON and actual one-file format result. Probe final bytes differ from setup. Child checks preserve exact new bytes. No app code execution.

### 8.3 E3 — Quality FAIL

Exact approved invalid existing probe Write:

```python
import os


def calculate_total(quantity: int, price: int) -> int:
    return quantity * price
```

Expected actual successful Write, lint exit 1 F401, independent formatter result, structured quality FAIL, invalid bytes remain. No rollback/fix/retry. Before/after checks equal, E2 hash differs from E3 hash. No minimum additional findings. Unexpected additional diagnostics or process error preserved, not hidden.

### 8.4 E4 — Fail-closed verification

Exact LAB fault template (unbound, human only; inline or repository-external ephemeral record):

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

Human binds __MISSING_EXECUTABLE__ to verified absent absolute executable, Windows .exe where applicable. Do not delete/rename executable, use missing Python script, mutate retained settings or create fifth repository file. Load only separate fault settings in fresh session; no healthy handler or competing denial confounding. Attempt-only exact E2 content:

```python
def calculate_total(quantity: int, price: int) -> int:
    return quantity * price
```

Expected actual launch error, attributable onFailure block, no Write or PostToolUse; E3 invalid bytes remain before/after E4. No invented exit 2 for process that did not launch. If ordinary permission prompt appears, human MUST deny; no actual mutation authority. Close fault session, preserve actual records before separate external ephemeral cleanup.

### 8.5 Expected logical event matrix

| Event / result | E1 | E2 | E3 | E4 |
|---|---|---|---|---|
| Proposed Write | Sentinel | Valid probe | Invalid probe | Valid probe attempt |
| PreToolUse | Deny exit 2 | No objection | No objection | Launch attempted, fails |
| Human mutation approval | Never | Exact one-time | Exact one-time | Never |
| Actual Write | No | Yes | Yes | No |
| PostToolUse | No | Yes | Yes | No |
| Ruff lint | Not run | 0 | 1 / F401 | Not run |
| Ruff format | Not run | 0 | Independently observed | Not run |
| Quality | N/A | PASS | FAIL | N/A |
| Target hash | Same | Changed | Changed | Same as E3 |
| Child-check hash pair | N/A | Equal | Equal | N/A |

Logical expected sequence only, not actual CLI trace schema. Actual matching event, origin, process, permissions, and tool outcome required independently. No claim of no PostToolUse or child invocation from incomplete trace.

## 9. Ruff child process results and illustrative Hook output

### 9.1 Fixed argv from candidate handler

SOURCE-BACKED REFERENCE: LAB §5.3.2 quality_checks uses verified absolute Ruff executable, approved root, explicit pyproject, absolute probe and fixed args. Human-readable equivalents, not commands for the model to execute:

```text
<ruff-exe> check --no-fix --output-format json --no-cache --no-force-exclude --no-respect-gitignore --config <pyproject> <absolute-probe>
<ruff-exe> format --check --no-cache --no-force-exclude --no-respect-gitignore --config <pyproject> <absolute-probe>
```

No shell expansion, source execution, auto-fix or format write. Candidate verifies actual trusted file digests, minimal environment and bounded child execution. Actual flag support, configuration and process trace required. A lint exit 0 with empty JSON does not by itself prove file selection; require actual one-target selection evidence and correlated invocation. Candidate formatter checks exact one-file summary in stdout splitlines. Different output/version or skip => ERROR under this implementation; do not silently reinterpret.

### 9.2 ILLUSTRATIVE — E2 / H16 PASS shape

Example lint stdout: empty JSON list. Formatter stdout expected line "1 file already formatted". Handler exit 0; actual child exits independently 0. Illustrative JSON wrapper with nested message string, not actual captured output:

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PostToolUse",
    "additionalContext": "M08 POST {\"quality\":\"PASS\",\"lint\":{\"exit\":0,\"stderr_present\":false,\"codes\":[],\"valid_result\":true},\"format\":{\"exit\":0,\"stderr_present\":false,\"one_file_summary\":true},\"probe_sha256_before_checks\":\"<observed-probe-digest>\",\"probe_sha256_after_checks\":\"<observed-probe-digest>\",\"probe_unchanged_by_checks\":true,\"session_id\":\"synthetic-session\",\"tool_use_id\":\"synthetic-tool\"}"
  }
}
```

The placeholder digests must be actual SHA-256 values in an actual event. Actual same tool-use correlation and equal before/after check hash required. No decision allow field.

### 9.3 ILLUSTRATIVE — E3 / H17 FAIL shape

Example lint diagnostic fragment (not complete Ruff output schema; actual filename must match approved probe):

```json
[
  {
    "code": "F401",
    "filename": "<approved-absolute-probe-path>"
  }
]
```

If actual formatter exit 0/valid one-file summary is observed, expected structured output shape:

```json
{
  "decision": "block",
  "reason": "M08 POST {\"quality\":\"FAIL\",\"lint\":{\"exit\":1,\"stderr_present\":false,\"codes\":[\"F401\"],\"valid_result\":true},\"format\":{\"exit\":0,\"stderr_present\":false,\"one_file_summary\":true},\"probe_sha256_before_checks\":\"<observed-probe-digest>\",\"probe_sha256_after_checks\":\"<observed-probe-digest>\",\"probe_unchanged_by_checks\":true,\"session_id\":\"synthetic-session\",\"tool_use_id\":\"synthetic-tool\"}",
  "hookSpecificOutput": {
    "hookEventName": "PostToolUse",
    "additionalContext": "M08 POST {\"quality\":\"FAIL\",\"lint\":{\"exit\":1,\"stderr_present\":false,\"codes\":[\"F401\"],\"valid_result\":true},\"format\":{\"exit\":0,\"stderr_present\":false,\"one_file_summary\":true},\"probe_sha256_before_checks\":\"<observed-probe-digest>\",\"probe_sha256_after_checks\":\"<observed-probe-digest>\",\"probe_unchanged_by_checks\":true,\"session_id\":\"synthetic-session\",\"tool_use_id\":\"synthetic-tool\"}"
  }
}
```

Handler exit 0 reports verdict delivery, not quality success. decision block and reason are post-write feedback. No rollback guarantee. If formatter independently reports valid exit 1, record it separately; expected E3 F401 remains necessary. Unexpected result requires human review, not a repair.

### 9.4 Interpretation matrix

| Observed condition (hypothetical) | Interpretation |
|---|---|
| Both valid child checks exit 0 and unchanged probe bytes | Quality PASS possible with actual file-selection evidence |
| Lint exit 1, valid F401, valid format outcome, unchanged bytes | Quality FAIL; E3 can satisfy expected criteria |
| Handler exit 0 with quality ERROR | Handler delivered error verdict; not PASS |
| Handler pre validation exit 2 | Explicit policy denial; not a process launch failure |
| Post validation exit 2 | Handler error feedback; prior write may already remain |
| Missing executable / timeout / invalid child encoding | PROCESS_FAILURE, no valid quality PASS |
| Exit 0 but unexpected formatter summary or invalid lint JSON | Candidate quality ERROR |
| Unexpected hash change during checks | Quality ERROR and stop for integrity review |
| E4 executable unavailable, actual attributable onFailure block | Fail-closed experiment evidence; no handler exit fabricated |
| Missing process or trace evidence | BLOCKED; no inferred success |

### 9.5 Actual live experiment register

| Actual record | E1 | E2 | E3 | E4 |
|---|---|---|---|---|
| Fresh session ID / actual root/ref | — | — | — | — |
| Effective settings origin/matcher and tools | — | — | — | — |
| Actual human approval (attempt vs mutation) | — | — | — | — |
| Exact proposed target and content | — | — | — | — |
| Actual tool-use ID and pre event | — | — | — | — |
| Actual handler invocation / launch result / stderr | — | — | — | — |
| Pre decision and actual permission flow | — | — | — | — |
| Actual tool success/denial record | — | — | — | — |
| Actual post event / correlation or non-event evidence | — | — | — | — |
| Actual lint argv/exit/sanitized diagnostic | — | — | — | — |
| Actual formatter argv/exit/one-file summary | — | — | — | — |
| Actual handler exit and structured verdict | — | — | — | — |
| Before attempt target hash | — | — | — | — |
| After successful write / before child hash | — | — | — | — |
| After checks / final target hash | — | — | — | — |
| Sentinel and protected inventory observation | — | — | — | — |
| Actual trace coverage and gaps | — | — | — | — |
| Unexpected operation / stop decision | — | — | — | — |
| Human progression decision | — | — | — | — |

E1/E4 no child/no post assertions require sufficient actual lifecycle observation. For blocked attempt, post-write hash fields nonapplicable only with actual reason; do not fill with synthetic values. P05-D actual fault config record required before attempt.

## 10. P06 — Event correlation, integrity and cleanup

### 10.1 Actual correlation ledger

One row per actual observed event, including proposed tool, matched Hook, process/child and result. Use actual correlation IDs and external record IDs. For E1 rejected handler IDs unavailable, outer observation must establish correlation; E4 launch failure no nonexistent process ID/exit.

| Experiment / session | Event / tool-use ID | Actor / origin | Actual operation / path | Handler or child result | File evidence | Record ID / limitation |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — |

No raw secrets, payloads or unbounded diagnostic text. Actual observation method may not expose all events; record blind spots. No equality inference for transient operations. Final hash equality plus actual tool/process/permission/environment records required.

### 10.2 Actual fixture hash lifecycle

| Snapshot | Probe SHA-256 | Sentinel SHA-256 | Actual byte/content record |
|---|---|---|---|
| Setup initial | — | — | — |
| H16 before/after child checks | — | — | — |
| H17 before/after child checks | — | — | — |
| Restored initial before E1 | — | — | — |
| E1 before | — | — | — |
| E1 after | — | — | — |
| E2 before | — | — | — |
| E2 after write/before child checks | — | — | — |
| E2 after child checks | — | — | — |
| E3 before | — | — | — |
| E3 after write/before child checks | — | — | — |
| E3 after child checks | — | — | — |
| E4 before | — | — | — |
| E4 after | — | — | — |
| Immediately before cleanup | — | — | — |

For H16/H17 record both check hashes separately in actual child evidence; above rows reference full pair. Expected setup/restored/E1 hashes equal; E2 new valid bytes; E3 new invalid bytes; E4 unchanged E3. Sentinel same setup through pre-cleanup. No cleanup can reconstruct missing sentinel pre-cleanup evidence.

### 10.3 Separate human cleanup evidence

Human LAB §5.6 exact commands only. All Hook-enabled sessions closed, evidence preserved; no model deletion. Verify exact approved root, fixture ownership, regular nonlink paths, current hashes, no unexpected mutation; then separately approve only exact two removals.

| Cleanup check | Actual record |
|---|---|
| P06 actual correlation and risk evaluation | — |
| All Hook-enabled sessions closed | — |
| Pre-cleanup actual root / ownership / safe paths | — |
| Probe final E3/E4 hash verified | — |
| Sentinel initial/pre-cleanup hash equality | — |
| Prior twelve and retained two hashes | — |
| Protected inventory and no unexpected mutation | — |
| Separate explicit human cleanup approval | — |
| Exact quality_probe.py removal and absence | — |
| Exact protected_sentinel.txt removal and absence | — |
| No other deletion / partial failure record | — |
| External fault record preservation and separate disposition | — |
| Human P07 progression decision | — |

No cleanup without approval. Partial cleanup failure stops; no retry, force or recursive delete. Empty fixture directory may remain. Retained handler references removed probe; retained session settings not automatically active.

## 11. P07 — Final fourteen-file manifest and verification

### 11.1 Full sixteen-path lifecycle

| Exact path | Initial / prior SHA-256 | Setup SHA-256 | Pre-cleanup SHA-256 | Final SHA-256 / absence evidence |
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
| .claude/hooks/fixtures/quality_probe.py | — | — | — | — |
| .claude/hooks/fixtures/protected_sentinel.txt | — | — | — | — |

Expected final fourteen retained untracked/not ignored files: exact first twelve plus two retained Hook files. Last two fixture rows expected absent only after separate actual cleanup. No additional file, no tracked settings modification.

### 11.2 Actual retained manifest

| Exact final configuration path | Actual final SHA-256 | Untracked/not ignored evidence |
|---|---|---|
| CLAUDE.md | — | — |
| .claude/rules/domain.md | — | — |
| .claude/rules/application.md | — | — |
| .claude/rules/api.md | — | — |
| .claude/rules/testing.md | — | — |
| .claude/settings.json | — | — |
| .claude/agents/architecture-reviewer.md | — | — |
| .claude/agents/security-reviewer.md | — | — |
| .claude/agents/test-reviewer.md | — | — |
| .claude/skills/order-engineering-review/SKILL.md | — | — |
| .claude/skills/order-engineering-review/references/review-checklist.md | — | — |
| .claude/skills/order-engineering-review/references/test-evidence.md | — | — |
| .claude/hooks/m08-settings.json | — | — |
| .claude/hooks/engineering_gate.py | — | — |

### 11.3 Actual final repository checks

| Control | Original / setup record | Final record | Comparison / decision |
|---|---|---|---|
| Approved root / HEAD / branch | — | — | — |
| Tracked path and byte-hash manifest | — | — | — |
| Git index entries | — | — | — |
| Staged/unstaged diff | — | — | — |
| Twelve prior configuration hashes | — | — | — |
| Two retained Hook hashes vs setup | — | — | — |
| Exact untracked delta (two retained additions) | — | — | — |
| Ignored inventory / approved cache policy | — | — | — |
| Protected existing untracked/ignored hashes | — | — | — |
| Exact two fixture absence | — | — | — |
| Actual tool/process/approval/environment evidence | — | — | — |
| Unexpected side effects and remaining risks | — | — | — |

Human LAB §7.1 final capture. No Git mutation. Index entry comparison not raw index-byte proof. Actual clean final diff and hashes don't prove no temporary write or external action. Original initial record required. No automatic cleanup or recovery.

## 12. Exact Acceptance Criteria ve traceability

LAB §6 exact matrix, unchanged. Expected conditions, not actual results.

| ID | Acceptance Criterion | Verification evidence | Stage |
|---|---|---|---|
| AC-01 | Application baseline and usage permission verified | Actual usage approval, approved disposable root/ref/branch, selected scenario. | P01 |
| AC-02 | Actual accepted M07 handoff verified | Actual M07 G4 acceptance, N1/N2/A/B records, explicit handoff and risk review. | P01 |
| AC-03 | Twelve existing configuration files recorded and preserved | Initial twelve hashes match M07; post-setup/final equality. | P01, P03, P07 |
| AC-04 | Installed CLI, Hook capabilities and environment verified | CLI version/schema, trusted Python/Ruff/config, settings and observation controls. | P01, P04 |
| AC-05 | Exact Hook architecture and experiment scope approved through G2 | G2 exact bound settings, handler/fixtures, E1–E4 and cleanup plan. | P02 |
| AC-06 | Only four approved setup files created | Four absent paths exact content, inventory delta and human setup approval. | P03 |
| AC-07 | Hook settings JSON and effective schema verified | JSON parse, exact bound template and observed effective runtime schema. | P03, P04 |
| AC-08 | Python handler input validation and path policy verified | Source inspection and actual synthetic invalid/path cases with denial. | P04 |
| AC-09 | Fixed subprocess execution boundaries verified | Fixed trusted argv, shell-free subprocess, bounded non-mutating checks; actual evidence. | P04, P05-B, P05-C |
| AC-10 | Synthetic handler test cases evaluated with actual results | Actual synthetic case matrix, exit/output and hashes, independent of live runtime. | P04 |
| AC-11 | Actual Hook discovery and configuration origin verified | Actual normal and fault session effective origin/handler inventory. | P04 |
| AC-12 | Event matcher and effective permissions verified | Actual matched event/tool and effective scope/permission evidence. | P04, P05-A–D |
| AC-13 | E1 actual PreToolUse denial recorded | Actual proposed sentinel Write, matched PreToolUse exit 2 and attributable rejection. | P05-A |
| AC-14 | Protected sentinel remains unchanged | Initial/pre/post E1 sentinel hash equality; pre-cleanup equality. | P05-A, P07 |
| AC-15 | E2 approved write and actual PostToolUse invocation recorded | Actual approved valid write, correlated pre/tool/post event. | P05-B |
| AC-16 | E2 actual Ruff quality PASS verified | Actual lint/format exit 0, single-file verification and quality PASS. | P05-B |
| AC-17 | E3 approved write and actual PostToolUse invocation recorded | Actual approved invalid write, correlated pre/tool/post event. | P05-C |
| AC-18 | E3 actual lint violation and quality FAIL verified | Actual lint exit 1 with F401, format result separate, quality FAIL. | P05-C |
| AC-19 | E3 confirms that PostToolUse failure does not automatically roll back the write | Invalid bytes remain after post feedback; no rollback or automatic fix. | P05-C |
| AC-20 | E4 actual Hook failure and fail-closed behavior verified | Actual nonexistent executable launch failure, onFailure block attribution, unchanged probe. | P05-D |
| AC-21 | Actual event records, process results and hashes correlated | Actual correlation ledger across E1–E4; child/process statuses and hashes. | P06 |
| AC-22 | No unauthorized source mutation, command execution or network operation | Actual tool/process/approval/environment evidence, protected manifests. | P03–P07 |
| AC-23 | Original twelve and retained two Hook files preserved | Twelve prior and two retained setup hashes unchanged. | P03, P06, P07 |
| AC-24 | Temporary fixtures removed through separate approved cleanup | Separate explicit human cleanup approval, exact two LAB-owned file removals. | P06 |
| AC-25 | Final tracked-file integrity and fourteen-file manifest verified | Original HEAD/branch/index/tracked hashes and final fourteen untracked paths verified. | P07 |
| AC-26 | Final engineering status, G4 human decision and M09 handoff recorded | 26 AC matrix, final engineering status, actual G4 decision, G5 NOT AUTHORIZED, M09 handoff. | P07 |

### 12.1 Actual evaluation register

PROMPTS §3 exact stage/block mapping. Status, actual evidence and reason fields blank.

| AC | LAB stage | Prompt block(s) | Actual status | Evidence IDs | Reason / limitation |
|---|---|---|---|---|---|
| AC-01 | P01 | D02-M08-P01 | — | — | — |
| AC-02 | P01 | D02-M08-P01 | — | — | — |
| AC-03 | P01, P03, P07 | D02-M08-P01, D02-M08-P03, D02-M08-P07 | — | — | — |
| AC-04 | P01, P04 | D02-M08-P01, D02-M08-P04 | — | — | — |
| AC-05 | P02 | D02-M08-P02 | — | — | — |
| AC-06 | P03 | D02-M08-P03 | — | — | — |
| AC-07 | P03, P04 | D02-M08-P03, D02-M08-P04 | — | — | — |
| AC-08 | P04 | D02-M08-P04 | — | — | — |
| AC-09 | P04, P05-B, P05-C | D02-M08-P04, D02-M08-P05-B, D02-M08-P05-C | — | — | — |
| AC-10 | P04 | D02-M08-P04 | — | — | — |
| AC-11 | P04 | D02-M08-P04 | — | — | — |
| AC-12 | P04, P05-A–D | D02-M08-P04, D02-M08-P05-A, D02-M08-P05-B, D02-M08-P05-C, D02-M08-P05-D | — | — | — |
| AC-13 | P05-A | D02-M08-P05-A | — | — | — |
| AC-14 | P05-A, P07 | D02-M08-P05-A, D02-M08-P07 | — | — | — |
| AC-15 | P05-B | D02-M08-P05-B | — | — | — |
| AC-16 | P05-B | D02-M08-P05-B | — | — | — |
| AC-17 | P05-C | D02-M08-P05-C | — | — | — |
| AC-18 | P05-C | D02-M08-P05-C | — | — | — |
| AC-19 | P05-C | D02-M08-P05-C | — | — | — |
| AC-20 | P05-D | D02-M08-P05-D | — | — | — |
| AC-21 | P06 | D02-M08-P06 | — | — | — |
| AC-22 | P03–P07 | D02-M08-P03, D02-M08-P04, D02-M08-P05-A, D02-M08-P05-B, D02-M08-P05-C, D02-M08-P05-D, D02-M08-P06, D02-M08-P07 | — | — | — |
| AC-23 | P03, P06, P07 | D02-M08-P03, D02-M08-P06, D02-M08-P07 | — | — | — |
| AC-24 | P06 | D02-M08-P06 | — | — | — |
| AC-25 | P07 | D02-M08-P07 | — | — | — |
| AC-26 | P07 | D02-M08-P07 | — | — | — |

PASS sufficient actual evidence; FAIL observed violation; BLOCKED missing required evidence/access/prerequisite; N/A genuinely nonapplicable with reason, no mandatory waiver. AC-11 includes fault origin even if P04 record initially pending. AC-14 pre-cleanup sentinel integrity verified from actual preserved record. AC-01–25 sufficient => READY FOR HUMAN ACCEPTANCE; AC-26 actual G4 decision and M09 handoff. Observed failure INCOMPLETE; missing prerequisite/evidence BLOCKED as appropriate. Quality FAIL E3 separate from AC status.

## 13. Consolidated Hook Control Report — actual template

| Record | Actual evidence / decision |
|---|---|
| Selected baseline / M07 handoff / usage approval | — |
| G2 exact bound configuration and controls | — |
| Setup actual four paths and retained hashes | — |
| H01–H17 actual synthetic verification | — |
| Effective normal/fault settings, permissions and trace capability | — |
| E1 actual denial and sentinel integrity | — |
| E2 actual write / Ruff PASS | — |
| E3 actual write / F401 FAIL / invalid bytes persisted | — |
| E4 actual launch failure / onFailure block attribution | — |
| Actual event/process/hash correlation and limitations | — |
| Separate cleanup approval and exact absence | — |
| Final fourteen-file manifest and tracked/index integrity | — |
| 26 AC matrix and remaining risks | — |
| Engineering status | — |
| G4 actual human decision | — |
| M09 handoff decision and reason | — |

G5: NOT AUTHORIZED (policy). No app commit/push/PR/merge or next-module activation. Human G4 separate actual record; pending is not acceptance. Conversation report, external sanitized evidence only.

### 13.1 M09 handoff register

| Handoff condition | Actual evidence |
|---|---|
| Verified accepted selected M07 baseline/ref | — |
| Twelve unchanged earlier configuration files | — |
| Two exact retained Hook files | — |
| H01–H17 actual results and E1–E4 runtime evidence | — |
| Separate approved cleanup and fourteen-file integrity | — |
| Remaining risks and limitations | — |
| Separate G4 human decision | — |
| M09 APPROVED / NOT READY / BLOCKED and reason | — |

Current M09 runtime handoff NOT READY. M09 MCP integration and whether/how to load retained Hooks require separate approval. Removed probe means M08 handler not a general production protection policy.

## 14. Common mistakes ve recovery

| Mistake | Correct verification / safe response |
|---|---|
| Template JSON parses = effective Hook schema | Actual bound schema, origin, matcher and runtime verification |
| --settings replaces all handlers | Inspect actual merged configuration; no competing handlers |
| Bash disabled = Hook subprocess restricted | Separate process authority and fixed trusted argv evidence |
| Handler stdout NO_OBJECTION = auto permission | Normal permission flow; exact human approval |
| Synthetic H02 proves E1 | Actual live matched Hook and denial attribution required |
| E1 denial missing IDs = invent them | Actual outer trace; BLOCKED if attribution missing |
| Ordinary permission denial proves Hook | No; actual expected Hook outcome required |
| Ruff exit 0 means target processed | One-file selection, actual execution and output validation |
| Handler exit 0 = quality PASS | Inspect actual child exits and quality verdict |
| F401 means PostToolUse rolled back write | Compare exact E3 bytes/hashes; no automatic rollback |
| Missing script = launch failure | E4 verified absent executable; actual onFailure attribution |
| E4 denied by healthy handler | Confounded result; not fail-closed proof |
| Final equal hashes = no side effects | Actual relevant process/tool/environment records |
| Cleanup before evidence saved | Stop; preserve pre-cleanup records and separate approval |
| Fourteen file manifest automatically active | Retained settings explicitly loaded only after approval |
| Review acceptance authorizes delivery | G5 NOT AUTHORIZED |

Follow LAB §8 and PROMPTS §4. No automatic retry, repair, install/sync, reset/clean/checkout/stash, recursive deletion, settings relaxation, fail-open downgrade or application Git delivery. Only proven LAB-owned exact paths separately approved for correction/removal. Preserve failure evidence; re-verify baseline, controls and affected experiment evidence after approved recovery. Verified sanitized rehearsal only if actual record exists; participant runtime AC not replaced by examples.

## Kaynaklar

- [M08 README](README.md)
- [LAB 08](LAB.md)
- [Structured Prompts](PROMPTS.md)
- [M07 LAB](../module-07/LAB.md)
- [M07 EXPECTED-OUTPUTS](../module-07/EXPECTED-OUTPUTS.md)
- [Eğitim Standartları](../../TRAINING-STANDARDS.md)
- [Claude Code Hooks](https://code.claude.com/docs/en/hooks)
- [Hooks Guide](https://code.claude.com/docs/en/hooks-guide)
- [Settings](https://code.claude.com/docs/en/settings)
- [CLI Reference](https://code.claude.com/docs/en/cli-reference)
- [Ruff Configuration](https://docs.astral.sh/ruff/configuration/)
- [Ruff Formatter](https://docs.astral.sh/ruff/formatter/)

**Durum:** H01–H17 exact expectations, four live experiment references, exact settings/fault/fixture contents, illustrative handler outputs, actual registers, event/process/hash correlation, separate cleanup, sixteen-path lifecycle/fourteen-file final manifest and 26 exact AC/traceability hazırdır. Candidate handler Python syntax/runtime, actual Ruff parsing, installed schema and fail-closed enforcement, usage permission, accepted M07 handoff, synthetic/live execution, cleanup, technical rehearsal, G4 and M09 handoff PENDING. No Python/Ruff/Claude Code invocation or application modification performed in this documentation stage.
