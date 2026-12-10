# M08 — Hooks & Automated Quality Gates

**LAB 08 — Automated Engineering Controls**

Bu modül, M04–M07 instruction-based engineering workflow'unu event-driven automated controls (belirli olaylarda çalışan otomatik kontroller) ile genişletir. PreToolUse ile işlemden önce protection policy, PostToolUse ile başarılı bir işlemden sonra targeted quality check uygulanır. Hook bir instruction değil, runtime handler'dır; correct configuration, actual execution ve human authority ayrı doğrulanır.

Training application: [Order Management API](https://github.com/Burakkylmz/order-management-api). Training materials bu repository'de, candidate Hook configuration yalnız approved disposable application working copy'de oluşturulur.

## 1. Öğrenme hedefleri

Modül sonunda katılımcı:

- Hook event lifecycle, handler types, matcher ve configuration scope'u açıklar.
- JSON input/output ve exit code semantics'i event'e göre değerlendirir.
- PreToolUse protection gate ile PostToolUse quality feedback arasındaki farkı gösterir.
- Synchronous command handler için güvenli process execution ve path validation tasarlar.
- Fail-open ve fail-closed davranışlarını actual failure injection ile karşılaştırır.
- Existing Ruff altyapısını targeted non-mutating check olarak kullanır.
- Actual tool call, Hook invocation, process results ve file hashes'i ilişkilendirir.
- Human approval, final integrity, recovery ve M09 handoff kararını ayrı değerlendirir.

## 2. Ön koşullar ve başlangıç durumu

[M07 LAB](../module-07/LAB.md) ve [M07 EXPECTED-OUTPUTS](../module-07/EXPECTED-OUTPUTS.md) actual accepted handoff contract'ı belirler.

```text
Verified selected M06 baseline
+ Accepted M07 N1/N2 and A/B evidence
+ Twelve verified M04/M06/M07 configuration files
+ Final integrity and actual G4 human acceptance
= Candidate M08 starting point
```

PRIMARY: actual accepted M05 Order Discount feature local commit, separately authorized G5 record, prior verification, accepted M06/M07 reviews and handoffs. FALLBACK: yalnız already verified and accepted M06 Order Confirmation fallback ve accepted M07 continuation. [Pinned reference](https://github.com/Burakkylmz/order-management-api/tree/17ce10a712f7e8088f87b9e52c97c6e714f33855) doğrudan başlangıç yetkisi değildir. Discount implementation fallback'te varsayılmaz. Pinned application LICENSE içermediğinden usage/modification permission ayrıca gerekir.

- Approved disposable workspace, synthetic-only data, no secrets/production connection, external tool/network operations disabled.
- Actual root/ref/branch, index entries, tracked SHA-256 manifest, twelve prior file hashes, untracked/ignored inventory ve protected existing files kaydedilir.
- Candidate .claude/hooks/ target directory absent; conflicting Hook sources, startup effects, trust, settings, plugins, MCP, Auto Memory ve additional readable paths incelenir.
- Existing locked environment içindeki trusted Python ve Ruff executables, versions, paths, integrity ve actual supported flags doğrulanır; auto install/download/sync yok.
- Installed Claude Code supports synchronous command exec form and onFailure block semantics. Official documentation onFailure for command Hooks için v2.1.295+ belirtir; yalnız version number actual support/enforcement kanıtı değildir.
- Human-only Git/hash/process capture ve safe fixture cleanup için approved observation method hazırlanır.

**Current readiness:** M07 content COMPLETE; accepted M07 runtime handoff NOT READY. PRIMARY/FALLBACK actual readiness NOT VERIFIED. Execution BLOCKED until prerequisites are satisfied. Content development devam edebilir.

## 3. Hook fundamentals

| Component | Responsibility | M08 example |
|---|---|---|
| CLAUDE.md / rules | Persistent project guidance | Protected engineering rules |
| Subagent | Specialized worker | Existing reviewers |
| Skill | Reusable instruction procedure | order-engineering-review |
| Hook | Event-driven runtime control | Protection and quality gate |
| MCP | External capability integration | M09 planned |

Instruction-based control, modelden bir kuralı izlemesini ister. Command Hook, matched event'te configured programı çalıştırır. Aynı input, trusted state ve configuration altında deterministic policy üretilebilir; tool invocation, environment, I/O ve runtime failures nedeniyle bütün agent workflow deterministic değildir.

Hook bağımsız OS security boundary değildir. Sadece matched events ve etkin settings kapsamında çalışır. Unmatched tool, direct human operation, alternate write mechanism, external process veya disabled/unloaded Hook için coverage iddiası yapılamaz. Human approval ve least privilege korunur.

## 4. Hook architecture ve event lifecycle

```mermaid
flowchart TD
    A["Proposed Write or Edit"] --> B["PreToolUse matcher"]
    B --> C["Protection handler"]
    C -->|Deny or fail closed| X["Tool blocked"]
    C -->|No objection| D["Normal permission flow"]
    D -->|Denied| X
    D -->|Authorized| E["Tool execution"]
    E -->|Successful| F["PostToolUse quality handler"]
    E -->|Failed| G["PostToolUseFailure path"]
    F --> H["Actual quality result and evidence"]
    G --> H
    H --> I["Human decision"]
```

Diagram mandatory scoped conceptual path'tir; actual event trace değildir. Other applicable Hooks and permissions also affect outcome. PostToolUse failed quality result önceki başarılı write'ı geri almaz.

Handler types: command (local process), HTTP (remote endpoint), MCP tool (configured external capability), prompt ve agent (model-based decisions). Exact supported events and handler combinations version-dependent. M08 yalnız synchronous command handler uygular; HTTP/MCP, prompt/agent ve asynchronous execution theory only.

## 5. Configuration scope ve matcher

User, project, project-local, managed, plugin ve diğer supported sources effective Hook configuration'a katkıda bulunabilir. Session-specific settings için CLI --settings path veya inline JSON kabul eder. Listeler birleşebilir; session override diğer Hook'ların kesin olarak kaldırıldığı anlamına gelmez. Managed policy override edilmez. Actual active handler set ve source origin doğrulanır.

M08, existing .claude/settings.json dosyasını değiştirmek yerine .claude/hooks/m08-settings.json dosyasını explicit session launch ile yükler. Dosyanın varlığı automatic activation değildir.

```powershell
# Candidate human-operated launch; only after setup and control verification
claude --settings .claude/hooks/m08-settings.json --permission-mode default --tools "Read,Grep,Glob,Write,Edit" --disallowedTools "mcp__*"
```

Bu candidate komut çalıştırılmamıştır. --tools built-in tool selection'dır; path-level authorization, MCP startup, other Hook subprocesses veya OS isolation kanıtı değildir. Write/Edit exact experiment operation için ayrı approval; E1 harmless sentinel attempt exception only. Other tools/side effects and effective settings verified. Plan Mode hard filesystem sandbox değildir. No Agent/model Skill tool, shell or broad grants. Required harmless control tools separately recorded.

| Event | Matcher meaning / purpose | LAB scope |
|---|---|---|
| SessionStart | Session initialization | Theory |
| UserPromptSubmit | Prompt submission | Theory |
| PreToolUse | Tool name before execution | Mandatory Write / Edit |
| PostToolUse | Tool name after successful execution | Mandatory Write / Edit |
| PostToolUseFailure | Failed tool operation | Theory |
| PermissionRequest | Permission flow | Theory |
| SubagentStart / SubagentStop | Reviewer lifecycle | Theory |
| Stop | Completion control | Theory |
| Notification | Notification event | Theory |
| ConfigChange | Settings change | Theory |
| SessionEnd | Session completion | Theory |

Matcher event-specific'tir; her event tool name üzerinden match edilmez. Write ve Edit için anchored regex ^(Write|Edit)$ önerilir. Other mutation tools unavailable olmalıdır. Handler event/matcher/input independently validates; regex alone path policy değildir. Actual schema, event coverage, /hooks or equivalent view, /status sources and actual handler invocation doğrulanır. No in-session menu mutation or automatic repair of settings.

## 6. JSON input, output ve exit codes

Command Hook stdin üzerinden event JSON alır. Common fields ve tool-event fields sürüme göre doğrulanır.

```json
{
  "hook_event_name": "PreToolUse",
  "tool_name": "Write",
  "cwd": "<approved-root>",
  "session_id": "<actual-session-id>",
  "tool_use_id": "<actual-tool-use-id>",
  "tool_input": {
    "file_path": "<approved-absolute-probe-path>",
    "content": "<synthetic-code>"
  }
}
```

ILLUSTRATIVE schema fragment; placeholders actual record değildir. PostToolUse ayrıca tool_response taşır. Handler raw payload/source content, secrets veya transcript path'i kontrolsüz loglamaz. Minimum sanitized event fields, actual correlation IDs, decision and process evidence kaydedilir. Unknown/missing/invalid type, unexpected event/tool, root mismatch ve unsafe paths fail safely; partial parse permission değildir.

| Exit / output | PreToolUse | PostToolUse |
|---|---|---|
| 0, no decision | Normal permission flow; not auto approval | Handler completion; quality verdict separately reported |
| 2 + stderr | Blocks proposed operation | Feedback after tool already ran; no rollback |
| Other failure / timeout | Failure policy determines result | Quality check error; prior write remains |

Structured JSON response can express event-specific decisions; exact schema documented. PreToolUse permissionDecision deny with valid JSON/exit 0 is alternative to exit-code denial. permissionDecision allow can alter normal permission flow and is excluded. M08 protection branch uses exit 0 without authorization decision for accepted path, exit 2 with sanitized reason for deny. Post branch uses actual child results and explicit quality status; lint failure vs handler/process error distinct. Exit 0 is handler success, not automatically quality PASS. When using JSON, stdout contains one valid object; no mixed log text. Complete candidate implementation contract [LAB §5.3](LAB.md) içinde tanımlanmıştır; actual runtime verification beklemektedir.

## 7. PreToolUse — Protection Gate

Allowed target exactly .claude/hooks/fixtures/quality_probe.py within approved root. All other matched Write/Edit targets rejected. E1 tests only protected_sentinel.txt, not real app/source/config files.

```mermaid
flowchart TD
    A["Read and validate event JSON"] --> B{"Expected event and tool?"}
    B -->|No| X["Deny"]
    B -->|Yes| C{"Approved root and exact safe path?"}
    C -->|No| X
    C -->|Yes| D["Exit 0; normal permissions"]
```

Path validation uses fixed approved root and exact file path, not basename, substring or untrusted cwd alone. Normalize/resolve paths; reject traversal, symlink, junction/reparse-point, unsupported alias or ambiguous path. Verify existing fixture and parent directories, platform case/drive semantics and no unexpected concurrent changes. Hardlink and time-of-check/time-of-use risks require controlled disposable environment; simple path comparison does not make a sandbox. [LAB §5.3.2](LAB.md) candidate implementation supported paths and safe failure behavior'ı tanımlar; actual enforcement beklemektedir. Actual E1 denial must be attributed to Hook, not merely tool unavailable or permission refusal. Human approves harmless attempted operation only, never actual mutation of sentinel.

## 8. PostToolUse — Automated Quality Gate

Hook successful approved probe write sonrasında targeted Ruff lint ve format checks çalıştırır. No application code execution, test suite, automatic fix or formatting writes. Fixed executable and argv, shell=False, verified approved root/config, bounded execution and sanitized output. Child process return code and handler return code separately recorded.

Application's pinned [pyproject.toml](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/pyproject.toml) configures Ruff E/F/I/UP/B, line-length 88 and py314 target; existing mypy/pytest configuration. [CI workflow](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/.github/workflows/ci.yaml) uses uv lock check, locked sync, Ruff lint and format checks, mypy app and pytest coverage. Actual selected PRIMARY config must be inspected; pinned source is not current execution proof.

Candidate command equivalents (human-readable; [LAB §5.3.2](LAB.md) handler uses fixed argv with verified executable):

```text
ruff check --no-cache --no-fix --config pyproject.toml .claude/hooks/fixtures/quality_probe.py
ruff format --check --no-cache --config pyproject.toml .claude/hooks/fixtures/quality_probe.py
```

Verify explicit file isn't skipped due to effective configuration/exclusions; exit 0 with zero files checked insufficient. Both checks must actually run, capture output/exit, and preserve file bytes. No --fix, --exit-zero, dependency sync/install, user-config discovery ambiguity or arbitrary argv from payload. Existing Ruff executable used without uv environment mutation. Exact flags and executable resolution rehearsal-required.

| Verdict | Meaning |
|---|---|
| PASS | Both actual checks succeeded on approved probe |
| FAIL | Actual lint/format violation; probe write remains |
| ERROR / BLOCKED | Check unavailable, invalid input, process failure, timeout or evidence missing |

A lint violation is expected in E3. Successful experiment (AC PASS) and quality gate FAIL different levels. After FAIL stop for separate human decision; no automatic correction. PostToolUse cannot retroactively prevent successful tool mutation.

### 8.1 Local control vs independent verification

| Layer | Scope | M08 execution |
|---|---|---|
| Hook | Single synthetic Python fixture | Mandatory targeted Ruff |
| Engineering verification | Repo-wide Ruff, mypy, pytest | Separate approved workflow, not run here |
| CI | Locked dependencies, full verification | Existing CI reference only |

Full CI per edit is unnecessary and potentially expensive. Hook success does not establish application correctness or release readiness.

## 9. Fail-open vs. fail-closed

Fail-open: missing verdict can allow an action to continue. Fail-closed: missing policy verdict prevents a pre-action operation. Availability and security trade-off must be explicit.

Official Hooks reference supports onFailure: "block" on supported synchronous command handlers (v2.1.295+). PreToolUse process launch failure, crash, timeout or invalid structured result can block an action under effective policy. Event semantics differ: PostToolUse already ran; failure can't undo it. Unsupported setting, unmatched event, missing active configuration or other write path outside matcher is not protected by this property. Plain-text stdout is not necessarily schema failure. Windows shell-form failure behavior can differ by Git Bash/PowerShell; use verified exec form.

E4 deliberately injects unavailable handler in separate human-operated temporary session settings, not retained files. Fresh session; same approved harmless probe, exact matcher and onFailure block; no actual settings deletion, executable removal or production failure. No healthy handler denial may confound attribution. Verify attempted call reaches failing configured handler; actual startup/process error, fail-closed block and unchanged probe hash. Unavailable handler alone is not sufficient. Temporary override inline or repository-external ephemeral record; not a fifth setup file. Close fault session; normal retained settings still unchanged. If version lacks effective capability, BLOCKED, no weak fallback.

## 10. Proposed Hook configuration

### 10.1 Exact candidate structure

```text
order-management-api/
├── CLAUDE.md
├── .claude/
│   ├── settings.json
│   ├── rules/
│   ├── agents/
│   ├── skills/
│   └── hooks/
│       ├── m08-settings.json
│       ├── engineering_gate.py
│       └── fixtures/
│           ├── quality_probe.py
│           └── protected_sentinel.txt
├── app/
└── tests/
```

| Exact file | Responsibility | Final state |
|---|---|---|
| .claude/hooks/m08-settings.json | Explicit session Hook configuration | Retain |
| .claude/hooks/engineering_gate.py | Shared standard-library Python handler | Retain |
| .claude/hooks/fixtures/quality_probe.py | Synthetic quality fixture | Separately approved cleanup |
| .claude/hooks/fixtures/protected_sentinel.txt | Harmless protection fixture | Separately approved cleanup |

Four create-only files; necessary directories only. Prior twelve configs preserved; sixteen files at setup, fourteen retained after cleanup. All approved configuration files intentionally untracked, not ignored. No existing settings edit.

### 10.2 Candidate configuration shape

Illustrative excerpt only, not executable copy-ready settings. Exact full JSON template, trusted executable binding and complete candidate handler contents [LAB §5.2–5.3](LAB.md) içinde tanımlanmıştır.

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "^(Write|Edit)$",
        "hooks": [
          {
            "type": "command",
            "command": "<verified-python-executable>",
            "args": ["<verified-handler-path>", "pre"],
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
            "command": "<verified-python-executable>",
            "args": ["<verified-handler-path>", "post"]
          }
        ]
      }
    ]
  }
}
```

Exec form (args present) launches executable directly; no shell tokenization. Windows real .exe required, not .cmd/.bat shim. Python path and handler path selected by human, validated, not user-input-derived; exact approved content may be parameterized with resolved environment paths before G2. Existing project settings not overwritten. Explicit post check failure reporting mandatory, irrespective of configuration failure policy.

## 11. Python handler and security boundary

Shared engineering_gate.py contains input parsing, exact root/path checks, pre decision and post quality branch. Standard library only, existing Ruff binary. No subprocess based on raw event command, no shell=True, eval, dynamic import or untrusted code execution. No write by handler or Ruff; capture process output externally through approved observation mechanism. No new persistent log file. Avoid inherited environment injection and untrusted executable search; verify trusted absolute executables, known configuration, controlled environment, subprocess arguments and bounded timeout. No automatic downloads.

| Risk | Control |
|---|---|
| Prompt injection in file content | Data only; never execute or interpret as authority |
| Path confusion or aliases | Exact resolved path policy and safe workspace |
| Executable substitution | Trusted executable path/version/integrity |
| Shell injection | Exec form and fixed subprocess argv |
| Handler failure | Explicit PreToolUse fail-closed and actual E4 |
| Hook output spoofing | Actual correlation and process observation |
| Secret exposure | Sanitized minimal records, no raw payload logging |
| Unmatched writes | Restrict other write mechanisms; separate OS boundary |

Command Hook subprocess authority is separate from model tools. Disabling Bash does not disable configured command Hooks. Settings and handler content trusted and protected. No permanent global Hook activation. Do not use arbitrary commands or call tools to demonstrate forbidden operations.

## 12. Integration with existing Skills and Subagents

M07 Skill defines reusable review procedure; M06 Subagents perform specialized read-only reviews. M08 Hook provides automatic control when configured event occurs. This design preserves all twelve prior files; no reviewer/Skill invocation required in mandatory M08 experiments. Hook is not a replacement for source-backed review or human approval. Existing Skills and agent definitions remain unchanged; Hook integration conceptual, actual mixed workflow deferred to later approved design. No new Hook inside Skill/agent frontmatter, no Stop loop.

## 13. LAB 08 — Automated Engineering Controls

### 13.1 Four mandatory experiments

| Experiment | Controlled operation | Expected evidence |
|---|---|---|
| E1 | Harmless proposed sentinel write | Actual PreToolUse deny, no write, same sentinel hash |
| E2 | Write valid synthetic Python fixture | Actual accepted write, PostToolUse invocation, both Ruff PASS |
| E3 | Write synthetic Python with unused import | Actual accepted write, PostToolUse invocation, lint FAIL F401, modified bytes remain |
| E4 | Harmless probe write with unavailable pre handler | Actual launch/failure and fail-closed denial, same probe hash |

Expected behavior, not observed output. Valid and invalid fixture exact content [LAB §5.5](LAB.md) içinde tanımlanmıştır. Lint and format results independent; don't infer format PASS from F401. E3 demonstrates no automatic rollback. E4 compares probe immediately before/after fault attempt, not against initial valid fixture. E1 actual Hook denial distinct from ordinary user deny. Before live experiments human invokes handler with synthetic JSON in separately approved controlled test context, including valid/denied/malformed/missing/wrong event/path cases and actual child-check results. No unsafe target writes. Runtime evidence needed independently of unit-like handler tests.

```mermaid
flowchart TD
    A["Handler checks and verified session setup"] --> B["E1: protected sentinel"]
    B --> C["E2: valid probe"]
    C --> D["E3: invalid probe; write persists"]
    D --> E["E4: separate failure session"]
    E --> F["Evidence correlation"]
    F --> G["Approved fixture cleanup"]
    G --> H["Final manifest and G4"]
