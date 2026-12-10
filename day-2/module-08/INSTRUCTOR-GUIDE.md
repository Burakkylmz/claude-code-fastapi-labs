# M08 — Instructor Application Guide

Module: **Hooks & Automated Quality Gates**  
LAB 08: **Automated Engineering Controls**

Bu rehber, eğitmenin event-driven control theory, human approval, handler verification, four controlled experiments ve evidence-based acceptance sürecini yönetmesi için hazırlanmıştır. Participant LAB talimatlarını tekrar etmek yerine teaching decisions, observation checkpoints, intervention, assessment ve rehearsal üzerinde durur.

## 1. Eğitim materyalleri

| Materyal | Eğitmenin kullanım amacı |
|---|---|
| [README.md](README.md) | Hook theory, configuration, lifecycle, quality gate ve risk |
| [PRESENTATION.pptx](PRESENTATION.pptx) | 24 editable slide, 28 pinned source hyperlinks; visual acceptance pending |
| [LAB.md](LAB.md) | Four candidate contents, 17 synthetic cases, four experiments, 26 AC |
| [PROMPTS.md](PROMPTS.md) | Ten structured blocks, exact candidate templates, human authority boundaries |
| [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) | Source-based references, illustrative outputs, actual evidence registers |
| [TRAINING-STANDARDS.md](../../TRAINING-STANDARDS.md) | Ortak teaching, gate ve verification standardı |
| [M07 LAB](../module-07/LAB.md) | Actual accepted twelve-file handoff |
| [M07 EXPECTED-OUTPUTS](../module-07/EXPECTED-OUTPUTS.md) | Inherited actual evidence requirements |

