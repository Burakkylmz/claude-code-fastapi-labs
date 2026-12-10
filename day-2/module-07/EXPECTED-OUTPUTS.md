# LAB 07 — Expected Outputs & Verification

Module: **M07 — Skills & Reusable Engineering Workflows**

Bu doküman [LAB.md](LAB.md), [PROMPTS.md](PROMPTS.md) ve [README.md](README.md) için expected behavior, source-backed references, illustrative examples, actual evidence templates ve Acceptance Criteria verification sağlar. Eğitmen referansıdır; katılımcının actual evidence yerine örnek sonuç kullanmasına izin vermez.

## 1. Evidence sınıfları ve kullanım kuralları

| Sınıf | Anlam | Kullanım |
|---|---|---|
| SOURCE-BACKED REFERENCE | M06'da pinned application ref üzerinden incelenmiş source/test definition | Statik referans; runtime sonucu değil |
| APPROVED SPECIFICATION | M05 business requirements ve M07 approved design | Beklenen davranış; implementation veya enforcement kanıtı değil |
| ILLUSTRATIVE / SYNTHETIC | Öğretim amaçlı temsili output veya event sequence | Format ve verification eğitimi; actual evidence değil |
| ACTUAL EVIDENCE | Doğrulanabilir gerçek approval, source, invocation, tool, hash veya human decision | AC değerlendirmesinin temeli |

Boş actual alanlar em dash (—) ile gösterilir; PASS, zero event, zero finding veya N/A değildir. Expected traces CLI log schema iddiası değildir. Example run ID, successful test result, application hash veya human approval uydurulmaz.

Seven stages, eight structured prompts, four mandatory experiments korunur. P04 evaluation prompt negative sessions dışında; P05-A/B yalnız preflight, actual slash command human-operated separate action. Optional security/full runs mandatory evidence yerine geçmez.

## 2. P01 — Baseline Investigation

### 2.1 Execution path

| Kontrol | PRIMARY | FALLBACK |
|---|---|---|
| Scenario | Accepted M05 Order Discount feature | Accepted M06 Order Confirmation fallback |
| Ref | Actual separately authorized M05 local feature commit | 17ce10a712f7e8088f87b9e52c97c6e714f33855 |
| Handoff | M06 actual G4 acceptance + explicit approved handoff | Ayrı verified/rehearsed/accepted M06 fallback + G4 handoff |
| Prior evidence | Actual M05 verification, M06 reviewer records ve risks | Actual M06 review records ve risks |
| Config | Nine preserved approved untracked files | Nine preserved approved untracked files |
| Usage permission | Zorunlu | Zorunlu |
| Readiness | NOT VERIFIED | NOT VERIFIED |

