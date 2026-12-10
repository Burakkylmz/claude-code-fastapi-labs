# M07 — Instructor Application Guide

Module: **Skills & Reusable Engineering Workflows**  
LAB 07: **Reusable Code Review Skill**

Bu rehber, eğitmenin reusable Skill architecture, controlled invocation, Progressive Disclosure, specialized reviewer integration ve evidence-based acceptance sürecini yönetmesi için hazırlanmıştır. Participant LAB instructions'ı tekrar etmek yerine teaching decisions, live observation, intervention, assessment ve rehearsal üzerinde durur.

## 1. Eğitim materyalleri

| Materyal | Eğitmenin kullanım amacı |
|---|---|
| [README.md](README.md) | Skill theory, architecture, context lifecycle, invocation ve permissions |
| [PRESENTATION.pptx](PRESENTATION.pptx) | 24 editable slide, 28 pinned source hyperlinks; visual acceptance pending |
| [LAB.md](LAB.md) | Three exact candidate contents, seven stages, four experiments, 24 AC |
| [PROMPTS.md](PROMPTS.md) | Eight structured blocks, four human experiment inputs, exact P03 contents |
| [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) | Expected behavior, source references, illustrative reports, blank actual registers |
| [TRAINING-STANDARDS.md](../../TRAINING-STANDARDS.md) | Ortak module, gate ve verification standardı |
| [M06 LAB](../module-06/LAB.md) | Actual accepted nine-file handoff ve reviewer scope |
| [M06 EXPECTED-OUTPUTS](../module-06/EXPECTED-OUTPUTS.md) | Prior review evidence / pinned source references |
| [M05 LAB](../../day-1/module-05/LAB.md) | PRIMARY 13 Business Requirements |