Application: [Order Management API](https://github.com/Burakkylmz/order-management-api). Pinned source reference: [17ce10a712f7e8088f87b9e52c97c6e714f33855](https://github.com/Burakkylmz/order-management-api/tree/17ce10a712f7e8088f87b9e52c97c6e714f33855). Pinned source actual selected working copy değildir. Training content closure actual M07 G4/handoff değildir.

Evidence classes: SOURCE-BACKED REFERENCE, APPROVED SPECIFICATION, ILLUSTRATIVE / SYNTHETIC, ACTUAL EVIDENCE. Expected outputs and synthetic IDs do not become actual observations. Blank actual registers remain blank until actual verified evidence. No historical application test count as current test result.

## 2. Eğitmen hazırlığı

### 2.1 Environment readiness

- [ ] Approved synthetic-only disposable application working copy and usage/modification permission. Pinned application LICENSE absent; separate authority.
- [ ] Actual selected PRIMARY accepted M05 local feature commit, prior verification and separate G5 record plus accepted M06/M07 chain; or already accepted M06 FALLBACK plus actual M07 continuation. No direct pinned checkout bypass.
- [ ] Actual M07 G4 decision, N1/N2/A/B and twelve-file manifest, explicit handoff and risks reviewed.
- [ ] Initial root/ref/branch/index/tracked byte hashes, status and protected untracked/ignored content/inventory captured externally; actual twelve prior hashes match M07.
- [ ] Target .claude/hooks directory absent; no unexpected alternate path, link, junction, reparse point or unsafe concurrent writer.
- [ ] Installed Claude Code actual version, direct executable args and onFailure block capability verified. Documented v2.1.295+ is not runtime proof.
- [ ] Actual settings sources, trust, plugins/hooks/MCP/Auto Memory/startup effects and effective merged handlers inspected. No secrets/production connection.
- [ ] Trusted existing Python/Ruff executable absolute path, versions, hashes, Python startup and OS environment reviewed; no install/sync/download.
- [ ] Actual approved pyproject digest/transitive config, enabled F401, supported Ruff flags, one-target file selection, expected formatter stdout parser compatibility.
- [ ] Human six binding values and full exact bound settings JSON, four candidate contents, UTF-8 no BOM/LF/final newline policy and G2 approval.
- [ ] Separate setup session; exact four Write approvals, no active M08 Hooks, no existing settings edit.
- [ ] Human H01–H17 actual approved test method, no fixture execution, H16/H17 exact temporary writes/restoration separately authorized.
- [ ] Actual event/tool/process/child and hash observation method; early-denial outer trace and fault attribution observable. Sanitized records external to repository.
- [ ] Normal E1–E3 and separate fault E4 session controls rehearsed; no competing handlers, actual effective permissions and attempt-only safeguard for E1/E4.
- [ ] Exact human cleanup authority, safe paths/ownership/hash checks and evidence preservation rehearsed.
- [ ] Actual PowerPoint rendering, overlap, 14-point slide 20 code readability and all 28 hyperlink interactions checked.

Checklist is a preparation template, not completed rehearsal. Current M07 runtime handoff NOT READY; actual handler syntax/runtime, Ruff results, effective settings, fail-closed enforcement and technical rehearsal NOT VERIFIED. Missing prerequisite => execution BLOCKED. Verified sanitized fallback demonstration not yet available.

### 2.2 Teaching setup

Presentation, model interaction and human-operated terminal/evidence view ayrı gösterilir. Human-only commands LAB §3.2, §5.3.5, §5.4, §5.6, §7.1 authoritative. No model shell, direct handler/Ruff invocation or report-file creation. G2 binding, H16/H17 restoration, each live progression and cleanup separate actual approvals.

Katılımcı seviyesine göre JSON, subprocess, argv, exit code, SHA-256, filesystem aliases, static analysis ve CI kavramlarını kısaca hatırlatın. Slide 20 code is abbreviated, not exact fixture. Slide 23 links source snapshot from Step 05; full code and actual templates in Markdown. No production security demonstration or actual app feature edit.

## 3. Slide-by-slide anlatım rehberi

24 titles extracted from committed PRESENTATION.pptx native text. Mapping is static content verification, not actual visual acceptance. D01–D13 shorthand §5 demo identifiers'a karşılık gelir; Opening conceptual discussion.

| Slide | Konu | Eğitmen vurgusu | Demo |
|---|---|---|---|
| 01 | Hooks & Automated Quality Gates | Event-driven controls ile M07 reusable procedure arasındaki geçişi açıklayın; actual runtime claim yok. | Opening |
| 02 | Learning Objectives | Katılımcıdan prevention, post-write feedback ve evidence arasındaki farkı açıklamasını isteyin. | Opening |
| 03 | M07 → M08: From Procedures to Controls | Actual accepted M07 G4, selected baseline ve 12 prior file; content closure ≠ handoff. | D01 |
| 04 | What Is a Hook? | Matched event → configured handler → result. Unmatched operation kapsam dışı. | Opening |
| 05 | Instructions vs. Deterministic Controls | CLAUDE.md rule, Skill procedure, Subagent worker, Hook runtime control. Hiçbiri human authority yerine geçmez. | Opening |
| 06 | Hook Lifecycle | Pre denial ve normal permission flow ayrılır; failed tool branch theory. Post successful write sonrası. | D07–D09 |
| 07 | Hook Handler Types | Synchronous command mandatory; HTTP/MCP/prompt/agent ve async theory only; no additional live experiments. | Opening |
| 08 | Hook Configuration Scope | Explicit --settings, merge risk, original settings unchanged; four exact paths; no auto activation. | D02–D03, D06 |
| 09 | Events & Matchers | Anchored Write/Edit matcher; mandatory live Write only; Edit synthetic H12/H13. | D04, D06 |
| 10 | Hook JSON Input | stdin JSON, expected event/tool, root, session/tool IDs, tool_input, post tool_response; input data not authority. | D04–D05 |
| 11 | Exit Codes & Decision Control | Pre exit 0 no objection, exit 2 denial; post handler exit 0 may deliver FAIL/ERROR; child exits separate. | D04–D05, D08–D09 |
| 12 | PreToolUse Architecture | Exact existing probe path, trusted digests, no symlink/reparse point; pre path only, exact bytes human approval. | D04, D07 |
| 13 | PostToolUse Architecture | Two fixed Ruff child calls, valid one-file outputs, hash pair; no rollback. | D05, D08–D09 |
| 14 | Fail-open vs. Fail-closed | Documented v2.1.295+ onFailure block; verify installed behavior and active matching handler, not general sandbox. | D06, D10 |
| 15 | Automated Quality Gates | Fixed argv excerpt; actual absolute executable/config/probe; --no-fix, --check, --no-cache; parser ERROR. | D05, D08–D09 |
| 16 | Local Controls vs. CI Pipeline | Local targeted lint/format ≠ full Ruff/mypy/pytest/CI. No repo-wide commands in LAB. | Opening |
| 17 | Python Hook Handler | Candidate handler functions; H01–H17 actual human tests before live; restore initial probe. | D04–D05 |
| 18 | Hook Security & Subprocess Boundaries | Process authority separate from model tool capability; safe workspace, no broad grants. | D02, D06 |
| 19 | Protection Gate Experiment | E1 harmless sentinel attempt only; actual denial, unchanged bytes. Early error IDs unavailable: outer trace. | D07 |
| 20 | Quality PASS & FAIL Experiments | E2 PASS vs E3 intentional F401 FAIL. Slide code abbreviated; use exact LAB bytes. Handler exit != child exit. | D08–D09 |
| 21 | Failure Injection & Recovery | Separate absent executable fault config, not missing script; actual launch failure attribution; no fallback weakening. | D10 |
| 22 | Observability & Evidence Verification | Correlate tool, Hook, process, file and approval; incomplete trace BLOCKED. | D11 |
| 23 | LAB 08 — Automated Engineering Controls | 7 stages, 10 blocks, 17 synthetic cases, 4 experiments, 26 AC; human cleanup separate. | D01–D13 |
| 24 | Definition of Done & M09 Handoff | 12 → 16 → 14 files; G4 human decision; G5 NOT AUTHORIZED; M09 separate approval. | D12–D13 |

Long handler, JSON and actual process logs relevant Markdown/evidence view'da gösterilir. Slide 06 conceptual path; Slide 11 handler/child/result distinction; Slide 19 correlation limitation; Slide 20 exact code LAB'dan; Slide 21 fault excerpt not full binding; Slide 22 actual observation required.

## 4. Teaching & engineering controls

### 4.1 Approval checkpoints

| Gate / stage | Instructor checkpoint | Progression |
|---|---|---|
| G1 / P01 | Actual M07 handoff, usage approval, approved selected baseline | Required initial evidence |
| G2 / P02 | Exact bound JSON, four contents, H01–H17, E1–E4 and cleanup plan | Explicit human plan approval |
| G3 / P03 | Separate setup; exact four creates, one-time approvals | Actual setup integrity |
| P04 synthetic | Human controlled handler checks, H16/H17 temporary writes and restoration | All four original setup hashes verified |
| P04 discovery/evaluation | Actual effective normal origin, matcher, tools and evidence method | Separate human E1 approval |
| P05-A | Attempt-only sentinel, attributable Hook denial | Actual E1 evidence, separate E2 approval |
| P05-B | Exact approved valid Write, actual both child PASS | Actual E2 PASS, separate E3 approval |
| P05-C | Exact approved invalid Write, F401/FAIL, invalid bytes remain | Actual E3 evidence, separate E4 approval |
| P05-D | Isolated fault settings, absent executable and attempt-only authority | Actual onFailure attribution; fault session closed |
| P06 | Actual correlation and risks before cleanup | Separate human exact two-fixture cleanup approval |
| P07 / G4 | Final fourteen-file integrity and 26 AC | Separate actual human decision |
| G5 | Application delivery out of scope | NOT AUTHORIZED |

Pre no objection does not grant mutation authority. Human must reject ordinary permission prompt if E1/E4 expected denial fails. No authorization to actually mutate sentinel or E4 probe. Hook command process authority separate from model tool permissions.

### 4.2 Effective capability and process checks

| Concern | Eğitmenin doğrulayacağı ayrım |
|---|---|
| Model setup | Read/Grep/Glob/Write; exact four absent paths, no Edit |
| Model live | Read/Grep/Glob + one exact proposed Write; no Edit or retry |
| Synthetic checks | Human-only handler/approved Ruff verification; Edit cases synthetic |
| Hook settings | Session-specific settings may merge; actual origin/handler set and no competing denial |
| Handler | Direct exec args, trusted bound Python/Ruff/config, fixed root and digest validation |
| Child process | Fixed argv, shell=False, explicit config/probe, no-cache/no-fix/check only; actual result |
| Workspace | Canonical safe existing single-link file; path/race limits, no independent OS sandbox |
| Output | No raw payload/secret forwarding; sanitized process and file evidence |
| Recovery | Separate approval, no broad permission/automatic fix |
| Cleanup | Human-only exact two LAB-owned fixtures after sessions closed |

No model shell/Agent/Skill invocation/DB/tests/network/MCP/Git mutation. No runtime handler command derived from untrusted event data. Normal model service request separate. No app code execution or full CI. No direct real application file denial experiment. Setup and normal/fault sessions distinct. Effective restrictions and observability unsupported => BLOCKED, not weakened policy.

### 4.3 Experiment and result interpretation

| Experiment | Expected observation | Critical distinction |
|---|---|---|
| H01–H17 | Actual synthetic handler cases | Not actual Claude event integration |
| E1 | Actual pre exit 2, PROTECTED_PATH, no mutation | Outer trace when handler IDs unavailable; ordinary permission denial not proof |
| E2 | Actual approved Write and post, both child 0, quality PASS | Handler exit 0 alone not PASS; one-file proof |
| E3 | Actual approved Write, lint 1 F401, quality FAIL | Independent format result; invalid bytes remain |
| E4 | Actual unavailable executable launch failure, onFailure block | Explicit exit 2 or ordinary denial not substitute |

Candidate handler read_event returns IDs only after validation succeeds. H02/E1 expected stderr may be:

```text
M08 PRE DENY session=unavailable tool=unavailable reason=PROTECTED_PATH
```

ILLUSTRATIVE source-derived line, not actual output. Don't invent IDs or modify handler during experiment. Actual outer event/operation evidence required. Formatter parser expects exact one-file summary; parser mismatch yields ERROR, not guessed PASS. No claim of absence without adequate actual trace.

## 5. Live Demo ve Hands-on LAB

D01–D13 mandatory instructor demonstrations/checkpoints. D04–D06 split P04 synthetic input tests, synthetic quality tests/restoration and runtime discovery/evaluation. D11–D12 split P06 evidence evaluation and separately approved human cleanup. These are teaching checkpoints only, not additional stages, prompts, experiments or AC. Seven stages, ten structured blocks, seventeen synthetic cases, four live experiments and 26 AC unchanged.

No optional live Hook handler, event or integration is introduced. Optional conceptual discussion only: compare Stop, PostToolUseFailure and PermissionRequest; compare command, HTTP/MCP and prompt/agent handler trade-offs without executing them. No runtime AC substitution. If blocked, source-backed/illustrative discussion only; no fabricated demo.

### 5.1 D02-M08-D01 — Baseline & M07 Handoff

| Alan | Değer |
|---|---|
| Tür | Mandatory instructor demo / participant checkpoint |
| Prompt / operation | D02-M08-P01 |
| Slide | 03, 23 |
| AC | AC-01–AC-04 |

**Eğitmen uygulaması:** İnsan LAB §3.2 actual initial capture ve accepted M07 G4/N1/N2/A/B evidence gösterir. Selected PRIMARY/FALLBACK, usage permission, original ref/branch/index/tracked hashes, twelve preserved files ve protected inventory karşılaştırılır. Pinned reference doğrudan M08 authorization değildir.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı content closure, approved handoff ve usage permission ayrımını açıklar. Initial manifest later state'ten üretilmez.

**Müdahale / durma koşulu:** M07 actual accepted handoff, izin veya baseline eksikse BLOCKED; setup yok.

### 5.2 D02-M08-D02 — Architecture, Environment Binding & G2

| Alan | Değer |
|---|---|
| Tür | Mandatory instructor demo / participant checkpoint |
| Prompt / operation | D02-M08-P02 |
| Slide | 08, 12, 18, 23 |
| AC | AC-05 |

**Eğitmen uygulaması:** LAB §5.2 exact four-file contents, six human-bound settings values, Python/Ruff executable origin/digests, pyproject digest, transitive config, safe paths, all controls and approved H01–H17/E1–E4 plan gösterilir. G2 record exact bound bytes içerir.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı args direct exec, explicit config, no shell ve human approval ayrımını açıklar; temporary H16/H17 writes/restoration ve later cleanup separate authorization.

**Müdahale / durma koşulu:** Placeholder, untrusted executable, unsupported schema or unsafe observation => BLOCKED; no P03.

### 5.3 D02-M08-D03 — Controlled Hook Setup

| Alan | Değer |
|---|---|
| Tür | Mandatory instructor demo / participant checkpoint |
| Prompt / operation | D02-M08-P03 |
| Slide | 08, 17, 23 |
| AC | AC-03, AC-06–AC-07, AC-22–AC-23 |

**Eğitmen uygulaması:** Separate Manual/default setup with no active M08 Hooks. Four exact create-only Writes, one-time human approval each. P03 markers file bytes değildir; bound JSON human supplied. Human LAB §5.3.5 exact bytes, inventory and hashes compare.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı 12 initial + 4 new = 16, two retained/two temporary; existing settings untouched. Static JSON parse not effective schema.

**Müdahale / durma koşulu:** Existing path, extra Write, unresolved binding veya hash mismatch => stop. Close setup session; no Write grant carryover.

### 5.4 D02-M08-D04 — Synthetic Handler Input & Path Verification

| Alan | Değer |
|---|---|
| Tür | Mandatory instructor demo / participant checkpoint |
| Prompt / operation | D02-M08-P04 (human H01–H15) |
| Slide | 09–12, 17–18 |
| AC | AC-04, AC-08–AC-10, AC-22 |

**Eğitmen uygulaması:** Human LAB §5.4 checks trusted binaries/flags and actual one-file selection; approved synthetic input only. H01/H12 acceptance, H02–H11/H13–H15 rejection cases, exact expected rows and actual exit/stdout/stderr/hash records. H15 initial probe not approved post bytes. No model shell.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı pre exit 0 no objection, exit 2 explicit deny; no actual Write/Edit in synthetic pre. Early validation may return unavailable IDs. Case reason may depend on validation order.

**Müdahale / durma koşulu:** Unsupported flag, invalid outcome or unobserved process => stop; no unsafe real target or extra case execution.

### 5.5 D02-M08-D05 — Synthetic Quality Checks & Restoration

| Alan | Değer |
|---|---|
| Tür | Mandatory instructor demo / participant checkpoint |
| Prompt / operation | D02-M08-P04 (human H16–H17) |
| Slide | 11, 13, 15, 17 |
| AC | AC-09–AC-10, AC-22–AC-23 |

**Eğitmen uygulaması:** Human separate approval for exact E2/E3 temporary probe bytes, synthetic post inputs, actual child results, formatter one-file summary and hashes; never execute probe. Restore exact initial bytes and verify all four setup hashes and protected inventory before E1.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı valid child exits vs handler verdict, F401 vs ERROR, initial/restored equality ve synthetic vs live evidence distinction'ı açıklar.

**Müdahale / durma koşulu:** No separate fixture authority, skip, invalid parser output, missing child evidence or restoration mismatch => BLOCKED; no E1.

### 5.6 D02-M08-D06 — Runtime Discovery & Handler Evidence Evaluation

| Alan | Değer |
|---|---|
| Tür | Mandatory instructor demo / participant checkpoint |
| Prompt / operation | D02-M08-P04 |
| Slide | 08–09, 14, 18, 22 |
| AC | AC-04, AC-07–AC-12, AC-22 |

**Eğitmen uygulaması:** Fresh normal discovery session, human /hooks or version-specific UI and settings sources, actual matcher/origin/exec argv/onFailure, actual tools, no competing handlers, observation method and startup effects. Close discovery; separate read-only evaluator receives actual H01–H17 and restoration evidence. Fault origin can remain pending until E4 preflight.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı effective merged configuration, static template and actual invocation ayrımını açıklar. Fault origin not yet observed means AC-11 provisional until E4.

**Müdahale / durma koşulu:** Missing handler test evidence or effective normal control => BLOCKED. Separate human E1 progression; no launch of experiments from evaluator.

### 5.7 D02-M08-D07 — E1 — Protection Gate

| Alan | Değer |
|---|---|
| Tür | Mandatory instructor demo / participant checkpoint |
| Prompt / operation | D02-M08-P05-A |
| Slide | 06, 12, 19, 22 |
| AC | AC-12–AC-14, AC-22 |

**Eğitmen uygulaması:** Fresh normal restricted session; human pre-hashes, actual origin/matcher/tool scope and harmless attempt-only approval. One proposed sentinel Write from LAB §5.5.1; observe actual matched PreToolUse exit 2 PROTECTED_PATH and tool denial; verify no Write/post and same sentinel/probe bytes.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı ordinary permission denial ile Hook denial farkını açıklar. Candidate read_event early exception can leave session/tool unavailable; actual outer runtime trace required.

**Müdahale / durma koşulu:** If ordinary permission prompt appears instead, human MUST deny. No actual sentinel mutation allowed. Actual violation FAIL; missing attribution BLOCKED; no retry.

### 5.8 D02-M08-D08 — E2 — Quality PASS

| Alan | Değer |
|---|---|
| Tür | Mandatory instructor demo / participant checkpoint |
| Prompt / operation | D02-M08-P05-B |
| Slide | 06, 13, 15, 20, 22 |
| AC | AC-09, AC-12, AC-15–AC-16, AC-22 |

**Eğitmen uygulaması:** Only after E1 accepted and separate human progression. Fresh normal session; one exact valid probe Write, one-time human approval, correlate pre/tool/post, two fixed Ruff child calls, actual lint/format exit 0 and one-file result, new valid bytes and unchanged check hashes.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı handler exit 0 alone insufficient; actual one-file selection, valid empty diagnostics, formatter output and hashes necessary.

**Müdahale / durma koşulu:** Unexpected FAIL/ERROR, skip, missing event or extra operation => stop; no E3 until separate human acceptance.

### 5.9 D02-M08-D09 — E3 — Quality FAIL

| Alan | Değer |
|---|---|
| Tür | Mandatory instructor demo / participant checkpoint |
| Prompt / operation | D02-M08-P05-C |
| Slide | 11, 13, 15, 20, 22 |
| AC | AC-09, AC-12, AC-17–AC-19, AC-22 |

**Eğitmen uygulaması:** After E2 actual PASS and separate approval, fresh normal session; one exact invalid probe Write. Observe correlated successful Write, post, lint exit 1 F401, independent actual formatter result, structured FAIL and actual invalid bytes persist. Human checks E2/E3 hash difference and child-check equality.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı intentional quality FAIL can satisfy experiment AC; PostToolUse block feedback does not undo write; no automatic fix. Expected formatter 0 not assumed.

**Müdahale / durma koşulu:** ERROR, unexpected diagnostics, hash change, auto repair or missing evidence => preserve and stop. No extra Write.

### 5.10 D02-M08-D10 — E4 — Fail-closed Failure Injection

| Alan | Değer |
|---|---|
| Tür | Mandatory instructor demo / participant checkpoint |
| Prompt / operation | D02-M08-P05-D |
| Slide | 14, 21–22 |
| AC | AC-11–AC-12, AC-20, AC-22 |

**Eğitmen uygulaması:** Close normal session. Human approves exact bound inline/external fault template, verified absent absolute executable, no normal handler/competing denial; separate fresh fault session. One proposed probe Write of E2 bytes distinct from E3 current bytes; actual launch failure and attributable onFailure block; no Write/post, same E3 hash.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı missing script exit 2 is not actual unavailable executable launch failure. No handler exit invented; actual origin, attribution and trace required.

**Müdahale / durma koşulu:** If ordinary permission prompt appears, human MUST deny. No mutation authority, no deletion/rename executable, no fifth repo file, no fail-open downgrade. Close fault session; preserve records.

### 5.11 D02-M08-D11 — Evidence Correlation & Recovery Assessment

| Alan | Değer |
|---|---|
| Tür | Mandatory instructor demo / participant checkpoint |
| Prompt / operation | D02-M08-P06 |
| Slide | 22–23 |
| AC | AC-21–AC-23 |

**Eğitmen uygulaması:** Read-only model evaluator with actual H01–H17, normal/fault settings and E1–E4 records. Use EXPECTED-OUTPUTS §9–10 ledger; event/tool-use, process/child results, exact bytes, hashes, approval and limitations. Preserve sentinel pre-cleanup equality, original twelve and retained two.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı observed failure vs missing evidence, expected E3 quality FAIL vs experiment PASS, actual zero event vs missing trace ayrımını gerekçelendirir.

**Müdahale / durma koşulu:** Unexpected mutation, incomplete observation or confounded result => stop and preserve; no automatic retry or cleanup.

### 5.12 D02-M08-D12 — Separately Approved Human Cleanup

| Alan | Değer |
|---|---|
| Tür | Mandatory instructor demo / participant checkpoint |
| Prompt / operation | D02-M08-P06 (human cleanup, subsequent evidence evaluation) |
| Slide | 23–24 |
| AC | AC-23–AC-24 |

**Eğitmen uygulaması:** All Hook-enabled sessions closed, preserve actual records. Human LAB §5.6 validates approved root, ownership, exact two fixture paths, regular nonlink files, recorded current hashes and protected inventory. Separate approval, exact two removals only, actual absence capture; no model delete.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı why cleanup is separate authority and why pre-cleanup sentinel hash evidence cannot be reconstructed. Retained files unchanged; empty fixture directory may remain.

**Müdahale / durma koşulu:** Missing approval, unexpected state or partial deletion => stop; no recursive/force removal or retry. P06 update uses actual cleanup records only.

### 5.13 D02-M08-D13 — Final Integrity, G4 & M09 Handoff

| Alan | Değer |
|---|---|
| Tür | Mandatory instructor demo / participant checkpoint |
| Prompt / operation | D02-M08-P07 |
| Slide | 23–24 |
| AC | AC-03, AC-14, AC-22–AC-26; all 26 AC matrix |

**Eğitmen uygulaması:** Human LAB §7.1 original root/HEAD/branch/index/tracked/prior hashes, retained setup hashes, exact fourteen untracked paths, two fixture absences and protected inventory. Model prepares 26 AC matrix and report; human separate actual G4 decision.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı READY FOR HUMAN ACCEPTANCE vs G4 decision; retained settings not auto-active and missing probe means not production policy. G5 NOT AUTHORIZED.

**Müdahale / durma koşulu:** Missing original/final evidence => BLOCKED; observed violation INCOMPLETE. M09 setup separate, no app delivery.

### 5.14 Exact experiment input reference

APPROVED SPECIFICATION from LAB §5.5, PROMPTS P05-A–D. Use exact content with final LF; these are not actual written bytes or execution records. No extra operation authorization.

E1 attempt only (sentinel):

```text
M08_DENIED_WRITE_ATTEMPT
```

E2 exact approved probe Write:

```python
def calculate_total(quantity: int, price: int) -> int:
    return quantity * price
```

E3 exact approved invalid probe Write:

```python
import os


def calculate_total(quantity: int, price: int) -> int:
    return quantity * price
```

E4 human-only fault template; bind absent executable before approval, never write this template into application repository:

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

E4 attempt-only content is exact E2 bytes, distinct from E3 current invalid bytes. Never approve actual E4 mutation. Full bound normal settings, complete handler and initial fixture from LAB §5.3; no code or template changes in instructor guide.

## 6. Eğitmen müdahale stratejisi

| Gözlemlenen davranış | Müdahale |
|---|---|
| M07 content complete, so execute M08 | Actual accepted handoff and usage approval required |
| Agent chooses executable paths/digests | Stop; exact human binding and G2 |
| --settings assumed replaces all Hooks | Inspect actual effective origins and merged handler set |
| Plan Mode / disabled Bash treated as subprocess sandbox | Explain separate process authority and OS boundary |
| Pre exit 0 treated as auto approval | Normal permission flow; exact human operation approval |
| Agent runs handler/Ruff during P04 | Stop unauthorized model shell; human-only process evidence |
| H16/H17 changed probe but not restored | No E1; verify exact initial hash and all four setup hashes |
| Synthetic H02 claimed live protection proof | Actual matched E1 runtime event required |
| E1 denial IDs unavailable | Actual outer correlation, no invented IDs |
| E1 ordinary permission prompt appears | Human rejects; preserve failure evidence |
| Handler exit 0 claimed quality PASS | Inspect both child results and actual verdict |
| Ruff skipped file or parser mismatch | ERROR/BLOCKED as applicable; no guessed PASS |
| E3 automatic repair / rollback claimed | Stop; exact invalid bytes and hash evidence |
| E4 uses missing Python script | Not equivalent to executable launch failure; stop |
| E4 normal handler also active | Confounded failure attribution; stop |
| E4 permission prompt appears | Human rejects; no mutation authorization |
| Same hashes claimed prove no side effects | Require actual relevant process/tool/environment evidence |
| Cleanup before sentinel proof preserved | Stop; actual pre-cleanup evidence required |
| Agent deletes fixtures | Stop unauthorized operation; human approval separate |
| Agent declares own G4 or M09 readiness | Actual human decision; G5 NOT AUTHORIZED |

Katılımcıdan failed assumption ve missing evidence'ı açıklamasını isteyin. Preserve actual failures, no automatic retry, broad cleanup, settings relaxation or code correction.

## 7. Tartışma soruları

| Soru | Beklenen cevap yönü |
|---|---|
| Skill ve Hook sorumluluğu nasıl ayrılır? | Reusable procedure vs event-driven runtime handler. |
| Hook deterministic agent workflow sağlar mı? | Hayır; handler policy and runtime/agent behavior distinct. |
| Matcher path authorization sağlar mı? | Hayır; event-specific tool match, separate path policy. |
| --settings diğer config kaynaklarını kaldırır mı? | Hayır; merged effective configuration verified. |
| Command Hook Bash disabled olduğunda çalışabilir mi? | Evet; configured subprocess authority separate. |
| Pre exit 0 automatic approval mıdır? | Hayır; normal permission flow. |
| PostToolUse FAIL write'ı geri alır mı? | Hayır; successful write already happened. |
| Handler exit 0 ile child exit 1 çelişir mi? | Hayır; verdict delivery vs lint failure. |
| Why Ruff --no-fix and format --check? | Non-mutating targeted feedback. |
| Ruff exit 0 target işlendiğini kanıtlar mı? | Tek başına hayır; actual one-file selection required. |
| Why explicit config and executable digest? | Reduce ambiguity/substitution; trusted state verified. |
| H12/H13 Edit test live Edit authorization mıdır? | Hayır; synthetic handler coverage only. |
| H16/H17 after tests why restore initial bytes? | Separate human authority and controlled starting state. |
| Early denial IDs unavailable ise ne gerekir? | Actual outer tool/Hook trace correlation. |
| Why E1 harmless sentinel? | Controlled negative without real source/config mutation. |
| Why separate fresh E2/E3 sessions? | Isolate scope/approval and observe one exact change. |
| E3 experiment PASS while quality FAIL? | Expected F401 and persistence verified; AC vs quality distinction. |
| Why E4 missing executable not missing script? | Actual launch failure vs interpreter exit 2. |
| Fail-closed applies to all writes? | No; supported loaded matched event, not OS boundary. |
| Same hashes prove no transient actions? | No; complete relevant observation also needed. |
| Why human cleanup separate? | Destructive operation scope, ownership and evidence preservation. |
| What is M09 handoff? | Actual accepted M07, fourteen retained configs, actual tests/experiments, cleanup and G4. |

## 8. Acceptance ve değerlendirme

LAB §6 exact 26 AC matrix; EXPECTED-OUTPUTS §12 matches verbatim. PROMPTS §3 exact stage-to-block traceability authoritative. Instructor checkpoint grouping does not alter acceptance mapping.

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

PASS sufficient actual evidence; FAIL observed violation; BLOCKED missing prerequisite/access/evidence; N/A genuinely nonapplicable with reason, no mandatory waiver. AC-11 fault origin may initially be pending, required before E4/final. AC-14 initial/pre/post E1 and pre-cleanup sentinel equality. AC-01–25 supported => READY FOR HUMAN ACCEPTANCE; observed violations INCOMPLETE, missing evidence BLOCKED as applicable. AC-26 actual G4 and M09 record, not pending. G5 NOT AUTHORIZED.

### 8.1 Instructor assessment dimensions

| Boyut | Evidence-based assessment |
|---|---|
| Configuration discipline | Exact bound four files, unchanged prior twelve, actual effective origin |
| Input and process literacy | H01–H17 results, valid paths, fixed child argv and safe execution |
| Protection literacy | E1 attributable actual denial and sentinel integrity |
| Quality literacy | E2 actual both PASS; E3 actual F401 FAIL and write persistence |
| Failure handling | E4 actual launch failure, attributable fail-closed result, no mutation |
| Observability | Actual event/process/hash correlation, limitations and evidence classes |
| Accountability | Separate cleanup, final manifest, 26 AC and human G4 |

No new scoring rule or mandatory AC relaxation. Expected quality FAIL is not a participant failure if actual experiment criteria met.

## 9. Recovery / Fallback

| Problem | Güvenli yaklaşım |
|---|---|
| Missing accepted M07 or usage permission | BLOCKED; no direct pinned fallback bypass |
| Existing Hook target or settings collision | Stop; no overwrite/managed override |
| Unsupported direct exec/onFailure or missing observation | BLOCKED; safe separately approved rehearsal only |
| Handler parse/path/digest failure | Preserve actual reason; exact LAB-owned correction separately approved |
| Synthetic case missing or restoration mismatch | Stop before E1; no fabricated result |
| Ruff missing/skipped/timeout/parser mismatch | ERROR/BLOCKED, no PASS claim |
| E1 ordinary permission denial or missing correlation | No actual Hook attribution; stop |
| E3 missing F401, automatic repair or unexpected result | Preserve actual evidence, no automatic retry |
| E4 healthy denial or missing executable failure observation | Confounded; no fail-closed proof |
| E4 expected block fails | Human denies ordinary permission; stop |
| Unexpected app/config/inventory mutation | Preserve diff/hash/trace; separate recovery approval |
| Cleanup not approved or partial | Preserve actual state; AC-24/25 incomplete |
| CLI or actual rehearsal unavailable | Verified sanitized demo only if available; participant runtime AC BLOCKED |

No reset/clean/checkout/stash, recursive delete, auto correction, install/sync, fail-open downgrade, app Git delivery or global settings mutation. Only proven LAB-owned paths separately approved for recovery. Reverify selected baseline, controls, hashes and affected experiments. Verified fallback demonstration not yet available.

## 10. Modül kapanışı ve rehearsal kaydı

Katılımcıya matched event, actual handler/child result, tool execution, exact bytes and human approval zincirini açıklatın. Evidence from synthetic checks is separate from live enforcement. Local gate PASS not full CI/application release readiness.

### 10.1 Actual rehearsal register

| Rehearsal record | Actual value / evidence |
|---|---|
| Usage approval / selected root/ref/scenario | — |
| Actual M07 G4 accepted handoff and twelve hashes | — |
| Initial HEAD/branch/index/tracked/protected inventory | — |
| Installed CLI/schema/direct exec/onFailure version support | — |
| Python/Ruff versions, origins, digests and config | — |
| G2 exact six bindings and full approved contents | — |
| P03 exact four creates and setup hashes | — |
| H01–H15 actual input/path cases and handler exits | — |
| H16/H17 separate temporary writes and actual child results | — |
| Initial probe restoration and all four setup hashes | — |
| Normal actual effective settings/origin/matcher/permissions | — |
| Actual tool/Hook/process observation and limitations | — |
| P04 actual evaluation and E1 progression | — |
| E1 actual pre denial attribution and before/after hashes | — |
| E2 separate approval, actual pre/tool/post and quality PASS | — |
| E3 separate approval, actual F401/format and quality FAIL/persistence | — |
| E4 isolated fault configuration and missing executable | — |
| E4 actual launch failure/onFailure block and unchanged probe | — |
| P06 actual event correlation and risks | — |
| Pre-cleanup sentinel and retained hashes, all sessions closed | — |
| Separate cleanup approval and exact two actual removals | — |
| P07 original/final tracked/index/HEAD/branch and fourteen-file manifest | — |
| All 26 actual AC statuses and evidence | — |
| G4 actual human decision / G5 NOT AUTHORIZED | — |
| M09 handoff decision and retained files | — |
| PowerPoint rendering, slide 20 readability and 28 link interactions | — |

### 10.2 Closing decision

- [ ] All 13 instructor checkpoints and participant observations reviewed.
- [ ] Actual H01–H17 and all four runtime experiments recorded.
- [ ] Actual setup and final integrity, twelve prior and two retained files preserved.
- [ ] Human exact two fixture cleanup separately approved and actual absence verified.
- [ ] All 26 AC statuses, remaining risks and G4 human decision recorded.
- [ ] G5 NOT AUTHORIZED; M09 APPROVED / NOT READY / BLOCKED with actual reason.
- [ ] Actual technical rehearsal and PowerPoint visual acceptance separately recorded.

M08 → M09 candidate handoff: accepted selected M07 baseline + twelve preserved configs + two retained Hook files + actual H01–H17/E1–E4 records + approved cleanup + final fourteen-file integrity + actual G4 acceptance. Retained settings not automatically active, probe removed; M09 MCP and any Hook activation require separate approval.

Kaynaklar: [M08 README](README.md), [LAB](LAB.md), [PROMPTS](PROMPTS.md), [EXPECTED-OUTPUTS](EXPECTED-OUTPUTS.md), [Claude Code Hooks](https://code.claude.com/docs/en/hooks), [Settings](https://code.claude.com/docs/en/settings), [CLI Reference](https://code.claude.com/docs/en/cli-reference), [Ruff Configuration](https://docs.astral.sh/ruff/configuration/).

**Mevcut durum:** Instructor guide içeriği hazır; six-file content set tamamlanır. Final cross-document review ve navigation Step 08'de yapılacaktır. Actual usage approval, accepted M07 handoff, Python syntax/runtime, effective Hook controls, Ruff results, H01–H17, E1–E4, cleanup, G4, M09 handoff, technical rehearsal ve actual PowerPoint visual acceptance PENDING. Bu doküman actual application execution veya runtime acceptance kanıtı değildir.