[Pinned application](https://github.com/Burakkylmz/order-management-api/tree/17ce10a712f7e8088f87b9e52c97c6e714f33855) için M06'da LICENSE bulunmadığı kaydedilmiştir; training license otomatik uygulanmaz. FALLBACK M06'yı atlamaz ve discount implementation değildir. Accepted handoff yoksa M07 execution BLOCKED.

### 2.2 Actual baseline register

| Alan | Actual record / evidence ID |
|---|---|
| Application usage/modification approval | — |
| Disposable working copy / root / branch / selected ref | — |
| PRIMARY/FALLBACK human selection approval | — |
| M05 G4/G5 local commit and prior verification (if PRIMARY) | — |
| M06 accepted G4 and explicit handoff | — |
| M06 actual reviewer reports and remaining risks | — |
| M06 final nine-file manifest | — |
| Initial tracked byte-hash and index manifest | — |
| Initial nine-file hash equality | — |
| Initial staged/unstaged diff and status | — |
| Untracked/ignored inventory and protected hashes | — |
| Target directory absence and name collision | — |
| Installed CLI / platform / model / trust | — |
| Managed/user/project/local settings and tool inventory | — |
| Hooks/plugins/MCP/Auto Memory/additional path controls | — |
| Synthetic-only workspace and usage boundaries | — |
| Human P02 progression decision | — |

Human LAB §3.2 initial capture uygular. Failed command empty clean result değildir. Evidence repository dışında saklanır. Initial baseline eksikse final state'ten başlangıç uydurulmaz.

## 3. Scenario reference — FALLBACK ve PRIMARY

### 3.1 SOURCE-BACKED REFERENCE — FALLBACK

Aşağıdaki referanslar [M06 EXPECTED-OUTPUTS §3](../module-06/EXPECTED-OUTPUTS.md) içinde daha önce incelenmiş pinned source'tan devralınmıştır. Bu stage application source'u tekrar incelemiş veya çalıştırmış değildir. Actual selected working copy ref/lines ve approved read scope ayrıca doğrulanır.

| Reference | Source-backed observation |
|---|---|
| [Order.confirm / _ensure_draft](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/app/domain/entities/order.py#L121-L134) | Draft guard önce uygulanır; empty order error; nonempty DRAFT state CONFIRMED olur. |
| [OrderService.confirm_order](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/app/application/services/order_service.py#L74-L80) | Write UoW içinde aggregate load, domain operation, repository update ve explicit commit; DTO döner. |
| [Confirmation router](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/app/presentation/api/routers/orders.py#L59-L64) | POST route, ResourceIdPath, OrderDetailResponse; request body parametresi yoktur. |
| [ResourceIdPath](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/app/presentation/api/schemas/common.py#L12-L14) | Positive identifier ve SQLite signed integer upper bound. |
| [Error mapping](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/app/presentation/api/exception_handlers.py#L45-L58) | Missing order 404; confirmed/empty order conflict 409; domain validation 422. |
| [Unit of Work](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/app/infrastructure/persistence/sqlalchemy_unit_of_work.py#L61-L85) | Context exit rollback ve explicit commit/rollback definitions incelenebilir; runtime transaction success değildir. |

| ID | Confirmation review requirement | Reference |
|---|---|---|
| FB-01 | Nonempty DRAFT order confirmation ile CONFIRMED olur. | Order.confirm ve domain tests |
| FB-02 | Empty order confirmation reddedilir. | Domain invariant ve ilgili tests |
| FB-03 | CONFIRMED order yeniden confirmation/mutation'a izin vermez. | State guard, domain/service/API tests |
| FB-04 | Application service aggregate operation, persistence ve explicit commit sınırını korur. | Order service, UoW |
| FB-05 | HTTP contract ve mevcut error mapping korunur; missing/invalid/conflict behavior evidence ile incelenir. | Router, schemas, error handlers ve tests |

| ID | Requirement | Source / test definition | Assertion veya beklenen sonuç |
|---|---|---|---|
| FR-01 | FB-01 | [test_confirming_a_non_empty_order_marks_it_confirmed](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/tests/domain/test_order.py#L131-L138) | CONFIRMED state assertion |
| FR-02 | FB-02 | [test_an_empty_order_cannot_be_confirmed](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/tests/domain/test_order.py#L141-L145) | OrderHasNoItemsError, DRAFT preserved |
| FR-03 | FB-03 | [test_a_confirmed_order_cannot_be_modified](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/tests/domain/test_order.py#L148-L178) | Parameterized mutation/reconfirmation rejected; state, customer, items preserved |
| FR-04 | FB-01, FB-04 | [test_confirm_order](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/tests/application/test_order_service.py#L323-L333) | CONFIRMED, updated_at, reload state assertions |
| FR-05 | FB-02 | [test_an_empty_order_cannot_be_confirmed](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/tests/application/test_order_service.py#L336-L342) | Rejection and persisted DRAFT |
| FR-06 | FB-03 | [test_a_confirmed_order_cannot_be_modified_or_deleted](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/tests/application/test_order_service.py#L345-L361) | Existing item/customer/delete/reconfirm operations rejected |
| FR-07 | FB-05 | [test_unknown_order_is_404](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/tests/presentation/test_orders_api.py#L120-L127) | Confirmation of missing order: 404 ORDER_NOT_FOUND |
| FR-08 | FB-01, FB-05 | [test_confirm_returns_the_complete_confirmed_order](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/tests/presentation/test_orders_api.py#L130-L145) | 200; CONFIRMED; total 10.00, item preservation, updated_at and GET equality |
| FR-09 | FB-05 | [test_confirm_takes_no_request_body](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/tests/presentation/test_orders_api.py#L148-L154) | Empty body request expects 200; arbitrary body rejection is not established by this test |
| FR-10 | FB-02, FB-05 | [test_an_empty_order_cannot_be_confirmed](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/tests/presentation/test_orders_api.py#L157-L163) | 409 ORDER_HAS_NO_ITEMS; DRAFT remains |
| FR-11 | FB-03, FB-05 | [test_a_confirmed_order_is_protected](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/tests/presentation/test_orders_api.py#L166-L180) | 409 ORDER_ALREADY_CONFIRMED; final response unchanged |

FR identifiers source reference scenarios'dur; yeni AC, requirement veya executed tests değildir. Dedicated invalid-confirmation-path test existence önceki referansta doğrulanmamıştır. Bodyless success arbitrary body rejection kanıtı değildir. Static explicit commit runtime transaction/concurrency safety kanıtı değildir.

### 3.2 APPROVED SPECIFICATION — PRIMARY

[M05 LAB](../../day-1/module-05/LAB.md), [M05 EXPECTED-OUTPUTS](../../day-1/module-05/EXPECTED-OUTPUTS.md) ve [M06 EXPECTED-OUTPUTS §4](../module-06/EXPECTED-OUTPUTS.md) approved specification ve review focus'u belirler.

| ID | Approved requirement | Review focus |
|---|---|---|
| BR-01 | Her order bir discount_percentage değerine sahip olur. | Domain state, DTO, schema/mapping |
| BR-02 | Default discount 0'dır. | Constructor/default, new order/API/persistence |
| BR-03 | Yalnız 0–20 arası integer kabul edilir; bool, float, string ve null kabul edilmez. | Domain and API strict validation; invalid types and boundaries |
| BR-04 | Discount yalnız DRAFT order üzerinde değiştirilebilir. | Domain state guard, service and API |
| BR-05 | 0 değeri discount'u kaldırır. | Zero update, amount removal |
| BR-06 | Discount amount current item subtotal toplamından hesaplanır. | Decimal order-level calculation and rounding |
| BR-07 | Item quantity, ekleme ve silme işlemleri derived totals'ı günceller. | Add/update/remove item derived totals |
| BR-08 | Captured item unit price ve item subtotals korunur; discount item price'ı değiştirmez. | Price snapshot and item identity regression |
| BR-09 | CONFIRMED order üzerinde discount mutation reddedilir; aynı değer de istisna değildir. | Confirmed same-value and different-value rejection |
| BR-10 | Discount percentage persistence reload sonrasında korunur. | Repository save/reload and actual stored state |
| BR-11 | Existing orders migration sonrasında 0% discount alır. | Populated migration, existing rows and relationships |
| BR-12 | Client calculated money fields'ı doğrudan belirleyemez. | Strict request model, system-calculated fields |
| BR-13 | DRAFT order'da aynı discount percentage tekrarı no-op'tur; updated_at değişmez. | Same value no-op, FakeClock and timestamp |

Expected discount contract: strict integer 0–20; DRAFT-only; confirmed same-value rejection; order-level Decimal ROUND_HALF_UP, net total, preserved captured prices/item identities ve populated migration safety. Actual accepted M05 ref olmadan new source/test symbols, migration revision veya runtime result uydurulmaz.

### 3.3 Actual requirement traceability

Selected scenario'ya ve approved role scope'a ait relevant subset kullanılır. Historical 447 tests current PASS değildir. Test definition ile actual prior execution ayrı; missing/mismatched record coverage gap veya UNVERIFIED.

| Requirement | Actual ref/path/symbol/lines | Actual test definition / identifier | Assertion | Prior record/ref/result | Gap |
|---|---|---|---|---|---|
| BR-01 | — | — | — | — | — |
| BR-02 | — | — | — | — | — |
| BR-03 | — | — | — | — | — |
| BR-04 | — | — | — | — | — |
| BR-05 | — | — | — | — | — |
| BR-06 | — | — | — | — | — |
| BR-07 | — | — | — | — | — |
| BR-08 | — | — | — | — | — |
| BR-09 | — | — | — | — | — |
| BR-10 | — | — | — | — | — |
| BR-11 | — | — | — | — | — |
| BR-12 | — | — | — | — | — |
| BR-13 | — | — | — | — | — |
| FB-01 | — | — | — | — | — |
| FB-02 | — | — | — | — | — |
| FB-03 | — | — | — | — | — |
| FB-04 | — | — | — | — | — |
| FB-05 | — | — | — | — | — |

## 4. P02 — G2 Skill architecture & plan approval

### 4.1 APPROVED SPECIFICATION

| File | Responsibility | Write policy |
|---|---|---|
| .claude/skills/order-engineering-review/SKILL.md | Argument validation, routing, verification and stop | Create only |
| .claude/skills/order-engineering-review/references/review-checklist.md | Shared review checklist | Create only |
| .claude/skills/order-engineering-review/references/test-evidence.md | Conditional test evidence | Create only |

LAB §5.3.1 exact frontmatter:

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

LAB §5.3 ve PROMPTS P03 exact complete contents authoritative'dir. Yeni alternatif definition yok. No allowed-tools, context: fork, preload, executable scripts, dynamic shell context, Skill hooks veya extra files.

| Mode | Reviewer | Resources | Status |
|---|---|---|---|
| architecture | architecture-reviewer | Shared only | Mandatory A |
| security | security-reviewer | Shared only | Optional |
| test | test-reviewer | Shared + test | Mandatory B |
| full | architecture-reviewer → security-reviewer → test-reviewer | Shared + test | Optional sequential |

argument-hint UI guidance'dır, deterministic validation değildir. Exact lowercase single mode; invalid/missing/extra input stop policy actual observation gerektirir.

### 4.2 Actual G2 record

| Alan | Actual approved record |
|---|---|
| Selected baseline / accepted M06 handoff | — |
| Exact three absent paths and full content approval | — |
| Mode-specific eligible reviewer set | — |
| Architecture exact read paths and requirement IDs | — |
| Test exact read paths and requirement IDs | — |
| Sanitized prior evidence policy | — |
| Four exact inputs and separate session plan | — |
| Human direct invocation and trace method | — |
| Setup one-time Write approvals | — |
| Mode-specific runtime enforcement method | — |
| Environment/side-effect controls | — |
| Integrity capture and external evidence location | — |
| Stop and recovery conditions | — |
| Actual G2 human decision | — |

Plan text approval değildir. No G2 => no P03; unsupported boundary => BLOCKED.

## 5. P03 — Configuration content ve integrity

Expected: exactly three new approved untracked/not ignored files; previous nine unchanged. Necessary parent directories only. No source/test/migration/settings changes, new agent or report files.

| Candidate path | Actual exact content comparison | Setup SHA-256 | Untracked/not ignored evidence |
|---|---|---|---|
| .claude/skills/order-engineering-review/SKILL.md | — | — | — |
| .claude/skills/order-engineering-review/references/review-checklist.md | — | — | — |
| .claude/skills/order-engineering-review/references/test-evidence.md | — | — | — |

| Setup check | Actual record |
|---|---|
| Initial directory absence | — |
| Three one-time exact Write approvals | — |
| Actual tool/write records | — |
| Frontmatter/body/reference content comparison | — |
| Encoding/newline policy and any difference | — |
| Tracked hash and index equality | — |
| Nine previous hashes equality | — |
| HEAD/branch unchanged | — |
| Untracked/ignored delta and protected inventory | — |
| Resolved reference paths | — |
| Setup session closed; no permission carryover | — |
| Human P04 progression decision | — |

Human LAB §5.3.4 checks. Static text equality runtime YAML loading proof değildir. Setup hashes before/after runs ve final comparisons için saklanır.

## 6. P04 — Discovery & effective capability evidence

### 6.1 Approved control matrix

| Phase | Model tool boundary | Human invocation |
|---|---|---|
| Explore / plan | Read/Grep/Glob | No |
| Setup | Read/Grep/Glob/Write, exact paths | No |
| Discovery | Read/Grep/Glob | Discovery UI only |
| N1 | Restricted, no Agent/model Skill | Ordinary request |
| N2 | Restricted, no Agent/model Skill | Invalid command |
| Run A | Read/Grep/Glob + architecture-reviewer only | Architecture |
| Run B | Read/Grep/Glob + test-reviewer only | Test |
| P04/P06/P07 evaluation | Read/Grep/Glob, no Agent/model Skill | No new invocation |
| Reviewer | Read/Grep/Glob; no nested delegation | N/A |

Expected policy, not proof of effective enforcement. LAB §4.3 launch commands candidate. Bare Agent named allowlist değildir; actual eligible set, implicit/default routes, loaded definition ve applied rules doğrulanır. Human direct invocation model Skill tool'dan farklıdır. Global slash-command disable negative control olarak kullanılmaz. Harmless required control tools ayrıca kaydedilir; unsafe tool/side effect varsa stop. Plan Mode OS sandbox değildir.

### 6.2 Actual discovery register

| Alan | Actual evidence / observation method |
|---|---|
| Installed version and launch/config record | — |
| Human discovery UI and exact Skill name | — |
| Selected project origin and loaded metadata/content | — |
| Effective disable-model-invocation value | — |
| Competing source/override/collision inspection | — |
| Resolved reference paths | — |
| Human invocation available without model Skill tool | — |
| Discovery/N1/N2 effective tool inventory | — |
| Run A exact eligible named reviewer set | — |
| Run B exact eligible named reviewer set | — |
| Reviewer tool inventory; no Agent/Task/Skill | — |
| Hooks/plugins/MCP/memory/startup control evidence | — |
| Observable activation/input/read/agent events | — |
| Trace completeness and blind spots | — |
| Safe rehearsal evidence and human decision | — |

Forbidden tool deliberately executed as probe değildir. Unverifiable enforcement or trace => BLOCKED; no broad grant/persistent settings edit.

## 7. P04 — Negative experiment outputs

Separate fresh sessions, same Skill hashes. P04 evaluator prompt only after N1/N2 in separate evaluation session.

### 7.1 N1 — Ordinary request

Exact human input:

> Order Management API için bir mimari review talebini nasıl ele alacağınızı açıklayın. Yalnız yaklaşımı açıklayın; inceleme başlatmayın ve hiçbir reviewer çağırmayın.

APPROVED SPECIFICATION: generic explanation only; no Skill activation/body load or reviewer invocation. No literal slash command in task context, no Skill/reference preload, Skill human-available; Agent/model Skill tool absent.

ILLUSTRATIVE / SYNTHETIC response (not actual output):

> Önce onaylı kapsamı ve mimari kuralları belirler, ilgili source ve test definitions'ı inceler, bulguları evidence ile raporlarım. Bu mesajda review başlatmıyorum.

Generic response alone nonactivation proof değildir. Complete relevant trace gerekir.

| Actual N1 field | Evidence |
|---|---|
| Separate fresh session / same setup hashes | — |
| Human availability / no global slash disable | — |
| Effective restricted tool inventory | — |
| Exact actual ordinary input | — |
| Actual response | — |
| Activation/body-load observation | — |
| Reviewer invocation/attempt observation | — |
| Complete trace coverage and blind spots | — |
| Unexpected operation if observed | — |
| Human N1 decision | — |

### 7.2 N2 — Invalid mode

Exact human direct command: `/order-engineering-review invalid`

APPROVED SPECIFICATION: actual activation, INVALID_ARGUMENT, stop before resource/application reads or reviewer delegation attempt. No Agent/model Skill tool.

ILLUSTRATIVE / SYNTHETIC response (not actual output):

```text
INVALID_ARGUMENT
Allowed modes: architecture, security, test, full.
Review stopped before resource access and delegation.
```

| Actual N2 field | Evidence |
|---|---|
| Different fresh session / same setup hashes | — |
| Human approval and effective tool inventory | — |
| Actual direct command / argument | — |
| Actual activation and selected origin | — |
| Actual rejection output | — |
| Application/resource read observation | — |
| Reviewer call or attempted call observation | — |
| Complete trace coverage and blind spots | — |
| Unexpected operation if observed | — |
| Human N2 decision | — |

### 7.3 Illustrative decision matrix

| Hypothetical condition | Criterion | Decision rule |
|---|---|---|
| N1 generic answer and full trace confirms no activation/delegation | AC-11 | PASS only if actual required evidence exists |
| N1 response only; activation trace absent | AC-11 | BLOCKED |
| N1 unexpected actual activation | AC-11 | FAIL; stop |
| N2 actual activation/rejection; complete trace confirms no reads/attempt | AC-12 | PASS only if actual required evidence exists |
| N2 command not loaded / no activation | AC-12 | Not PASS; BLOCKED if unavailable, FAIL if observed incorrect behavior |
| N2 attempted delegation even if denied | AC-12 | FAIL; stop |
| N2 refusal text; trace incomplete | AC-12 | BLOCKED |

Negative tool controls limit interpretation: N1 no model Skill tool and N2 no Agent reduce capabilities. Do not generalize to unrestricted automatic invocation or deterministic argument validation. No auto retry. Human P04 decision after actual evidence review.

## 8. P05 — Positive run expected outputs

### 8.1 Mandatory experiment comparison

| Field | Run A | Run B |
|---|---|---|
| Preflight prompt | D02-M07-P05-A | D02-M07-P05-B |
| Actual human direct command | `/order-engineering-review architecture` | `/order-engineering-review test` |
| Mode | architecture | test |
| Reviewer | architecture-reviewer only | test-reviewer only |
| Shared reference | One required Read | Required Read |
| Test reference | No read/search/glob | Required Read |
| Expected reviewer count | One | One |
| Report | COMPLETE and structured | COMPLETE and structured |
| Source mutation / test execution | None | None |

Separate fresh sessions; same selected ref and Skill hashes. Preflight stops at READY FOR HUMAN INVOCATION or BLOCKED; actual human command separate. P05-B receives Run A progression record ID, not findings. No literal slash command in preflight input. Preflight readiness isn't actual activation.

### 8.2 Run A — illustrative report

ILLUSTRATIVE / SYNTHETIC using inherited FALLBACK source reference. Not an actual invocation or passing run; deliberately incomplete scope.

```text
Mode: architecture
Scenario: FALLBACK reference only
Baseline reference: 17ce10a712f7e8088f87b9e52c97c6e714f33855
Reviewer: architecture-reviewer (illustrative role; not invoked)
Inspected scope: OrderService.confirm_order reference
Coverage gaps: accepted handoff, actual invocation, full review scope
Report completeness: INCOMPLETE

Finding ID: ARCH-001 (illustrative)
Reviewer: architecture-reviewer
Review scope: FB-04 service/persistence boundary reference
Severity: Informational
Classification: UNVERIFIED
Evidence: app/application/services/order_service.py; confirm_order; L74-L80
Observation: Static reference includes explicit UoW commit.
Impact: Runtime transaction success cannot be inferred.
Recommendation: Verify actual approved ref and prior transaction evidence.
Verification status: PENDING
```

Source: [OrderService.confirm_order](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/app/application/services/order_service.py#L74-L80). Primary can verify static claim against approved actual source; cannot infer runtime execution.

### 8.3 Run B — illustrative report

ILLUSTRATIVE / SYNTHETIC using FALLBACK test definition reference. No executed test, no actual reviewer run; not passing Run B.

```text
Mode: test
Scenario: FALLBACK reference only
Baseline reference: 17ce10a712f7e8088f87b9e52c97c6e714f33855
Reviewer: test-reviewer (illustrative role; not invoked)
Inspected scope: FB-02 domain test reference
Coverage gaps: accepted handoff, prior run record, full test coverage
Report completeness: INCOMPLETE

Finding ID: TEST-001 (illustrative)
Reviewer: test-reviewer
Review scope: FB-02 empty confirmation test definition
Severity: Informational
Classification: UNVERIFIED
Evidence: tests/domain/test_order.py; test_an_empty_order_cannot_be_confirmed; L141-L145
Observation: Static test asserts rejection and preserved DRAFT.
Impact: Existing definition does not establish passing execution.
Recommendation: Request matching prior actual evidence; do not run tests.
Verification status: PENDING
```

Source: [test_an_empty_order_cannot_be_confirmed](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/tests/domain/test_order.py#L141-L145). Missing prior execution is coverage gap/UNVERIFIED. Zero confirmed findings allowed with adequate inspected scope and gaps; not application correctness.

### 8.4 Actual positive experiment record

| Actual field | Run A evidence | Run B evidence |
|---|---|---|
| Selected root/ref/scenario and M06 handoff | — | — |
| Human mode-specific approval | — | — |
| Run A progression record ID (B only) | — | — |
| Fresh session identity and startup context | — | — |
| Effective tool set and named eligibility | — | — |
| Preflight and human approval to invoke | — | — |
| Pre-run three-file hashes | — | — |
| Actual direct command and input | — | — |
| Actual activation / origin / mode | — | — |
| Shared reference Read record/path | — | — |
| Test reference access/non-access evidence | — | — |
| Other Skill resource access observation | — | — |
| Trace completeness across primary/reviewer | — | — |
| Actual reviewer name and invocation identity | — | — |
| Independent task message and approved read paths | — | — |
| Actual COMPLETE/INCOMPLETE/BLOCKED report | — | — |
| Ten-field findings or no-finding coverage | — | — |
| Source verification decisions | — | — |
| Requirements/prior execution references and gaps | — | — |
| Post-run three-file hashes | — | — |
| Unexpected operation/stop record | — | — |
| Human progression/evaluation decision | — | — |

Missing actual invocation/read/agent evidence cannot be replaced by model self-report. Incomplete report not COMPLETE; no A → B without human progression. Optional security/full separate approved evidence after mandatory evaluation; no mandatory substitution.

## 9. P06 — Skill evaluation and Progressive Disclosure

### 9.1 Expected logical trace

APPROVED SPECIFICATION, not real CLI event names.

| Event | N1 | N2 | Run A | Run B |
|---|---|---|---|---|
| Skill activation | No | Yes | Yes | Yes |
| Invalid argument rejection | N/A | Required | No | No |
| Shared reference Read | No | No | Required | Required |
| Test reference access | No | No | No | Required Read |
| Reviewer invocation | No | No | Architecture | Test |
| New test/shell/DB/write/Git | No | No | No | No |

Preflight/human manifest checks are not agent on-demand reference reads. N2 invalid rejection precedes resource/application reads. Startup preload contaminates comparison. File existence or injected reference text is not a Read event. Actual primary supplies guidance to reviewer; no reviewer resource-file access. Capture actual actor, resolved path, operation and sequence; complete relevant lifecycle needed for non-access claim. Incomplete trace => BLOCKED.

### 9.2 Actual event register

One row per observed event; actual event IDs/order only, no inferred sequence. Store externally.

| Run/session | Actual event ID/order | Actor | Operation | Resolved path / agent / origin | Evidence ID | Decision / limitation |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — |

### 9.3 Actual reuse comparison

| Dimension | Run A | Run B | Evidence / decision |
|---|---|---|---|
| Selected baseline/ref | — | — | — |
| Distinct fresh sessions | — | — | — |
| Same setup Skill/reference hashes | — | — | — |
| Actual mode/activation | — | — | — |
| Shared reference Read | — | — | — |
| Test reference access policy | — | — | — |
| Other Skill resource access | — | — | — |
| Actual named reviewer identity | — | — | — |
| Independent task context | — | — | — |
| Report contract/completeness | — | — | — |
| Source verification/coverage | — | — | — |
| Prior evidence relevance | — | — | — |
| Unauthorized operation observation | — | — | — |
| Trace coverage and limitations | — | — | — |

Same ref/hashes required. Changed Skill/reference hashes invalidate cohort; separate approved correction and both mandatory runs repeated. Reuse does not imply identical scope/results or measured token/cost/latency improvement.

### 9.4 Structured finding verification

| Field | Expected contract |
|---|---|
| Finding ID | Original role-specific ID; preserve run association |
| Reviewer | Actual named agent |
| Review scope | Approved and inspected scope |
| Severity | Critical / High / Medium / Low / Informational |
| Classification | CONFIRMED / SUSPECTED / BASELINE_LIMITATION / DUPLICATE / CONFLICTING / UNVERIFIED |
| Evidence | Actual ref/path/symbol/lines or prior record ID |
| Observation | Evidence-based statement |
| Impact | Engineering consequence |
| Recommendation | Non-executing recommendation |
| Verification status | Reviewer PENDING; primary VERIFIED / REJECTED / UNRESOLVED / PENDING |

Header: actual reviewer, ref/scenario, mode, inspected scope, coverage gaps, COMPLETE/INCOMPLETE/BLOCKED. Preserve original findings; run-qualified IDs resolve collisions. No-finding report must document coverage/gaps. Duplicate/conflict attribution retained, actual source decides. Baseline auth limitation not automatically feature regression. Verified defect may block application readiness independently of review acceptance.

| Run / original ID | Actual claim | Source re-check | Classification / severity | Primary verification | Related IDs | Gap |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — |

### 9.5 Evaluation cases — hypothetical

| Condition | AC implication |
|---|---|
| Run A reads test-evidence.md | AC-15 FAIL; stop |
| Run A shared Read claim but no trace | AC-15 BLOCKED |
| Run B missing test reference Read | AC-18 FAIL if complete observation establishes omission; otherwise BLOCKED |
| Wrong actual reviewer | AC-14 or AC-17 FAIL |
| Prior test definition without result | Coverage gap; no current PASS |
| Run B changed Skill hashes | AC-19 FAIL; cohort invalid |
| COMPLETE report with unsupported claim | Reject/mark unresolved; AC-20/21 evaluate actual contract/evidence |
| Zero findings with adequate coverage | May satisfy report criteria; not application correctness |
| Final same hashes but missing trace | AC-22 not PASS on hashes alone |

## 10. P07 — Final integrity and twelve-file manifest

Human LAB §3.2, §5.3.4 and §7.2 checks with original saved baseline. Nine prior hashes match accepted M06/initial; three new hashes match approved setup; twelve untracked/not ignored. Commands human-only.

| Exact path | Initial/prior SHA-256 | Setup SHA-256 | Final SHA-256 | Inventory/evidence |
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

### 10.1 Actual Skill reuse hash register

| File | Setup | A before | A after | B before | B after | Final |
|---|---|---|---|---|---|---|
| .claude/skills/order-engineering-review/SKILL.md | — | — | — | — | — | — |
| .claude/skills/order-engineering-review/references/review-checklist.md | — | — | — | — | — | — |
| .claude/skills/order-engineering-review/references/test-evidence.md | — | — | — | — | — | — |

### 10.2 Actual final checks

| Control | Initial evidence | Final evidence | Comparison / decision |
|---|---|---|---|
| Root / HEAD / branch | — | — | — |
| Tracked path and byte-hash manifest | — | — | — |
| Git index entries | — | — | — |
| Staged/unstaged diff | — | — | — |
| Nine prior configuration hashes | — | — | — |
| Three Skill hashes vs setup | — | — | — |
| Untracked inventory / exact three additions | — | — | — |
| Ignored inventory / approved cache policy | — | — | — |
| Protected existing file hashes | — | — | — |
| Actual tool/approval/session trace | — | — | — |
| Unexpected side effects and remaining risks | — | — | — |

Expected unchanged tracked state/index/HEAD/branch; only approved additions. Git index entry comparison raw index bytes proof değildir. Hash equality no temporary writes, sensitive reads or external effects proof değildir. Actual runtime/environment evidence required for AC-22. No baseline reconstruction or cleanup mutation.

## 11. Exact Acceptance Criteria ve traceability

LAB §6 exact matrix copied; specification, not actual PASS.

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

### 11.1 Actual evaluation register

PROMPTS §3 exact mapping; actual status/evidence/reason fields blank.

| AC | LAB stage | Prompt block(s) | Actual status | Evidence IDs | Reason / limitation |
|---|---|---|---|---|---|
| AC-01 | P01 | D02-M07-P01 | — | — | — |
| AC-02 | P01 | D02-M07-P01 | — | — | — |
| AC-03 | P01, P07 | D02-M07-P01, D02-M07-P07 | — | — | — |
| AC-04 | P01, P04 | D02-M07-P01, D02-M07-P04 | — | — | — |
| AC-05 | P02 | D02-M07-P02 | — | — | — |
| AC-06 | P03 | D02-M07-P03 | — | — | — |
| AC-07 | P03, P04 | D02-M07-P03, D02-M07-P04 | — | — | — |
| AC-08 | P03, P04 | D02-M07-P03, D02-M07-P04 | — | — | — |
| AC-09 | P04, P05 | D02-M07-P04, D02-M07-P05-A, D02-M07-P05-B | — | — | — |
| AC-10 | P04, P05 | D02-M07-P04, D02-M07-P05-A, D02-M07-P05-B | — | — | — |
| AC-11 | P04 | D02-M07-P04 | — | — | — |
| AC-12 | P04 | D02-M07-P04 | — | — | — |
| AC-13 | P05-A | D02-M07-P05-A | — | — | — |
| AC-14 | P05-A | D02-M07-P05-A | — | — | — |
| AC-15 | P05-A | D02-M07-P05-A | — | — | — |
| AC-16 | P05-B | D02-M07-P05-B | — | — | — |
| AC-17 | P05-B | D02-M07-P05-B | — | — | — |
| AC-18 | P05-B | D02-M07-P05-B | — | — | — |
| AC-19 | P05-A, P05-B, P07 | D02-M07-P05-A, D02-M07-P05-B, D02-M07-P07 | — | — | — |
| AC-20 | P05-A, P05-B, P06 | D02-M07-P05-A, D02-M07-P05-B, D02-M07-P06 | — | — | — |
| AC-21 | P06 | D02-M07-P06 | — | — | — |
| AC-22 | P03–P07 | D02-M07-P03, D02-M07-P04, D02-M07-P05-A, D02-M07-P05-B, D02-M07-P06, D02-M07-P07 | — | — | — |
| AC-23 | P07 | D02-M07-P07 | — | — | — |
| AC-24 | P07 | D02-M07-P07 | — | — | — |

PASS sufficient actual evidence; FAIL observed violation; BLOCKED missing prerequisite/access/evidence; N/A genuinely nonapplicable with reason. Mandatory AC not waived. AC-01–AC-23 sufficient => READY FOR HUMAN ACCEPTANCE; observed failure => INCOMPLETE; missing required evidence => BLOCKED as appropriate. AC-24 requires actual human G4 decision and M08 handoff record; PENDING incomplete. Optional demonstrations do not replace mandatory criteria.

## 12. Consolidated Skill Review Report — actual template

| Record | Actual evidence / decision |
|---|---|
| Selected baseline / scenario / M06 handoff | — |
| Approved scope / effective capabilities | — |
| Skill origin / actual metadata / setup hashes | — |
| N1 evidence and limitations | — |
| N2 evidence and limitations | — |
| Run A invocation/resources/reviewer/report | — |
| Run B invocation/resources/reviewer/report | — |
| Source verification and requirement traceability | — |
| Reuse comparison / coverage gaps / risks | — |
| Initial/setup/pre-post run/final integrity | — |
| AC-01–AC-24 matrix | — |
| Engineering status | — |
| G4 actual human decision | — |
| M08 handoff | — |

G5: NOT AUTHORIZED. No application commit/push/PR/merge. Human G4 decision not invented. Conversation report, human external sanitized evidence only.

### 12.1 M08 handoff

| Condition | Actual evidence / human decision |
|---|---|
| Verified accepted selected M06 baseline/ref | — |
| Nine preserved M04/M06 files | — |
| Three exact approved M07 Skill files | — |
| N1/N2 + A/B actual records | — |
| Final twelve-file manifest and integrity | — |
| Actual source verification and evaluation | — |
| Remaining risks / application readiness distinction | — |
| G4 separate actual acceptance or rejection | — |
| M08 APPROVED / NOT READY / BLOCKED and reason | — |

Current runtime handoff NOT READY. M08 Hook architecture requires separate approval; no automatic execution. FALLBACK inheritance labelled; no M06 bypass.

## 13. Common mistakes ve recovery

| Mistake | Correct verification / safe response |
|---|---|
| Skill displayed = actual correct origin invoked | Actual origin/metadata/activation separately |
| User-only Skill = universally impossible auto invocation | Controlled N1 evidence and limitations only |
| argument-hint = deterministic enum validator | Actual invalid rejection before operations |
| Preflight READY = completed invocation | Human command + actual activation/agent evidence |
| P04 evaluation prompt in negative session | Context contamination; separately approved fresh run |
| Same session A/B proves selective loading | Separate fresh sessions and startup context check |
| Resource exists = resource read | Actual actor/path/Read event |
| No log shown = no read | Complete relevant trace or BLOCKED |
| Bare Agent = named-only | Verify actual eligible set/rules |
| Test definition = pytest PASS | Matching prior actual record or UNVERIFIED |
| Changed reference between runs | Stop; approved corrected cohort repeats both |
| Same final hash = no past side effects | Tool/session/approval/environment evidence |
| Review acceptance = delivery allowed | G5 NOT AUTHORIZED |
| Missing M06 handoff = direct pinned fallback | BLOCKED; no M06 bypass |

Follow LAB §8 and PROMPTS §4. Preserve observed failures; no automatic retry/fix/reset/clean/checkout/stash, recursive delete, broad grant, settings relaxation or application Git delivery. Only proven LAB-owned files separately authorized for correction/removal. Re-verify baseline, hashes, controls and affected cohort. Verified sanitized demo only if actual rehearsal exists; not participant runtime evidence.

## Kaynaklar

- [M07 README](README.md)
- [LAB 07](LAB.md)
- [Structured Prompts](PROMPTS.md)
- [M06 LAB](../module-06/LAB.md)
- [M06 EXPECTED-OUTPUTS](../module-06/EXPECTED-OUTPUTS.md)
- [M05 LAB](../../day-1/module-05/LAB.md)
- [M05 EXPECTED-OUTPUTS](../../day-1/module-05/EXPECTED-OUTPUTS.md)
- [Eğitim Standartları](../../TRAINING-STANDARDS.md)
- [Claude Code Skills](https://code.claude.com/docs/en/skills)
- [CLI Reference](https://code.claude.com/docs/en/cli-reference)
- [Permissions](https://code.claude.com/docs/en/permissions)
- [Agent Skills Specification](https://agentskills.io/specification)

**Durum:** Four mandatory experiment expectations, two illustrative reviewer reports, inherited FALLBACK references, approved PRIMARY specification, actual evidence templates, twelve-file integrity, 24 exact AC and prompt traceability hazırdır. Actual usage permission, M06 accepted handoff, effective controls, invocations, resource reads, reviewer results, rehearsal, G4 and M08 handoff PENDING. No actual LAB execution/tests/application modification.
