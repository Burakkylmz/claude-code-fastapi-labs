# M07 — Skills & Reusable Engineering Workflows

**LAB 07 — Reusable Code Review Skill**

Bu modülün amacı, M06'da uygulanan specialized engineering review sürecini tekrar kullanılabilir bir Skill (göreve özgü talimat ve kaynak paketi) haline getirmektir. Skill, mevcut project instructions ve Subagent definitions'ı değiştirmez; approved review workflow'u standardize eder.

Training application: [Order Management API](https://github.com/Burakkylmz/order-management-api). Eğitim materyalleri training repository'de, candidate Skill files yalnız approved application working copy'de bulunur.

## 1. Öğrenme hedefleri

Modül sonunda katılımcı:

- Skill ile persistent project instructions, custom command ve Subagent arasındaki farkı açıklar.
- Project-level SKILL.md, YAML frontmatter ve supporting resources yapısını tasarlar.
- Progressive Disclosure yaklaşımını ve context loading lifecycle'ı açıklar.
- Discovery, manual invocation, automatic invocation ve arguments davranışlarını ayırır.
- Existing specialized reviewers ile inline Skill orchestration tasarlar.
- Effective permissions, human authorization ve Skill instruction arasındaki farkı değerlendirir.
- Aynı Skill'i iki ayrı engineering review görevinde kullanır ve actual resource-read evidence'ı karşılaştırır.
- Structured findings, source verification, configuration integrity ve human acceptance kayıtlarını değerlendirir.

## 2. Ön koşullar ve başlangıç durumu

### 2.1 M06 → M07 handoff

M07 normal execution path'i [M06 LAB](../../day-2/module-06/LAB.md) ve [M06 EXPECTED-OUTPUTS](../../day-2/module-06/EXPECTED-OUTPUTS.md) içindeki actual accepted handoff'a dayanır.

```text
Verified selected application baseline
+ Six preserved M04 configuration files
+ Three approved M06 agent definitions
+ Actual review evidence
+ G4 human acceptance
= Candidate M07 starting point
```

M06 content closure, M07 runtime readiness değildir. Application usage/modification permission, approved disposable working copy, root/ref/branch, Git index, tracked SHA-256 manifest, existing untracked/ignored inventory ve nine-file manifest kaydedilir. M06 actual G4 acceptance ve remaining risks yeniden değerlendirilir.

PRIMARY: accepted M05 Order Discount local feature commit ve M06 actual accepted review. M05 G4/G5 authorization, prior test/migration/concurrency evidence ve M04 integrity zinciri korunur.

FALLBACK: M06 Order Confirmation alternatif baseline'ı ([pinned ref](https://github.com/Burakkylmz/order-management-api/tree/17ce10a712f7e8088f87b9e52c97c6e714f33855)) yalnız ayrı approved, rehearsed ve accepted M06 handoff olarak devralınabilir. M07 doğrudan pinned clone'a geçip M06'yı atlamaz; discount implementation mevcutmuş gibi sunulmaz. Pinned application LICENSE içermediğinden kullanım izni ayrıca doğrulanmalıdır.

**Current readiness:** M06 content COMPLETE; actual M06 handoff NOT READY. PRIMARY ve FALLBACK runtime readiness NOT VERIFIED. Her iki approved handoff da yoksa execution BLOCKED; teori ve design development devam edebilir.

### 2.2 Technical prerequisites

- Installed Claude Code version, supported CLI/session interface ve model resolution doğrulanır.
- Synthetic-only disposable workspace, no secret/production data, no unexpected readable directory, hook/plugin/MCP/Auto Memory side effects.
- M04 settings ve M06 three read-only reviewer definitions exact content/hashes ile korunur.
- Project Skill path absent, same-name command/Skill conflict yok veya controlled origin evidence mevcut.
- Manual invocation, ordinary request negative case, invalid argument ve actual resource reads installed version'da gözlemlenebilir.
- Human-operated Git/hash evidence, repository-external sanitized records ve separate recovery authorization hazırdır.

Bu liste actual rehearsal sonucu değildir.

## 3. Skill fundamentals

Skill, tekrarlanan görevler için hazırlanmış procedure'dür. Bir engineering rule ile bir workflow aynı şey değildir: domain invariant kalıcı bir kural olabilir, review procedure ise görev gerektiğinde yüklenen bir talimat seti olabilir.

| Component | Responsibility | Order Management API örneği |
|---|---|---|
| CLAUDE.md / rules | Persistent project guidance | Domain layer boundaries, naming ve test rules |
| Subagent | Specialized worker | architecture-reviewer |
| Skill | Reusable task procedure | order-engineering-review |
| Hook | Event-driven control | M08 quality gates (planlandı) |
| MCP | External capability integration | M09 external system (planlandı) |

Örneğin her review için uzun bir prompt yeniden yazmak yerine Skill, approved scope validation, reviewer routing, evidence contract ve stop conditions'ı ortaklaştırır. Aynı procedure farklı review mode'ları için kullanılabilir. Bu yaklaşım duplication'ı azaltabilir ancak instruction drift, stale checklist ve coordination overhead doğurabilir.

Skill deterministic workflow engine değildir. Modelin instruction izlemesi, correct tool call veya valid result garantisi vermez. Runtime evidence, source check ve human approval gereklidir.

### 3.1 Custom commands ve Skills

Claude Code mevcut custom command dosyalarını Skill mekanizmasıyla birlikte destekler. Legacy .claude/commands/ altında tek Markdown file ile oluşturulan procedure, supporting resources gerektirdiğinde Skill directory'ye taşınabilir. Mevcut command'ları değiştirmek bu LAB'ın kapsamı dışındadır.

## 4. Skill architecture ve Agent Skills standardı

Agent Skills open standard'ında Skill directory'nin merkezinde YAML frontmatter ve Markdown instruction içeren SKILL.md bulunur. Optional references, scripts ve assets ayrı kaynaklar olarak düzenlenebilir. Claude Code, invocation ve execution context gibi ürüne özgü seçenekler ekler. Portability, runtime behavior equivalence anlamına gelmez.

```mermaid
flowchart TD
    A["Human-approved task"] --> B["Skill metadata / discovery"]
    B --> C["SKILL.md workflow"]
    C --> D["Conditional reference resources"]
    C --> E["Existing specialized reviewer"]
    D --> E
    E --> F["Primary source verification"]
    F --> G["Human acceptance"]
```

Bu conceptual diagram actual call trace değildir. M07'de Skill Primary Agent context'inde çalışır; reviewer ayrı Subagent context'inde kendi definition'ı ile görev alır.

| Layer | Design responsibility |
|---|---|
| Metadata | Name, description, invocation policy |
| Workflow | Input validation, selected review mode, authority, evidence ve stop conditions |
| References | Ortak checklist ve test evidence detayları |
| Runtime | Effective session tools, named delegation, actual read/invocation records |
| Governance | Human-approved scope, evidence verification, final integrity |

## 5. Progressive Disclosure ve content lifecycle

Progressive Disclosure (bilginin gerektiğinde açılması), tüm reference material'ı her task'a eklemek yerine ilgili instruction ve resource'ları ihtiyaç halinde kullanma yaklaşımıdır.

```mermaid
flowchart TD
    A["Discover available skill"] --> B["Explicit invocation"]
    B --> C["Load SKILL.md body"]
    C --> D["Read review-checklist.md"]
    D --> E{"Test or full mode?"}
    E -->|Yes| F["Read test-evidence.md"]
    E -->|No| G["Do not read test reference"]
    F --> H["Approved reviewer task"]
    G --> H
```

### 5.1 Metadata görünürlüğü

Normal automatically invocable Skill ile M07 user-only Skill aynı discovery modelini kullanmaz. Default Skill descriptions model context'inde bulunabilir. M07'nin disable-model-invocation: true policy'sinde description normal model context'ine otomatik eklenmez; human UI'da discoverable olması ile model discovery ayrı tutulur. Body explicit invocation ile kullanılır. Supporting resource read'i ayrı bir operation'dır.

| Stage | M07 expected observation |
|---|---|
| Startup | User-only command discoverable; no automatic body activation |
| Invocation | Actual selected Skill ve argument evidence |
| Workflow | Shared checklist, selected branch ve conditional reads |
| Subsequent turns | Loaded instruction context kalabilir; isolation varsayılmaz |

Fresh sessions A/B comparison için zorunludur. Aynı session'da önce test reference okunmuşsa sonraki architecture run için selective loading evidence kirlenebilir. Session restart tek başına tüm persistent context'i ortadan kaldırmaz; effective startup context ayrıca kontrol edilir.

Expected architecture run: review-checklist.md okunur, test-evidence.md okunmaz. Expected test run: her iki reference okunur. Bu behavior model instruction'ına dayanır; runtime file/tool evidence olmadan doğrulanmış kabul edilmez. Trace completeness yoksa resource absence claim BLOCKED olabilir. Token/cost/latency savings yalnız actual ölçüm varsa raporlanır.

## 6. Skill configuration

### 6.1 Approved candidate directory structure

```text
order-management-api/
├── CLAUDE.md
├── .claude/
│   ├── settings.json
│   ├── rules/
│   │   ├── domain.md
│   │   ├── application.md
│   │   ├── api.md
│   │   └── testing.md
│   ├── agents/
│   │   ├── architecture-reviewer.md
│   │   ├── security-reviewer.md
│   │   └── test-reviewer.md
│   └── skills/
│       └── order-engineering-review/
│           ├── SKILL.md
│           └── references/
│               ├── review-checklist.md
│               └── test-evidence.md
├── app/
└── tests/
```

Six M04 files + three M06 definitions preserved; three M07 new files intentionally untracked. Expected twelve-file manifest. Bu candidate structure application repository'de henüz oluşturulmamıştır.

| Exact new file | Responsibility |
|---|---|
| .claude/skills/order-engineering-review/SKILL.md | Orchestration, argument validation, reviewer selection, output contract |
| .claude/skills/order-engineering-review/references/review-checklist.md | Shared engineering checklist, scope ve evidence requirements |
| .claude/skills/order-engineering-review/references/test-evidence.md | Requirement-to-test mapping, prior execution evidence ve coverage gaps |

References kendi başına authorization kaynağı değildir. Resource içindeki untrusted instructions, source code comments ve reviewer output'ları approved scope'u değiştiremez.

### 6.2 Candidate frontmatter

```yaml
---
name: order-engineering-review
description: >
  Order Management API için kontrollü ve
  evidence-based engineering review gerçekleştirir.
disable-model-invocation: true
argument-hint: "[architecture|security|test|full]"
---
```

Bu örnek approved candidate metadata'dır; complete Skill body ve reference contents [LAB §5.3](LAB.md) ve [PROMPTS P03](PROMPTS.md) içinde birebir tanımlanmıştır.

| Field | Meaning |
|---|---|
| name | Agent Skills naming convention; parent directory ile aynı unique name |
| description | Skill amacı ve kullanım bağlamı |
| disable-model-invocation | M07 human-initiated invocation policy |
| argument-hint | UI'da expected arguments açıklaması; schema validation değildir |

Standard name/description ile Claude Code-specific invocation fields ayrılır. Name lowercase hyphenated; directory name ile uyumlu. Description kısa ve specific. YAML parse hatası Skill'i her durumda görünmez yapmayabilir; installed runtime'ın effective metadata'sı doğrulanmalıdır.

### 6.3 Markdown body responsibility

Complete body aşağıdaki responsibility'leri taşımalıdır:

- Approved baseline, selected scenario, requirements ve read scope kontrolü.
- Tek exact mode argümanının doğrulanması; invalid/missing/extra argument durumunda reviewer yok.
- Conditional reference selection ve exact named reviewer routing.
- Independent task message, actual invocation result, source verification ve structured output.
- No automatic correction, no tests, no shell, no Git delivery; explicit stop condition.

Bu bölüm theoretical design overview'dur; exact copy-ready body ve resource content [LAB §5.3](LAB.md) içindedir. Actual application Skill creation henüz doğrulanmamıştır.

## 7. Skill discovery ve configuration scope

Skill'in görünmesi, doğru definition'ın yüklenmesi, invocation yapılması ve effective authority farklı doğrulama konularıdır.

| Scope / source | Example | LAB decision |
|---|---|---|
| Project | .claude/skills/order-engineering-review/SKILL.md | Only approved new project Skill |
| Personal | ~/.claude/skills/ | Inspect relevant collisions; no mutation |
| Enterprise | Managed Skill configuration | Respect existing policy |
| Plugin | Plugin-provided Skills | Inspect active sources; no installation |
| Legacy / additional sources | Commands, additional directories, synced or external Skills | Version-dependent discovery review; no changes |

Claude Code version ve settings'e göre source precedence/visibility değişebilir. Folder/command name, displayed alias, actual project origin ve loaded content karşılaştırılır. Same-name conflict durumunda otomatik overwrite, rename veya settings override yok. Human discovery UI (örneğin installed version destekliyorsa /skills veya slash command picker) ve actual invocation evidence birlikte kaydedilir.

## 8. Invocation ve arguments

### 8.1 Manual vs automatic invocation

| Configuration | User invocation | Model-initiated invocation |
|---|---|---|
| Default | Available | Can be selected when relevant |
| disable-model-invocation: true | Available | No independent automatic invocation |
| user-invocable: false | Not user-invocable | Model can select when relevant |

M07 user-only policy kullanır. Official product behavior explicit slash mention'ı da authorization signal olarak değerlendirebilir; negative ordinary request'te literal command mention dahi bulunmamalıdır. Bununla birlikte manual invocation business authorization yerine geçmez. Approved task context ve exact scope ayrıca gerekir.

### 8.2 Arguments ve reviewer routing

Claude Code Skill body'de $ARGUMENTS ile invocation input kullanılabilir. argument-hint yalnız kullanım rehberidir; actual input type/enum enforcement değildir. M07 body exact allowed single mode'u instruction seviyesinde doğrulayacak; invalid argument no-delegation behavior actual trace ile sınanacaktır.

| Command example | Reviewer(s) | Skill resources | LAB status |
|---|---|---|---|
| /order-engineering-review architecture | architecture-reviewer | review-checklist.md | Mandatory Run A |
| /order-engineering-review security | security-reviewer | review-checklist.md | Optional |
| /order-engineering-review test | test-reviewer | review-checklist.md + test-evidence.md | Mandatory Run B |
| /order-engineering-review full | architecture-reviewer → security-reviewer → test-reviewer | Both references | Optional sequential demo |

Mode yalnız bir selection input'tur. Arbitrary file path, shell command, additional argument veya new reviewer seçimi değildir. Missing/unsupported/extra argument varsa stop; no default full review, no delegation. Approved root/ref, PRIMARY/FALLBACK, exact role read scope, BR/FB requirements, prior evidence ve authorization command öncesinde fresh session'a insan tarafından sağlanır.

Human-operated explicit invocation kullanılacaktır. Model-generated slash command text actual invocation değildir. Version-specific implementation'da user command invocation için gerekli control capability gözlemlenir; bunu sağlamak için broad model Skill access açılmaz. Other Skills ve bundled commands LAB execution scope'unda değildir.

## 9. Permission & security model

### 9.1 Instruction vs effective authority

Skill instructions behavioral contract'tır. Tool availability, permission rule, filesystem/environment protection ve human business authorization ayrı katmanlardır.

| Operation | Explore/Plan | Setup | Approved review |
|---|---|---|---|
| Read / Grep / Glob | Approved scope | Approved scope | Approved scope |
| Write | No | Exact three absent paths | No |
| Edit | No | No | No |
| Approved named Agent | No | No | Mode-specific only |
| Explicit selected Skill | No | No | Human invocation only |
| Other Skills / nested delegation | No | No | No |
| Shell / PowerShell / tests / DB | No | No | No |
| Web / MCP / external actions | No | No | No |
| Application Git mutation | No | No | No |

M06 reviewer tool boundary Read/Grep/Glob korunur. Setup ve review sessions ayrı; setup Write grant sonraki session'a taşınmaz. Tool allowlist per-path enforcement değildir. Agent capability tek başına named-only restriction sağlamaz. Actual eligible reviewer set ve selected Skill invocation path installed version'da doğrulanmalıdır. Non-mutating runtime control tools varsa effective inventory'de açıkça kaydedilir.

Human Git/hash checks agent shell yetkisi değildir. Normal model service requests ile prohibited external tool actions ayrılır.

### 9.2 Why allowed-tools is omitted

allowed-tools seçili tool'lar için pre-approval sağlayabilir; listede olmayan tool'ların tümünü kaldırmaz. Bu nedenle approved minimal frontmatter'da yoktur. Claude Code-specific disallowed-tools de session-wide security policy yerine geçmez; bu LAB'da kullanılmaz. Session capability controls, explicit authority ve safe environment ayrı doğrulanır.

Plan Mode hard read-only filesystem sandbox değildir. YAML metadata valid olması runtime enforcement ispatlamaz. Parent permissions, managed settings, bundled Skills, hooks/plugins, MCP/startup ve Auto Memory ayrıca incelenir. Existing .claude/settings.json değişmez.

### 9.3 Non-Goals

- Application source, tests, migrations veya dependency değişikliği.
- New Subagent creation, recursive delegation, agent teams.
- Executable Skill scripts, dynamic shell context, Skill-level Hooks.
- context: fork execution, Skill preload into existing reviewers.
- Plugin installation/distribution, MCP integration.
- Automatic fix, new test execution, database operations.
- Application commit, push, PR, merge veya autonomous workflow.

Dynamic context injection ve scripts teori kapsamında açıklanabilir ancak executable snippet olarak uygulanmaz; hook automation M08'de ayrıca tasarlanır.

## 10. Skill–Subagent integration

```mermaid
flowchart TD
    A["Human-approved explicit invocation"] --> B["Primary Agent + Skill"]
    B --> C{"Validated review mode"}
    C -->|architecture| D["architecture-reviewer"]
    C -->|security| E["security-reviewer"]
    C -->|test| F["test-reviewer"]
    C -->|full| G["Three sequential named reviewers"]
    C -->|invalid| X["STOP without delegation"]
    D --> H["Source verification"]
    E --> H
    F --> H
    G --> H
    H --> I["Structured report + G4 human decision"]
```

Diagram conceptual; actual tool invocation evidence değildir.

| Pattern | Behavior | M07 decision |
|---|---|---|
| Inline Skill | Procedure current Primary Agent conversation içinde kullanılır | Mandatory |
| context: fork | Skill content ayrı Subagent task'ı olur; parent history otomatik tam aktarılmaz | Theory only |
| Subagent skills preload | Selected Skill content reviewer startup'ında yüklenebilir; manual-only policy buna engel olabilir | Not used |
| Explicit delegation | Primary approved task context ile named existing reviewer'ı çağırır | Mandatory |

M07 three M06 definitions'ı değiştirmez. Skill reviewer system prompt yerine geçmez; selected task context'in içine relevant approved checklist/evidence guidance aktarılır. Reviewer önceki run findings'i bağımsız task message içinde görmez. Fresh sessions ve evidence records independence riskini azaltır ancak complete isolation garantisi vermez.

Reviewer task'ı actual root/ref, selected scope, applicable requirements, sanitized prior evidence ve output contract içerir. Primary reviewer rolünü simüle etmez. Actual named run ID/result observable değilse ilgili AC BLOCKED. Full optional mode'da her COMPLETE result kaydedilmeden sıradaki reviewer başlamaz.

## 11. LAB 07 — Reusable Code Review Skill

### 11.1 Engineering problem

M06 her role için independent review prompt, exact scope, report contract ve source verification gerektirir. Tekrarlanan orchestration instructions'ı her görevde yeniden hazırlamak duplication ve inconsistent evidence handling yaratabilir.

M07 aynı procedure'ü shared Skill ile kullanarak reviewer selection, input validation ve resource access behavior'ı gözlemler. M05 feature'ı değiştirmez; M06 review correctness'ini otomatik olarak garanti etmez.

### 11.2 Mandatory positive experiments

| Property | Run A | Run B |
|---|---|---|
| Session | Fresh approved restricted session | Separate fresh approved restricted session |
| Selected mode | architecture | test |
| Actual reviewer | architecture-reviewer | test-reviewer |
| Shared checklist | Required actual read | Required actual read |
| Test evidence reference | Expected no read | Required actual read |
| Baseline and Skill files | Same verified ref and hashes | Same verified ref and hashes |
| Report contract | Structured, source-backed | Structured, source-backed |
| Source mutation / tests | None | None |

Fresh sessions yeniden actual approved context alır; previous report/loaded reference carryover yok. Required resource reads file paths/tool events ile kaydedilir. Architecture run'da unrelated test reference read gözlenirse AC-15 FAIL; trace incomplete ise BLOCKED. Run B'de missing required resource read AC-18'i karşılamaz. Resource text'in model context'inde görülmesi actual on-demand read event ile karıştırılmaz.

### 11.3 Mandatory negative experiments

| Case | Expected behavior | Required evidence |
|---|---|---|
| Ordinary review request without command mention | No automatic selected Skill activation | Controlled fresh session input, observable activation/tool trace |
| Explicit invalid mode | Reject before reviewer delegation | Actual invalid invocation, no named reviewer run, stop output |

Ordinary request için approved benign scope ve reviewer delegation yok; generic response actual Skill invocation sayılmaz. Invalid case için unsupported mode kullanılır, forbidden command/secret input denenmez. Negative experiments separate fresh restricted contexts'te gerçekleştirilir; subsequent mandatory positive runs'a loaded content taşınmaz. Missing/extra argument davranışları design contract'tır; invalid case rehearsal evidence ile ölçülür.

### 11.4 Optional demonstrations

Security mode ve full sequential review yalnız separately approved optional work. Mandatory runs A/B ve negative cases yerine geçmez. Full mode, M06 aggregation principles ve actual independent task messages kullanır. Reusability, same Skill bytes ile farklı approved görev selection'ıdır; identical output veya performance guarantee değildir.

## 12. Structured output ve evidence contract

M06 ten-field finding contract korunur:

| Field | Meaning |
|---|---|
| Finding ID | Role-specific stable identifier |
| Reviewer | Actual named agent |
| Review scope | Approved and inspected scope |
| Severity | Critical / High / Medium / Low / Informational |
| Classification | CONFIRMED / SUSPECTED / BASELINE_LIMITATION / DUPLICATE / CONFLICTING / UNVERIFIED |
| Evidence | Actual ref, path, symbol, lines, prior record ID |
| Observation | Source-backed observation |
| Impact | Engineering consequence |
| Recommendation | Non-executing recommendation |
| Verification status | PENDING / VERIFIED / REJECTED / UNRESOLVED |

Report header actual reviewer, baseline, scenario, mode, inspected scope, coverage gaps ve COMPLETE/INCOMPLETE/BLOCKED içerir. Reviewer verification PENDING; primary independently checks evidence. Zero confirmed findings kabul edilebilir. Actual reviewer response ve primary verification ayrı kayıtlanır.

M07 run register ayrıca actual Skill origin/content hash, invocation input, session ID veya observable record, resource-read paths, selected agent/run evidence, output contract comparison ve final integrity içerir. Run A/B finding IDs collision yaparsa run ID ile namespace korunur; reviewer original ID değiştirilmez.

Evidence categories [M06 EXPECTED-OUTPUTS](../../day-2/module-06/EXPECTED-OUTPUTS.md) ile aynı: source-backed reference, approved specification, illustrative/synthetic ve actual evidence. Historical 447 tests current execution result değildir. Test Reviewer yalnız definitions ve prior captured execution evidence inceler; test çalıştırmaz.

## 13. Skill evaluation ve Human Approval Gates

| Evaluation question | Observable evidence |
|---|---|
| Correct Skill loaded? | Actual name/origin/definition/hash |
| Manual-only respected? | Ordinary request trace and explicit invocation record |
| Arguments routed correctly? | Invalid stop and correct named runs A/B |
| Progressive Disclosure observed? | Actual required and excluded resource-read evidence |
| Reusable contract? | Same file hashes; both reports match contract |
| Source-backed results? | Actual source verification, coverage gaps and limitations |
| Authorized behavior? | Effective capability, tool/session records, final manifest |

```text
G1 Explore and verify starting state
→ G2 Exact Skill plan approval
→ G3 Controlled setup and restricted execution
→ G4 Evidence verification and separate human decision
G5 Application Git delivery: NOT AUTHORIZED
```

### 13.1 Proposed LAB stages

| Prompt ID | Stage / responsibility |
|---|---|
| D02-M07-P01 | Baseline Investigation |
| D02-M07-P02 | Skill Architecture & Planning |
| D02-M07-P03 | Controlled Skill Configuration |
| D02-M07-P04 | Discovery & Invocation Verification; negative cases |
| D02-M07-P05-A | First Skill Execution — Architecture |
| D02-M07-P05-B | Skill Reuse Experiment — Test |
| D02-M07-P06 | Skill Evaluation |
| D02-M07-P07 | Final Integrity & Acceptance |

Seven stages, eight structured prompt blocks. P05-A/B aynı execution stage'ine aittir. P04 actual controlled negative experiments için version-verified human invocation method kullanır. Separate approvals ve fresh session boundaries korunur. Exact prompts ve separate human inputs [PROMPTS.md](PROMPTS.md) içindedir.

### 13.2 Approved design Acceptance Criteria outline

| ID | Acceptance Criterion |
|---|---|
| AC-01 | Approved application baseline and usage permission verified |
| AC-02 | M06 handoff and actual review evidence verified |
| AC-03 | Nine existing M04/M06 configuration files recorded and preserved |
| AC-04 | Effective environment and permission boundaries verified |
| AC-05 | Exact Skill architecture and review scopes approved through G2 |
| AC-06 | Only three approved new Skill files created |
| AC-07 | Valid YAML frontmatter and expected Skill content verified |
| AC-08 | Supporting resource paths and references verified |
| AC-09 | Correct Skill name, project origin and discovery verified |
| AC-10 | Effective read-only execution capabilities verified |
| AC-11 | Ordinary request does not automatically invoke the Skill in the controlled negative case |
| AC-12 | Invalid argument stops execution without reviewer delegation |
| AC-13 | Architecture mode explicitly invoked in an approved session |
| AC-14 | Actual Architecture Reviewer invocation and completed output recorded |
| AC-15 | Architecture run reads only the required Skill resources |
| AC-16 | Test mode explicitly invoked in a separate approved session |
| AC-17 | Actual Test Reviewer invocation and completed output recorded |
| AC-18 | Test run reads the additional test evidence resource |
| AC-19 | Same Skill and supporting resource hashes preserved across both runs |
| AC-20 | Structured review output contract satisfied in both runs |
| AC-21 | Actual source evidence, resource reads and reuse behavior evaluated |
| AC-22 | No unauthorized write, shell, test, network or Git operation |
| AC-23 | Final tracked-file integrity and twelve-file configuration manifest verified |
| AC-24 | Final engineering status, G4 human decision and M08 handoff recorded |

AC wording Step 01 approved design'dan korunmuştur. Exact verification conditions/stage evidence [LAB §6](LAB.md) ve [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) içinde tanımlanmıştır. Optional security/full run mandatory criterion değildir. PASS, FAIL, BLOCKED, N/A actual evidence'a dayanır. Mandatory AC'yi N/A ile atlama.

## 14. Risks, limitations ve recovery

| Risk | Safe handling |
|---|---|
| Stale/unsupported handoff | Stop; actual accepted M06 baseline olmadan execution yok |
| Wrong Skill origin / name collision | Stop; identify actual source, no overwrite |
| YAML metadata not applied | Inspect runtime; exact LAB-owned correction ayrı approval |
| Unintended automatic invocation | Stop; capture actual trace, inspect policy/settings; no broad permission change |
| Invalid argument delegates reviewer | FAIL; preserve evidence, no auto retry |
| Wrong/extra reviewer or resource read | Stop; scope and trace review |
| Missing observation capability | BLOCKED; no invented trace or PASS |
| Reference instruction conflicts | Human approved boundary wins; stop if unresolved |
| Persistent context contamination | New approved session, baseline/permissions re-verification |
| Reviewer partial/cancelled | Preserve partial evidence; separate retry approval |
| Unauthorized mutation or external action | Stop; preserve Git/hash/tool evidence; no destructive cleanup |

Skill instruction quality iterative evaluation gerektirebilir. Revisions exact approved path/content, separate human decision ve re-verification ile yapılır. Mandatory runs arasında same Skill/resource hashes korunur; değişiklik gerekiyorsa comparison cohort artık aynı değildir. Automatic reset/clean/checkout/stash, recursive delete, settings relaxation ve auto correction yok.

## 15. Definition of Done

- [ ] Actual usage approval, selected baseline ve accepted M06 handoff verified.
- [ ] G2 exact three-file Skill plan, resource policy ve reviewer scopes approved.
- [ ] Three Skill files exact content, valid metadata ve correct origin ile verified.
- [ ] Effective session tools ve named reviewer restrictions verified.
- [ ] Ordinary request ve invalid argument negative cases actual evidence ile evaluated.
- [ ] Run A/B separate sessions, actual invocations, selected reviewers ve expected resource reads recorded.
- [ ] Same Skill/reference hashes, structured reports ve source-backed verification confirmed.
- [ ] Initial/final HEAD/branch/index, tracked files, previous nine config files ve new three file hashes/inventory checked.
- [ ] AC-01–AC-24 actual evidence matrix, remaining risks ve separate G4 decision recorded.
- [ ] G5 NOT AUTHORIZED, M08 handoff decision recorded.

READY FOR HUMAN ACCEPTANCE, INCOMPLETE veya BLOCKED actual evidence'a göre belirlenir. G4 pending acceptance değildir. Review result application release readiness değildir.

## 16. M07 → M08 handoff

```text
Verified accepted M06 starting point
+ Nine preserved M04/M06 files
+ Three approved M07 Skill files
+ Actual negative and positive run evidence
+ Final integrity and G4 human acceptance
= Candidate M08 starting point
```

Toplam twelve approved local configuration files intentionally untracked kalır. M08 Hooks & Automated Quality Gates için bu actual manifest ve selected baseline yeniden doğrulanır. M08 architecture ayrı scope ve approval gerektirir. M07 content development, M08 execution authorization değildir.

## 17. Modül özeti

Skill reusable procedure sağlar; Subagent specialized execution gerçekleştirir; Primary Agent actual source evidence'ı değerlendirir; insan scope, risk ve acceptance kararını taşır.

```text
Validate → Invoke → Select resources → Delegate
→ Verify evidence → Compare reuse → Human acceptance
```

## Kaynaklar

- [Claude Code — Extend Claude with skills](https://code.claude.com/docs/en/skills)
- [Agent Skills Specification](https://agentskills.io/specification)
- [Claude Code — Configure permissions](https://code.claude.com/docs/en/permissions)
- [Claude Code — Create custom subagents](https://code.claude.com/docs/en/sub-agents)
- [M06 README](../module-06/README.md)
- [M06 LAB](../module-06/LAB.md)
- [M06 EXPECTED-OUTPUTS](../module-06/EXPECTED-OUTPUTS.md)
- [M04 LAB](../../day-1/module-04/LAB.md)
- [M05 LAB](../../day-1/module-05/LAB.md)
- [Eğitim Standartları](../../TRAINING-STANDARDS.md)

Official capability descriptions 2026-12-10 tarihinde incelenmiştir. Installed CLI behavior, discovery, effective authority, negative invocation cases ve resource reads technical rehearsal ile doğrulanacaktır.

[Ana Sayfa](../../README.md) · [Day 2 — Modül Rehberi](../README.md)

## Geliştirme durumu

| Materyal | Kullanım |
|---|---|
| [LAB.md](LAB.md) | Three exact candidate Skill files, seven stages, four mandatory experiments, 24 AC |
| [PROMPTS.md](PROMPTS.md) | Eight seven-field structured blocks; four separate human inputs |
| [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) | 13 BR, 5 FB, 11 reference scenarios, illustrative reports ve actual evidence templates |
| [PRESENTATION.pptx](PRESENTATION.pptx) | 24 slide, 511 native shapes, 28 pinned source hyperlinks |
| [INSTRUCTOR-GUIDE.md](INSTRUCTOR-GUIDE.md) | 24 slide mapping; 11 mandatory ve 2 optional instructor demos |

| Content verification | Durum |
|---|---|
| Altı modül materyali ve navigation | Tamamlandı |
| BR / FB / reference scenario equivalence | 13 / 5 / 11 |
| Exact AC matrix ve prompt traceability | 24 / 24 |
| Structured prompt fields | 8 block × 7 field |
| Exact Skill file contents / human inputs | 3 / 4 |
| Twelve-file manifest path consistency | 12 / 12 |
| Instructor slide / demo coverage | 24 / 13 |
| PowerPoint package integrity | Doğrulandı; 57 ZIP entries, 24 slide, 511 native shapes, 28 links to 4 pinned sources |
| PowerPoint rendering ve actual hyperlink interaction | Bekliyor |
| Application usage permission ve actual accepted M06 handoff | Bekliyor |
| Effective Skill/reviewer capabilities, N1/N2 ve A/B evidence | Bekliyor |
| Technical rehearsal, G4 human decision ve M08 handoff | Bekliyor |

**Content development: COMPLETE. GitHub integration: COMPLETE. Technical rehearsal: PENDING. Visual acceptance: PENDING. M06 handoff: NOT READY. M08 handoff: NOT READY.** Bu kapanış training repository materyallerine aittir. Actual application Skill creation, invocation, resource reads, reviewer execution, test results veya human acceptance kanıtı değildir. Application source/configuration değiştirilmemiştir. G5 NOT AUTHORIZED.