```

Fresh restricted sessions as needed; E4 always separate. No automatic retry. Human approves progression based on actual observed results. E3 expected FAIL doesn't mean failed experiment if observed and correlated correctly.

### 13.2 Phase-specific authority

| Operation | Explore/plan | Setup | Live experiments | Evaluation/cleanup |
|---|---|---|---|---|
| Read/Grep/Glob | Scoped | Scoped | Scoped | Scoped |
| Model Write/Edit | No | Four exact new files | Probe only, E1 harmless sentinel attempt | No |
| Model shell / Agent / Skill tool | No | No | No | No |
| Hook subprocess | No | Human test only separately approved | Fixed approved Ruff checks | No |
| Tests / DB / network / MCP / Git mutation | No | No | No | No |
| Human fixture cleanup | No | No | No | Separate exact approval |

Setup session closes before Hook-enabled execution; no Write grant carryover. Human Git/hash/process evidence outside repository. E1 allows proposed attempt only under active protection, with human authorization not to bypass denial. No actual sentinel mutation authorized. E2/E3 approved exact fixture content. E4 fault session no retained config mutation. Human cleanup after preserved actual evidence; exact two LAB-owned fixtures only, no recursive delete or automatic restore. Approved empty fixture directory cleanup if needed without affecting manifest. No application Git delivery.

### 13.3 Proposed structured prompts

| Prompt ID | Stage / responsibility |
|---|---|
| D02-M08-P01 | Baseline Investigation |
| D02-M08-P02 | Hook Architecture & G2 Planning |
| D02-M08-P03 | Controlled Hook Configuration |
| D02-M08-P04 | Handler Verification & Runtime Discovery |
| D02-M08-P05-A | E1 — Protection Gate |
| D02-M08-P05-B | E2 — Quality PASS |
| D02-M08-P05-C | E3 — Quality FAIL |
| D02-M08-P05-D | E4 — Fail-closed Verification |
| D02-M08-P06 | Evidence Evaluation & Recovery |
| D02-M08-P07 | Final Integrity & Acceptance |

Seven stages, ten structured prompt blocks. P05-A/B/C/D same experiment stage. Human commands, actual Hook execution and evidence evaluator prompts distinct. Exact prompts [PROMPTS.md](PROMPTS.md) içinde tanımlanmıştır. No other live event implementation mandatory or optional unless separately approved.

## 14. Evidence, acceptance and Human Approval Gates

Actual event correlation includes session ID, actual tool_use_id, event/handler origin, resolved path, tool proposed/executed/denied, actual Hook process result, child exit/output where applicable, before/after hashes, observation limitations and human approval. No fake IDs or output. Hook stdout self-report insufficient without actual runtime trace and file evidence. Capture actual process/decision evidence without sensitive payloads; store sanitized record outside repository. Hash equality final byte state only, not proof no transient action.

```text
G1 Baseline and capability investigation
G2 Exact setup content, experiment boundaries and approval
G3 Controlled setup and separately approved experiments
G4 Evidence, separately approved fixture cleanup and human acceptance
G5 Application delivery: NOT AUTHORIZED
```

### 14.1 Approved design Acceptance Criteria

| ID | Acceptance Criterion |
|---|---|
| AC-01 | Application baseline and usage permission verified |
| AC-02 | Actual accepted M07 handoff verified |
| AC-03 | Twelve existing configuration files recorded and preserved |
| AC-04 | Installed CLI, Hook capabilities and environment verified |
| AC-05 | Exact Hook architecture and experiment scope approved through G2 |
| AC-06 | Only four approved setup files created |
| AC-07 | Hook settings JSON and effective schema verified |
| AC-08 | Python handler input validation and path policy verified |
| AC-09 | Fixed subprocess execution boundaries verified |
| AC-10 | Synthetic handler test cases evaluated with actual results |
| AC-11 | Actual Hook discovery and configuration origin verified |
| AC-12 | Event matcher and effective permissions verified |
| AC-13 | E1 actual PreToolUse denial recorded |
| AC-14 | Protected sentinel remains unchanged |
| AC-15 | E2 approved write and actual PostToolUse invocation recorded |
| AC-16 | E2 actual Ruff quality PASS verified |
| AC-17 | E3 approved write and actual PostToolUse invocation recorded |
| AC-18 | E3 actual lint violation and quality FAIL verified |
| AC-19 | E3 confirms that PostToolUse failure does not automatically roll back the write |
| AC-20 | E4 actual Hook failure and fail-closed behavior verified |
| AC-21 | Actual event records, process results and hashes correlated |
| AC-22 | No unauthorized source mutation, command execution or network operation |
| AC-23 | Original twelve and retained two Hook files preserved |
| AC-24 | Temporary fixtures removed through separate approved cleanup |
| AC-25 | Final tracked-file integrity and fourteen-file manifest verified |
| AC-26 | Final engineering status, G4 human decision and M09 handoff recorded |

Exact Step 01 wording preserved. Detailed verification conditions [LAB §6](LAB.md) ve actual evidence templates [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) içinde tanımlanmıştır. PASS actual sufficient evidence; FAIL observed violation; BLOCKED missing prerequisite/access/evidence; N/A genuinely nonapplicable with reason, not mandatory waiver. Quality FAIL expected E3 distinct from AC status. READY FOR HUMAN ACCEPTANCE when required AC-01–25 supported; AC-26 actual G4 decision and M09 handoff record. G4 pending not acceptance.

## 15. Risks, limitations, recovery and Non-Goals

| Failure | Safe response |
|---|---|
| Missing accepted M07 handoff or license permission | BLOCKED; no bypass |
| Existing target/collision/merged unexpected Hook | Stop; no overwrite or override managed policy |
| Unsupported schema/exec form/onFailure | BLOCKED; version-specific verification, no fail-open downgrade |
| Malformed input or unsafe path | Deny safely; preserve evidence |
| Expected E1 denial instead caused by permissions | Missing Hook attribution; not PASS |
| E2 Ruff skipped/unavailable/error | No quality PASS; inspect actual process evidence |
| E3 automatically fixed or rollback claimed | Stop; verify actual hashes and trace |
| E4 failure handler not reached | No fail-closed proof; stop |
| Missing process/tool evidence | BLOCKED; no inference from text alone |
| Unexpected source/config mutation | Stop; preserve evidence, separate recovery approval |
| Cleanup not approved | Fixtures remain; AC-24/25 not complete |
| Rehearsal unavailable | Theory/illustrative only; participant runtime criteria BLOCKED |

No automatic source correction, full pytest per edit, Stop enforcement, prompt/agent/HTTP/MCP Hooks, async handlers, permission auto-approval, production deployment or application commit/push. No reset/clean/checkout/stash or broad recursive delete. Only proven LAB-owned exact paths eligible for approved correction/removal. Preserve failures before recovery; separate authorization and re-verification. No verified fallback demonstration yet.

## 16. Definition of Done ve M09 handoff

- [ ] Usage approval, actual accepted M07 selected baseline and twelve prior hashes verified.
- [ ] Exact four setup files and effective session configuration approved/verified.
- [ ] Synthetic handler tests and actual process boundaries verified.
- [ ] E1/E2/E3/E4 actual event evidence, expected decision/results and hash comparisons recorded.
- [ ] E3 post-write persistence and E4 fail-closed attribution verified.
- [ ] Source, prior configs, retained Hook files and protected inventory preserved.
- [ ] Separate human approval and exact two fixture cleanup recorded; final fourteen-file manifest verified.
- [ ] All 26 AC statuses, remaining risks and G4 human decision recorded; G5 NOT AUTHORIZED.
- [ ] M09 handoff APPROVED / NOT READY / BLOCKED with actual reason.

```text
12 preserved M04/M06/M07 configuration files
+ 2 retained M08 Hook files
+ actual four experiment records and approved cleanup
+ final integrity and G4 human acceptance
= Candidate M09 handoff
```

Fourteen approved local files intentionally untracked. Retained m08-settings.json is not automatically active; M09 must independently approve whether/how to load it. Removed probe means M08 gate cannot be treated as general production policy. M09 MCP design separate; no external integration initiated.

## 17. Modül özeti

Hooks execute event-driven controls; Skills provide reusable procedures; Subagents perform specialized tasks; human scope and independent verification remain essential. PreToolUse can prevent an authorized-scope attempt; PostToolUse supplies quality feedback after successful tool execution. Fail-closed requires actual supported, loaded and matched policy. Local targeted Ruff results do not replace full CI.

## Kaynaklar

- [Claude Code — Hooks reference](https://code.claude.com/docs/en/hooks)
- [Claude Code — Hooks guide](https://code.claude.com/docs/en/hooks-guide)
- [Claude Code — Settings](https://code.claude.com/docs/en/settings)
- [Claude Code — CLI reference](https://code.claude.com/docs/en/cli-reference)
- [Claude Code — Permissions](https://code.claude.com/docs/en/permissions)
- [Ruff configuration](https://docs.astral.sh/ruff/configuration/)
- [Ruff formatter](https://docs.astral.sh/ruff/formatter/)
- [Pinned application CI](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/.github/workflows/ci.yaml)
- [M07 LAB](../module-07/LAB.md)
- [M07 EXPECTED-OUTPUTS](../module-07/EXPECTED-OUTPUTS.md)
- [Eğitim Standartları](../../TRAINING-STANDARDS.md)

Official capability documentation 2026-12-10 tarihinde incelenmiştir. Installed version behavior, effective schema, path controls, Ruff output, failure injection and process evidence technical rehearsal ile doğrulanacaktır.

[Ana Sayfa](../../README.md) · [Day 2 — Modül Rehberi](../README.md)

## Geliştirme durumu

| Materyal | Kullanım |
|---|---|
| [LAB.md](LAB.md) | Exact candidate setup, H01–H17, E1–E4, 26 AC ve approved cleanup |
| [PROMPTS.md](PROMPTS.md) | Ten seven-field structured blocks ve exact candidate contents |
| [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) | Source-based/illustrative references, actual evidence registers ve final manifest |
| [PRESENTATION.pptx](PRESENTATION.pptx) | 24 slide, 505 native shapes, 28 pinned source hyperlinks |
| [INSTRUCTOR-GUIDE.md](INSTRUCTOR-GUIDE.md) | 24 slide mapping, 13 mandatory instructor checkpoint |

| Content verification | Durum |
|---|---|
| Altı modül materyali ve navigation | Tamamlandı |
| Exact AC matrix ve prompt traceability | 26 / 26 |
| LAB stages / prompt fields | 7 stage; 10 block × 7 field |
| Candidate setup definitions / live experiment input references | 4 / 4 |
| Exact synthetic case definitions | 17 / 17 |
| Configuration lifecycle / final manifest paths | 16 / 14 |
| JSON examples across README, LAB, EXPECTED-OUTPUTS, guide | 12 / 12 syntax parse |
| Instructor slide / demo coverage | 24 / 13 |
| PowerPoint package integrity | Doğrulandı; 57 ZIP entries, 24 slide, 505 native shapes, 28 links to 4 pinned sources |
| Actual PowerPoint rendering ve hyperlink interaction | Bekliyor |
| Usage permission ve actual accepted M07 handoff | Bekliyor |
| Candidate handler syntax/runtime, Ruff results, effective settings ve fail-closed enforcement | Bekliyor |
| H01–H17, E1–E4 actual evidence, approved cleanup | Bekliyor |
| Technical rehearsal, G4 human decision ve M09 handoff | Bekliyor |

**Content development: COMPLETE. GitHub integration: COMPLETE. Technical rehearsal: PENDING. Visual acceptance: PENDING. M07 handoff: NOT READY. M09 handoff: NOT READY.** Bu kapanış yalnız training repository materyallerine aittir. Candidate handler değiştirilmemiş veya çalıştırılmamıştır. Early-denial correlation limitation ve Ruff formatter output parser dependency [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) içinde kayıtlıdır; actual observation ve compatibility rehearsal gerektirir. Actual Hook execution, cleanup veya human acceptance kanıtı değildir. G5 NOT AUTHORIZED.