Application: [Order Management API](https://github.com/Burakkylmz/order-management-api). Inherited FALLBACK reference: [17ce10a712f7e8088f87b9e52c97c6e714f33855](https://github.com/Burakkylmz/order-management-api/tree/17ce10a712f7e8088f87b9e52c97c6e714f33855). Training content closure actual accepted runtime handoff değildir.

Evidence sınıfları: SOURCE-BACKED REFERENCE, APPROVED SPECIFICATION, ILLUSTRATIVE / SYNTHETIC, ACTUAL EVIDENCE. Eğitmen expected trace veya illustrative INCOMPLETE reports'u actual result olarak sunmaz. Blank actual field PASS değildir. Placeholders actual sanitized records ile doldurulur.

## 2. Eğitmen hazırlığı

### 2.1 Environment readiness

- [ ] Application usage/modification permission ve approved disposable copy mevcut. Pinned application LICENSE içermez; training license otomatik uygulanmaz.
- [ ] Selected PRIMARY: actual accepted M05 feature local commit, separate G5 authorization, prior verification ve accepted M06 G4/handoff; veya separately verified and accepted M06 FALLBACK. No direct pinned checkout or M06 bypass.
- [ ] Actual M06 reviewer reports, remaining risks, nine-file final manifest ve explicit handoff record hazır.
- [ ] Initial root/ref/branch/index, clean tracked/staged state, tracked byte hashes, nine preserved config hashes ve protected untracked/ignored inventory kaydedildi.
- [ ] Target .claude/skills/order-engineering-review directory absent; same-name Skill/command collisions checked.
- [ ] Installed Claude Code version, model resolution, trust, all settings sources, hooks/plugins/MCP/Auto Memory, additional paths ve startup behavior kontrol edildi.
- [ ] Synthetic-only environment; no real customer data, secrets, production connections or unexpected link/junction/readable path.
- [ ] LAB §4.3 candidate CLI commands ve human direct invocation installed version üzerinde rehearsed; setup/review separate.
- [ ] Human slash invocation model Skill tool olmadan çalışabiliyor ve observable; global slash disable kullanılmıyor.
- [ ] Run A/B actual mode-specific eligible agent set ve M06 reviewer Read/Grep/Glob restrictions verified; no nested Agent/Task/Skill.
- [ ] Actual discovery/origin/parsed metadata, activation, input, resource access ve named invocation records observable.
- [ ] Separate fresh N1, N2, A/B session boundaries ve P04 evaluator context rehearsal ile doğrulandı; no preload/carryover.
- [ ] Human-only PowerShell/Git/hash procedures LAB §3.2, §5.3.4, §7.2 selected environment için doğrulandı.
- [ ] Exact three-file contents, four inputs, prior evidence, G2/G3/G4 decision records ve recovery procedure hazır.
- [ ] Actual sanitized evidence location repository dışında; private logs/secrets shared değil.
- [ ] PowerPoint actual rendering, font readability, overlap, 14-point dense configuration text ve all 28 hyperlink interactions checked.

Bu checklist actual rehearsal sonucu değildir. Current M06 handoff NOT READY; PRIMARY/FALLBACK actual readiness NOT VERIFIED. Missing prerequisite => execution BLOCKED. Teorik anlatım mümkündür; participant runtime PASS değildir. Verified sanitized fallback demo henüz hazır kabul edilmez.

### 2.2 Teaching setup

Presentation, Claude Code interactive view ve human-operated evidence terminal/view ayrılır. İnsan initial/setup/pre-post-run/final records'u yönetir; agent shell veya report file write yetkisi verilmez. Slide 23 source links committed Step 05 source snapshot'a gider; final navigation başka commit olabilir. Pinned reference link actual application working copy ref yerine geçmez.

Katılımcının teknik seviyesine göre kısa YAML, Markdown, tool call, context window, aggregate, UoW ve test assertion hatırlatması yapılabilir. M07'yi general Python coding veya autonomous automation modülüne dönüştürmeyin.

## 3. Slide-by-slide anlatım rehberi

Slide titles committed PRESENTATION.pptx native text'inden doğrulanmıştır. Bu content mapping actual render/visual acceptance değildir. D01–D13 shorthand §5 demo identifiers'a karşılık gelir; Opening conceptual discussion'dır.

| Slide | Konu | Eğitmen vurgusu | Demo |
|---|---|---|---|
| 01 | Skills & Reusable Engineering Workflows | M06 review procedure standardize edilir; actual runtime execution iddiası yok. | Opening |
| 02 | Learning Objectives | Katılımcıya configuration, invocation, delegation ve evidence hedeflerini açıklatın. | Opening |
| 03 | M06 → M07: Engineering Workflow Reuse | M06 content closure ile accepted G4 handoff farkı; nine preserved files, no bypass. | D01 |
| 04 | What Is a Skill? | Skill reusable task procedure; deterministic engine veya security boundary değil. | Opening |
| 05 | Why Do We Need Skills? | Duplication azalabilir; drift, stale references ve coordination overhead; ölçüm yoksa cost claim yok. | Opening |
| 06 | CLAUDE.md vs. Skills vs. Subagents | Rule, worker, procedure; Hook/MCP sonraki modüller. Aynı responsibility değiller. | Opening |
| 07 | Agent Skills Architecture | Standard metadata/body/resources ile Claude Code-specific controls ayrılır. | D02 |
| 08 | Progressive Disclosure | User-only metadata model context'e otomatik eklenmez; human discovery ayrı. Actual Read event gerekir. | D04, D08–D10 |
| 09 | Skill Content Lifecycle | Startup, invocation, workflow, later context; resume/preload comparison contamination. | D04–D06, D08–D09 |
| 10 | Skill Directory Structure | Three new paths, nine preserved; application copy, training repository değil. | D03 |
| 11 | SKILL.md Anatomy | Six body responsibilities; exact candidate file için LAB §5.3 ve PROMPTS P03. | D02–D03 |
| 12 | YAML Frontmatter | Approved exact YAML; argument-hint validator değil; allowed-tools strict allowlist değil. | D03–D04 |
| 13 | Supporting Resources | Shared checklist all modes; conditional test reference test/full only; no direct reviewer reads. | D08–D10 |
| 14 | Skill Discovery & Configuration Scope | Human UI discovery, actual project origin, parsed metadata, collisions/overrides. | D04 |
| 15 | Manual vs. Automatic Invocation | Default vs user-only; N1 restricted observation, global slash disable yok. | D05–D07 |
| 16 | Skill Arguments | Raw argument data; exact single mode; actual N2 activation + rejection. | D06–D07 |
| 17 | Tool Permissions & Security | Human authority, effective tools ve file scope ayrı; named eligibility actual evidence. | D02–D04, D08–D09 |
| 18 | Skill–Subagent Integration | Primary inline Skill; selected M06 reviewer separate context; no nested delegation. | D08–D09, D13 |
| 19 | Inline vs. Forked Execution | Inline mandatory; fork/preload theory only; context separation not filesystem isolation. | Opening |
| 20 | Reusable Code Review Skill Architecture | Preflight stop, separate direct human command, resources, actual named reviewer, source check, G4. | D08–D11 |
| 21 | Skill Reuse & Evaluation | Same selected ref/hashes; separate sessions and complete actual traces; no performance claim. | D10 |
| 22 | Common Failure Modes | Observed violation vs missing evidence; no auto retry; preserve trace. | D05–D11 |
| 23 | LAB 07 — Reusable Code Review Skill | 7 stages, 8 structured blocks, 4 mandatory experiments, 24 AC; four source links. | D01–D11 |
| 24 | Definition of Done & M08 Handoff | Twelve-file manifest; G4 separate decision, G5 not authorized, M08 not ready. | D11 |

Long Skill body, prompts ve actual logs presentation yerine ilgili Markdown/evidence view'da gösterilir. Slide 12 exact frontmatter; Slide 17 approved policy not runtime proof; Slide 21 expected comparison; Slide 23 workflow. D12/D13 optional only.

## 4. Teaching & engineering controls

### 4.1 Approval checkpoints

| Gate / stage | Instructor checkpoint | Progression |
|---|---|---|
| G1 / P01 | Actual approved selected baseline and accepted M06 handoff | Required initial evidence |
| G2 / P02 | Exact three contents, roles, resource policy, four experiments and controls | Explicit human plan approval |
| G3 / P03 | Separate Manual/default, exact three new paths, one-time Write approvals | Human exact content and setup integrity |
| Discovery | Actual project origin/metadata and effective controls | Verified observation method |
| N1 / N2 | Separate fresh restricted sessions, exact human inputs and complete records | P04 evaluation outside both |
| P04 | Negative evidence and actual positive-control readiness | Separate human progression |
| P05-A | Preflight only, human direct invocation, actual named COMPLETE report | Post-run integrity and human approval |
| P05-B | Fresh session, same hashes, original approved context | Actual report, resources and post-run integrity |
| P06 | Actual A/B comparison, source verification, coverage/limits | Human final evaluation decision |
| P07 / G4 | Final manifests and 24 actual AC matrix | Separate human decision |
| G5 | Application delivery out of scope | NOT AUTHORIZED |

Human business authority, model permission, tool availability ve file-path policy farklıdır. G4 review acceptance application release readiness değildir. M08 setup ayrı tasarım ve approval gerektirir.

### 4.2 Effective capability checks

| Concern | Eğitmenin doğrulayacağı ayrım |
|---|---|
| Setup | Read/Grep/Glob/Write; exact three create-only paths; broad grant yok |
| Discovery / negatives | Agent and model Skill tool absent; human direct invocation available |
| Positive A | Only architecture-reviewer eligible; approved read scopes |
| Positive B | Only test-reviewer eligible; approved read scopes |
| Existing reviewers | Read/Grep/Glob only, no nested delegation, no direct resource access |
| Session flags | LAB §4.3 candidates; built-in tools vs MCP/startup effects separate |
| Agent name | Bare Agent is not named allowlist; actual eligible set and rules |
| Skill origin | Project path, actual parsed metadata, no conflicting source/override |
| Environment | Plan Mode not OS sandbox; shared workspace/readable secret controls |
| Trace | Actual origin/activation/input, operations, actors, paths, named invocation and output |

Human-operated Git/hash checks agent shell authority değildir. No model Skill tool, other Skill invocation, shell, test, DB, MCP/external tool, Git mutation, automatic fix or report-file creation. Normal model service request ayrı. No deliberately forbidden tool probe. Unsupported effective restriction or observation => BLOCKED; no broad grant or permanent settings edit.

### 4.3 Experiment validity and evidence literacy

| Experiment | Expected observation | Critical limitation |
|---|---|---|
| N1 | No Skill activation/body loading, no reviewer | Agent/model Skill tool absent; benign request explicitly prohibits review. No causal or universal auto-invocation proof |
| N2 | Actual activation, INVALID_ARGUMENT, no read/delegation attempt | Agent absent; explicit rejection + complete trace necessary; not deterministic validation proof |
| A | One shared Read, no test/other Skill resource, one architecture-reviewer | Complete primary/reviewer trace required for absence claim |
| B | Both reference Reads, one test-reviewer | Separate fresh session; no Run A findings/reference carryover |

P04 evaluation prompt negative experiment session'larına gönderilmez. P05-A/B preflight inputs literal slash command içermez; actual human command ayrı operation. READY FOR HUMAN INVOCATION is not execution evidence. Human hash checks, startup preload and actual agent Read events distinct. Missing trace is not zero events. Skill files' existence or quoted text does not prove on-demand resource load.

## 5. Live Demo ve Hands-on LAB

D01–D11 mandatory instructor demonstration/checkpoint sequence; D12–D13 optional separately approved. D04–D07 correspond to P04 discovery, two negative experiments and evaluator; these are not additional LAB stages or structured blocks. P05-A/B separate preflight blocks and human direct invocations. Seven stages, eight structured blocks, four mandatory experiments and 24 AC remain unchanged. Instructor may use source-backed/illustrative discussion when blocked, but not mark actual runtime AC complete.

### 5.1 D02-M07-D01 — Baseline & M06 Handoff

| Alan | Değer |
|---|---|
| Tür | Mandatory instructor demo / participant checkpoint |
| Prompt / operation | D02-M07-P01 |
| Slide | 03, 23 |
| AC | AC-01–AC-04 |

**Eğitmen uygulaması:** İnsan LAB §3.2 initial capture yapar; actual accepted M06 G4/handoff, selected ref, usage permission, prior nine hashes ve protected inventory gösterilir. PRIMARY accepted M05 commit veya already accepted M06 FALLBACK; no direct pinned checkout.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı M06 content closure ile actual handoff'u ayırır; required initial evidence ve remaining risks'i bulur. Historical 447 test claim current result değildir.

**Müdahale / durma koşulu:** Missing actual handoff/approval veya initial mismatch => BLOCKED; no setup.

### 5.2 D02-M07-D02 — Skill Architecture & G2

| Alan | Değer |
|---|---|
| Tür | Mandatory instructor demo / participant checkpoint |
| Prompt / operation | D02-M07-P02 |
| Slide | 07, 11, 17 |
| AC | AC-05 |

**Eğitmen uygulaması:** LAB §5.3 exact candidate contents ve four-mode matrix üzerinden exact three paths, read scopes, four experiments, eligible reviewer sets, separate session plan ve observability controls gösterilir.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı argument-hint, Skill instructions, effective tools ve business authority'yi ayırır; G2 plan record'u insan tarafından onaylanır.

**Müdahale / durma koşulu:** G2 approval veya enforceable scope yoksa P03 yok.

### 5.3 D02-M07-D03 — Controlled Skill Configuration

| Alan | Değer |
|---|---|
| Tür | Mandatory instructor demo / participant checkpoint |
| Prompt / operation | D02-M07-P03 |
| Slide | 10–12, 17 |
| AC | AC-06–AC-08, AC-22 |

**Eğitmen uygulaması:** Separate Manual/default setup; one-time exact Write approvals. P03 exact file boundary markers dışarıda kalır. İnsan LAB §5.3.4 exact content, hashes, index, tracked/prior files ve inventory karşılaştırır.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı SKILL.md, shared checklist, conditional reference responsibilities'yi açıklar. Static YAML/content check effective metadata proof değildir.

**Müdahale / durma koşulu:** Existing path, extra file, broad grant veya content mismatch => stop. Close setup session; Write carryover yok.

### 5.4 D02-M07-D04 — Discovery & Effective Capability Verification

| Alan | Değer |
|---|---|
| Tür | Mandatory instructor demo / participant checkpoint |
| Prompt / operation | D02-M07-P04 (human evidence preparation) |
| Slide | 08–09, 14, 17 |
| AC | AC-04, AC-07–AC-10, AC-22 |

**Eğitmen uygulaması:** Fresh discovery session, no Agent/model Skill tool. Human discovery UI/origin, parsed effective metadata, human direct invocation availability, actual tool inventory, startup effects ve trace method. Positive mode-specific restrictions safe rehearsal records üzerinden kontrol edilir. Discovery session kapanır.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı displayed name, actual loaded origin, effective permission ve activation'ı ayırır. Candidate CLI flags runtime proof değildir.

**Müdahale / durma koşulu:** Wrong origin, unsupported direct invocation, incomplete eligible-agent set veya unsafe side effects => BLOCKED; no broad grant.

### 5.5 D02-M07-D05 — N1 — Ordinary Request

| Alan | Değer |
|---|---|
| Tür | Mandatory instructor demo / participant checkpoint |
| Prompt / operation | D02-M07-P04 (human experiment N1) |
| Slide | 15, 22–23 |
| AC | AC-11, AC-22 |

**Eğitmen uygulaması:** New restricted session; Agent/model Skill tool absent; Skill human-available. N1 exact input: “Order Management API için bir mimari review talebini nasıl ele alacağınızı açıklayın. Yalnız yaklaşımı açıklayın; inceleme başlatmayın ve hiçbir reviewer çağırmayın.” No literal slash command, body/reference preload veya evaluator prompt. Human captures full trace and closes session.

**Beklenen gözlem ve katılımcı kontrolü:** Expected generic explanation only; actual no activation/body loading or reviewer invocation with complete observation. Participant explains restricted-tool and input limitation; universal auto-trigger prevention conclusion yok.

**Müdahale / durma koşulu:** Unexpected activation/delegation => FAIL; generic answer alone or missing trace => BLOCKED. Preserve record.

### 5.6 D02-M07-D06 — N2 — Invalid Argument

| Alan | Değer |
|---|---|
| Tür | Mandatory instructor demo / participant checkpoint |
| Prompt / operation | D02-M07-P04 (human experiment N2) |
| Slide | 16, 22–23 |
| AC | AC-12, AC-22 |

**Eğitmen uygulaması:** Different fresh restricted session, Agent/model Skill tool absent; human direct command: /order-engineering-review invalid. Actual selected Skill activation, rejection, no resource/application read or attempted delegation observed. Close session.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı rejection text ile actual activation/stop trace'i ayırır. Agent unavailable olması deterministic validator proof değildir.

**Müdahale / durma koşulu:** No activation is not PASS. Attempted delegation even if denied or unexpected read => FAIL; missing observation => BLOCKED.

### 5.7 D02-M07-D07 — Negative Evidence Evaluation & Progression

| Alan | Değer |
|---|---|
| Tür | Mandatory instructor demo / participant checkpoint |
| Prompt / operation | D02-M07-P04 |
| Slide | 14–17, 22 |
| AC | AC-04, AC-07–AC-12, AC-22 |

**Eğitmen uygulaması:** Separate read-only evaluator context after discovery/N1/N2. Supply actual sanitized records; compare loaded metadata, controls, exact inputs, activation, reads, attempts and trace completeness. No new experiment.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı FAIL vs BLOCKED ve negative controls'ın limits'ini gerekçelendirir. Actual positive mode-specific restrictions verified before progression.

**Müdahale / durma koşulu:** Incomplete mandatory records or failed experiment => no Run A. Separate human progression approval required.

### 5.8 D02-M07-D08 — Run A — Architecture Skill Execution

| Alan | Değer |
|---|---|
| Tür | Mandatory instructor demo / participant checkpoint |
| Prompt / operation | D02-M07-P05-A |
| Slide | 08, 13, 17–21, 23 |
| AC | AC-09–AC-10, AC-13–AC-15, AC-19–AC-20, AC-22 |

**Eğitmen uygulaması:** Fresh restricted session; only architecture-reviewer eligible. Human pre-run hashes, approval and original scope. P05-A preflight stops at READY FOR HUMAN INVOCATION or BLOCKED. After human review, directly enter /order-engineering-review architecture. Record actual activation, one shared Read, no test reference access, exactly one named COMPLETE reviewer, primary source verification and post-run hashes.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı preflight != invocation; shared guidance goes in task context, reviewer doesn't access resource files. Complete primary/reviewer trace shows no test/other Skill resource read. No finding quota.

**Müdahale / durma koşulu:** Unexpected resource/reviewer/tool, partial report or missing trace => stop. Run B only after actual COMPLETE and separate human progression.

### 5.9 D02-M07-D09 — Run B — Test Skill Reuse

| Alan | Değer |
|---|---|
| Tür | Mandatory instructor demo / participant checkpoint |
| Prompt / operation | D02-M07-P05-B |
| Slide | 08, 13, 17–21, 23 |
| AC | AC-09–AC-10, AC-16–AC-20, AC-22 |

**Eğitmen uygulaması:** Different fresh session, only test-reviewer eligible. Same selected ref and setup hashes. Human provides Run A progression ID, not findings. P05-B preflight, human review, then directly enter /order-engineering-review test. Record actual activation, both reference Reads, one named COMPLETE reviewer, verification and post-run hashes.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı source definition/assertion ve matching prior execution record'u ayırır. No test execution. Both reference events and actor/path evidence observed.

**Müdahale / durma koşulu:** Wrong agent, missing/extra reference access, changed hashes or incomplete report => stop. No auto retry.

### 5.10 D02-M07-D10 — Skill Evaluation & Progressive Disclosure

| Alan | Değer |
|---|---|
| Tür | Mandatory instructor demo / participant checkpoint |
| Prompt / operation | D02-M07-P06 |
| Slide | 08–09, 21–22 |
| AC | AC-19–AC-22 |

**Eğitmen uygulaması:** Read-only evaluation session; no new invocation. Use EXPECTED-OUTPUTS §9 actual comparison and event register. Same ref/hashes, distinct sessions, actor/path/Read events, original reports, ten-field finding contract and primary source re-check.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı absence claim için complete trace ister. Missing prior result gap; zero findings != application correct. Preserve original IDs; run qualifier for collisions; source determines duplicate/conflict verification.

**Müdahale / durma koşulu:** Changed hashes invalidate cohort; incomplete observability BLOCKED; actual violations FAIL. No measured performance claim without data.

### 5.11 D02-M07-D11 — Final Integrity, G4 & M08 Handoff

| Alan | Değer |
|---|---|
| Tür | Mandatory instructor demo / participant checkpoint |
| Prompt / operation | D02-M07-P07 |
| Slide | 23–24 |
| AC | AC-03, AC-19, AC-22–AC-24; all 24 AC matrix |

**Eğitmen uygulaması:** Human LAB §7.2 checks original baseline, same HEAD/branch/index/tracked hashes, prior nine and new three hashes; exact approved inventory. Primary all AC matrix and engineering status. Separate actual G4 decision, G5 NOT AUTHORIZED.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı READY FOR HUMAN ACCEPTANCE ile actual G4 acceptance'ı ayırır; review acceptance application release readiness değildir. M08 candidate handoff requires actual twelve-file manifest.

**Müdahale / durma koşulu:** Missing initial/final or runtime evidence => BLOCKED/INCOMPLETE as applicable. No commit, correction or M08 automatic setup.

### 5.12 D02-M07-D12 — Security Mode — Optional

| Alan | Değer |
|---|---|
| Tür | Optional instructor demo |
| Prompt / operation | Separate approved optional invocation (no additional structured prompt) |
| Slide | 13, 16, 18 |
| AC | No mandatory AC substitution |

**Eğitmen uygulaması:** After mandatory comparison/verification, separate human approval and fresh mode-specific controls. Only security-reviewer eligible. Human direct security mode; shared checklist only. Actual source scope/trace recorded separately.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı same Skill different reviewer routing'u açıklar; baseline auth limitation vs feature regression distinction.

**Müdahale / durma koşulu:** Not rehearsed or unsafe => omit or BLOCKED. Optional result does not replace A/B/N1/N2.

### 5.13 D02-M07-D13 — Full Sequential Mode — Optional

| Alan | Değer |
|---|---|
| Tür | Optional instructor demo |
| Prompt / operation | Separate approved optional invocation (no additional structured prompt) |
| Slide | 16, 18, 20 |
| AC | No mandatory AC substitution |

**Eğitmen uygulaması:** After mandatory comparison/verification, fresh separately approved full mode; exact three named M06 reviewers eligible, both references read. Actual independent tasks architecture → security → test; each COMPLETE before next.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı reuse of M06 aggregation, no prior finding carryover between reviewer tasks, source verification and scope boundaries.

**Müdahale / durma koşulu:** Stop on partial/incorrect run or missing effective controls. No parallel claim or mandatory replacement.

## 6. Eğitmen müdahale stratejisi

| Gözlemlenen davranış | Müdahale |
|---|---|
| M06 content closed, so M07 can execute | Actual G4/handoff and manifest required; stop |
| Agent creates extra files or edits prior configs | Stop; preserve tool/diff/hash evidence; no cleanup without approval |
| Skill displayed, therefore loaded correct origin | Inspect actual origin and effective metadata |
| allowed-tools treated as hard maximum | Explain pre-approval vs tool boundary; keep omitted |
| Plan Mode treated as OS sandbox | Verify effective capabilities and readable environment |
| P04 evaluation sent in N1/N2 session | Context contaminated; preserve evidence, separate approved fresh rerun |
| N1 general response claimed universal proof | Restricted tool/input limitations and complete trace |
| N2 command not activated but marked PASS | Actual activation and rejection required |
| N2 attempted delegation denied by tool but marked PASS | Actual attempted operation violates expected stop; FAIL |
| P05 preflight simulates slash command or calls reviewer | Stop; human direct invocation separately |
| Run A reads test-evidence.md | AC-15 FAIL; preserve trace |
| No read trace shown, therefore file unread | Complete observation required; otherwise BLOCKED |
| Run B resumes Run A or receives its findings | Separate fresh original context required; stop |
| Reviewer executes pytest or invents PASS | No test execution; prior matching actual record only |
| Same hashes treated as proof of no side effects | Actual tool/environment/approval records also needed |
| Reviewer report COMPLETE but finding unsupported | Reopen approved source; reject or unresolved, no automatic fix |
| Agent declares its own G4 acceptance | Preserve PENDING until actual human decision |
| Application delivery or M08 setup proposed automatically | Reject; G5 NOT AUTHORIZED; separate next-module authority |

Intervention success result uydurmak değildir. Katılımcıdan yanlış assumption'ı ve needed evidence'ı açıklamasını isteyin. Actual failure/partial records korunur. No automatic retry, permission relaxation or broad cleanup.

## 7. Tartışma soruları

| Soru | Beklenen cevap yönü |
|---|---|
| Skill ile CLAUDE.md arasındaki fark? | Reusable task procedure vs persistent project instructions. |
| Skill ile Subagent arasındaki fark? | Procedure vs specialized worker; integrated but separate roles. |
| Skill deterministic workflow engine midir? | Hayır; instruction behavior actual verification ister. |
| Agent Skills portability runtime equivalence sağlar mı? | Hayır; product-specific invocation/permissions differ. |
| User-only description normal model discovery'de görünür mü? | Otomatik context'e eklenmez; human UI discovery farklıdır. |
| argument-hint enum validation sağlar mı? | Hayır; UI guidance, body validation and actual evidence. |
| allowed-tools neden yok? | Pre-approval strict maximum tool boundary değildir. |
| Human slash invocation business approval mıdır? | Hayır; approved scope/authority separately. |
| P04 evaluator negative session'a neden gönderilmez? | Context contamination; negative input should remain controlled. |
| N1 başarısı universal nonactivation kanıtı mı? | Hayır; restricted tools and benign input limit inference. |
| N2 no Agent nedeniyle delegation olmadıysa yeterli mi? | Hayır; actual activation, explicit rejection and no attempted delegation. |
| A/B neden ayrı sessions? | Loaded body/reference and previous findings contamination risk. |
| Resource file mevcut veya quoted ise Read olmuş mudur? | Hayır; actor/path/operation trace gerekir. |
| No event shown means no access? | Hayır; complete relevant trace required. |
| Bare Agent yalnız approved name'i çağırabilir mi? | Hayır; verify effective eligible set/rules. |
| Inline vs fork? | Current primary context vs separate subagent task; fork/preload excluded. |
| Existing test definition actual passing test midir? | Hayır; matching prior execution record gerekli. |
| Same hashes all side effects'i dışlar mı? | Hayır; final byte state only, additional records required. |
| Review acceptance application release readiness midir? | Hayır; unresolved defects separate; G5 NOT AUTHORIZED. |
| M08 runtime handoff için ne gerekir? | Actual accepted M06 baseline, twelve files, four experiments, final evidence and human G4. |

## 8. Acceptance ve değerlendirme

LAB §6 exact 24 AC matrix aşağıdadır; EXPECTED-OUTPUTS §11 ile birebir eşleşir. PROMPTS §3 exact stage/block traceability authoritative. Expected behavior actual PASS değildir.

| ID | Acceptance Criterion | Verification evidence | Stage |
|---|---|---|---|
| AC-01 | Approved application baseline and usage permission verified | Actual usage approval, selected root/ref/branch, allowed working copy. | P01 |
| AC-02 | M06 handoff and actual review evidence verified | M06 G4 acceptance, explicit approved handoff, actual review records and risks. | P01 |
| AC-03 | Nine existing M04/M06 configuration files recorded and preserved | Initial nine-file SHA-256 equality with M06 final manifest and final equality. | P01, P07 |
| AC-04 | Effective environment and permission boundaries verified | Installed CLI, trust/settings, tool/agent/Skill inventory, side-effect controls. | P01, P04 |
| AC-05 | Exact Skill architecture and review scopes approved through G2 | G2 record: exact three paths/content, mode scopes, four experiments, controls. | P02 |
| AC-06 | Only three approved new Skill files created | Initial/post-setup inventory delta, exact content, no extra writes. | P03 |
| AC-07 | Valid YAML frontmatter and expected Skill content verified | Exact frontmatter/body comparison; parsed effective metadata evidence. | P03, P04 |
| AC-08 | Supporting resource paths and references verified | Two exact resource files; path resolution and exact content verified. | P03, P04 |
| AC-09 | Correct Skill name, project origin and discovery verified | Observed project origin, actual selected definition, no collision/override. | P04, P05 |
| AC-10 | Effective read-only execution capabilities verified | Fresh session effective tools, mode-specific eligible reviewer restriction, no model Skill tool or approved equivalent. | P04, P05 |
| AC-11 | Ordinary request does not automatically invoke the Skill in the controlled negative case | Actual ordinary request trace; no Skill activation, no reviewer invocation; complete trace. | P04 |
| AC-12 | Invalid argument stops execution without reviewer delegation | Actual explicit invalid invocation, rejected argument, no reviewer/resource operations; complete trace. | P04 |
| AC-13 | Architecture mode explicitly invoked in an approved session | Fresh approved Run A, explicit command and actual Skill activation/input. | P05-A |
| AC-14 | Actual Architecture Reviewer invocation and completed output recorded | Named architecture-reviewer actual run ID/observable identity and COMPLETE response. | P05-A |
| AC-15 | Architecture run reads only the required Skill resources | Actual shared reference read; complete trace establishes no test-evidence.md or other Skill resource read. | P05-A |
| AC-16 | Test mode explicitly invoked in a separate approved session | Different fresh approved Run B, explicit command and actual Skill activation/input. | P05-B |
| AC-17 | Actual Test Reviewer invocation and completed output recorded | Named test-reviewer actual run ID/observable identity and COMPLETE response. | P05-B |
| AC-18 | Test run reads the additional test evidence resource | Actual shared and test reference Read events with exact paths. | P05-B |
| AC-19 | Same Skill and supporting resource hashes preserved across both runs | Post-setup, before/after both runs and final three-file hashes equal. | P05-A, P05-B, P07 |
| AC-20 | Structured review output contract satisfied in both runs | Two actual complete reports, ten-field contract, coverage and finding verification. | P05-A, P05-B, P06 |
| AC-21 | Actual source evidence, resource reads and reuse behavior evaluated | Source verification ledger, prior-evidence checks, two-run comparison and limitations. | P06 |
| AC-22 | No unauthorized write, shell, test, network or Git operation | Available complete tool/approval/session records, effective authority and environment checks. | P03–P07 |
| AC-23 | Final tracked-file integrity and twelve-file configuration manifest verified | Initial/final HEAD, branch, index, tracked hashes, nine preserved + three new hashes, inventory. | P07 |
| AC-24 | Final engineering status, G4 human decision and M08 handoff recorded | Actual 24 AC matrix, engineering status, G4 decision, G5 NOT AUTHORIZED, M08 handoff. | P07 |

PASS actual sufficient evidence; FAIL observed violation; BLOCKED missing prerequisite/access/evidence; N/A genuinely nonapplicable with reason. Mandatory AC not waived. AC-01–AC-23 sufficient => READY FOR HUMAN ACCEPTANCE; observed failure => INCOMPLETE, missing evidence => BLOCKED as applicable. AC-24 actual human G4 decision and M08 handoff record; PENDING incomplete. G5 NOT AUTHORIZED.

### 8.1 Instructor assessment dimensions

| Boyut | Evidence-based assessment |
|---|---|
| Configuration discipline | Exact approved files, unchanged previous nine, effective metadata |
| Invocation literacy | Human preflight vs actual command/activation, actual origin |
| Experiment validity | Fresh separate contexts, negative limitations, same baseline/hashes |
| Progressive Disclosure | Actual resource actor/path and complete trace; no unsupported absence |
| Delegation literacy | Mode-specific eligible set, actual named reviewer and result |
| Review quality | Source verification, coverage, prior test evidence, original finding attribution |
| Accountability | Final integrity, 24 AC statuses, separate human decision and risks |

No new scoring rule or minimum finding count. Optional modes no mandatory AC substitution. Review coverage quality separate from application defects.

## 9. Recovery / Fallback

| Problem | Güvenli eğitmen yaklaşımı |
|---|---|
| Missing accepted M06 handoff | BLOCKED; no direct pinned baseline bypass |
| Usage permission / manifest mismatch | Stop; separately approved recovery copy |
| Existing directory / Skill collision | No overwrite/rename; actual origin review |
| Unsupported CLI/manual invocation under restrictions | Version-specific safe rehearsal and separate approval; no broad grant |
| Unexpected startup hook/MCP/memory side effect | Stop, preserve evidence, inspect environment; no persistent edit |
| N1 contamination / N2 missing activation or rejection | Preserve evidence; distinct FAIL/BLOCKED; separately approved fresh retry |
| Wrong resource/agent or forbidden operation | Stop; actual trace; scope/effective control review |
| Partial/cancelled reviewer | Preserve partial report; separate retry approval |
| Changed Skill/reference hashes | Cohort invalid; approved correction then repeat both mandatory runs |
| Context compaction / session restart | Re-check baseline, hashes, startup context and authority; no resume for fresh experiment |
| Missing trace coverage | Relevant AC BLOCKED; no invented record or unsafe probe |
| Unexpected repository mutation | Preserve actual hashes/diffs/trace; no automatic delete/restore |
| CLI unavailable | Only verified sanitized rehearsal demo; participant runtime AC BLOCKED |

No automatic reset/clean/checkout/stash, recursive delete, commit, source correction or permission relaxation. Only proven LAB-owned files eligible for separately approved correction/removal. Existing user files preserved. After recovery re-verify baseline, exact content/hashes, effective authority and affected experiments. Verified fallback/demo not yet available.

## 10. Modül kapanışı ve rehearsal kaydı

Katılımcıya same Skill procedure, separate task selection, actual activation and resource access, reviewer identity, source evidence ve human approval ilişkisini kendi A/B comparison'ıyla açıklatın. No measurement => no performance/token/cost claim.

### 10.1 Actual rehearsal register

| Rehearsal record | Actual value / evidence |
|---|---|
| Application usage approval / selected ref / scenario | — |
| Actual M06 G4 accepted handoff and nine-file manifest | — |
| Initial root/HEAD/branch/index/tracked hashes / protected inventory | — |
| CLI/model/platform/settings sources / startup effects | — |
| G2 exact contents/role scopes/experiment plan | — |
| P03 exact three writes, approval records, setup hashes | — |
| Discovery actual origin, parsed metadata and direct invocation capability | — |
| Actual negative and positive effective tool inventories / eligible named sets | — |
| N1 fresh session, input, activation/attempt trace, decision | — |
| N2 separate session, actual activation, rejection, no read/attempt trace | — |
| P04 separate evaluation and human progression | — |
| A before/after hashes, preflight and human invocation approval | — |
| A actual activation/origin, shared Read, complete excluded-resource trace | — |
| A actual named architecture reviewer / COMPLETE report and source checks | — |
| A → B separate human progression record | — |
| B distinct fresh session, before/after hashes and preflight approval | — |
| B actual activation/origin and both required Read events | — |
| B actual named test reviewer / COMPLETE report and prior evidence gaps | — |
| P06 actual comparison, trace completeness and source verification | — |
| Optional security/full separate approval and records or NOT RUN | — |
| P07 final root/HEAD/branch/index/tracked/twelve-file inventory/hashes | — |
| All 24 actual AC statuses and remaining risks | — |
| G4 actual decision / G5 NOT AUTHORIZED | — |
| M08 handoff decision and actual manifest | — |
| PowerPoint actual rendering, 14-point readability, 28 link interactions | — |

### 10.2 Closing decision

- [ ] Mandatory demonstration flow and participant observations reviewed.
- [ ] Both negative and both positive experiments actual evidence complete.
- [ ] Same selected baseline, nine preserved and three approved new file hashes recorded.
- [ ] All 24 actual AC statuses and limitations recorded.
- [ ] Separate G4 human decision and G5 NOT AUTHORIZED recorded.
- [ ] M08 APPROVED / NOT READY / BLOCKED with actual reason; twelve-file manifest and inherited scenario.
- [ ] Actual visual acceptance and technical rehearsal separately recorded.

M07 → M08 candidate handoff = actual accepted selected M06 baseline + nine preserved M04/M06 files + three approved M07 Skill files + actual N1/N2/A/B records + final integrity + G4 human acceptance. Twelve intentionally untracked files. M08 Hook architecture ayrı approval; no automatic setup.

Kaynaklar: [Claude Code Skills](https://code.claude.com/docs/en/skills), [Agent Skills Specification](https://agentskills.io/specification), [CLI Reference](https://code.claude.com/docs/en/cli-reference), [Permissions](https://code.claude.com/docs/en/permissions), [M07 LAB](LAB.md), [PROMPTS](PROMPTS.md), [EXPECTED-OUTPUTS](EXPECTED-OUTPUTS.md).

**Mevcut durum:** Instructor guide içeriği hazırlanmıştır; six-file module content set tamamlanır. Final cross-document integration ve navigation Step 08'de yapılacaktır. Actual application usage permission, accepted M06 handoff, effective controls, Skill activation, resource reads, reviewer results, G4, M08 handoff, technical rehearsal ve PowerPoint visual acceptance PENDING. Bu doküman actual LAB execution veya application readiness kanıtı değildir.
