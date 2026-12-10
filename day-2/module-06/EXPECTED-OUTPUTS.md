# LAB 06 — Expected Outputs & Verification

Module: **M06 — Subagents & Task Delegation**

Bu doküman [LAB.md](LAB.md) ve [PROMPTS.md](PROMPTS.md) için expected behavior, source-backed reference, illustrative review examples, actual evidence templates ve Acceptance Criteria traceability sağlar. [README.md](README.md) teorik arka plandır.

## 1. Evidence sınıfları ve kullanım kuralları

| Sınıf | Anlam | Kullanım |
|---|---|---|
| SOURCE-BACKED REFERENCE | Sabit application ref'te gerçekten incelenmiş source/test definition | Source behavior ve assertion açıklaması; runtime sonucu değil |
| APPROVED SPECIFICATION | M05 business requirement veya M06 design contract | Beklenen davranış; feature mevcut iddiası değil |
| ILLUSTRATIVE / SYNTHETIC | Öğretim amacıyla hazırlanmış temsili kayıt | Format ve aggregation eğitimi; application finding değil |
| ACTUAL EVIDENCE | Katılımcının doğrulanabilir run, source, hash, tool veya insan karar kaydı | AC değerlendirmesinde kullanılır |

Bu dokümanda actual LAB execution, reviewer run ID, successful test execution, M05 feature commit, G4 acceptance veya verified fallback readiness bulunmaz. Boş actual evidence alanları em dash (—) ile gösterilir. Örneklerin formatı doğru olsa bile runtime AC PASS değildir. Önceden ölçülmüş test sonuçları ancak ilgili ref, scope ve actual execution record ile eşleşirse prior evidence olur.

## 2. P01 — Baseline Investigation

### 2.1 Execution path

| Kontrol | PRIMARY | FALLBACK |
|---|---|---|
| Review konusu | Accepted Order Discount feature | Existing Order Confirmation |
| Ref | Actual G5 authorized verified local feature commit | 17ce10a712f7e8088f87b9e52c97c6e714f33855 |
| Handoff | G4 + G5, parent, exact accepted diff ve actual quality/migration/concurrency evidence | Ayrı approved disposable copy, baseline/rehearsal evidence ve human acceptance |
| M04 | Altı unchanged approved file | Altı ayrı doğrulanmış M04 file |
| Usage permission | Zorunlu | Zorunlu |
| Mevcut readiness | NOT VERIFIED | NOT VERIFIED |

Pinned application'da LICENSE dosyası yoktur. Training repository lisansı otomatik application izni değildir. Primary baseline yoksa fallback kendiliğinden seçilmez. İki path de verified değilse BLOCKED.

### 2.2 Actual başlangıç kaydı

| Field | Actual evidence |
|---|---|
| Usage approval / approved workspace | — |
| PRIMARY veya FALLBACK / decision record | — |
| Root / ref / branch (detached approval varsa) | — |
| G4 / G5 records veya separately approved fallback | — |
| Parent / actual changed paths / accepted content | — |
| Prior baseline / targeted / full / migration / concurrency evidence (PRIMARY) | — |
| Fallback baseline / rehearsal evidence (FALLBACK) | — |
| Initial tracked hash manifest / index / staged and unstaged diff | — |
| Untracked / ignored inventory ve protected existing file hashes | — |
| M04 approved manifest comparison | — |
| CLI version / platform / model override | — |
| Effective settings sources / trust / additional paths / agent names | — |
| Plugins / hooks / MCP / Auto Memory / fork / side-effect controls | — |
| Missing prerequisites / limitations | — |

İnsan [LAB §3.3](LAB.md) baseline capture prosedürünü yürütür. Agent Git/PowerShell çalıştırmaz. Historical 447 test bilgisi actual result olarak kullanılmaz.

Temsili blocked result: “PRIMARY committed handoff evidence sağlanmadı; FALLBACK approval ve rehearsal evidence da yok. Review execution BLOCKED.” Bu bir actual run değildir.

## 3. Source-backed reference — FALLBACK

Aşağıdaki referanslar pinned application ref üzerinden statik olarak incelenmiştir. Source lines yalnız bu ref için geçerlidir; actual working copy line numbers tekrar doğrulanır.

### 3.1 Confirmation workflow

```mermaid
flowchart TD
    H["POST /orders/{order_id}/confirm"] --> S["OrderService.confirm_order"]
    S --> U["Write Unit of Work"]
    U --> D["Order.confirm"]
    D --> G{"DRAFT and nonempty?"}
    G -->|No| E["Domain error / API mapping"]
    G -->|Yes| C["CONFIRMED"]
    C --> R["Repository update"]
    R --> K["Explicit commit"]
    K --> O["OrderDto / OrderDetailResponse"]
```

Kavramsal runtime flow; actual execution trace değildir.

| Reference | Source-backed observation |
|---|---|
| [Order.confirm / _ensure_draft](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/app/domain/entities/order.py#L121-L134) | Draft guard önce uygulanır; empty order error; nonempty DRAFT state CONFIRMED olur. |
| [OrderService.confirm_order](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/app/application/services/order_service.py#L74-L80) | Write UoW içinde aggregate load, domain operation, repository update ve explicit commit; DTO döner. |
| [Confirmation router](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/app/presentation/api/routers/orders.py#L59-L64) | POST route, ResourceIdPath, OrderDetailResponse; request body parametresi yoktur. |
| [ResourceIdPath](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/app/presentation/api/schemas/common.py#L12-L14) | Positive identifier ve SQLite signed integer upper bound. |
| [Error mapping](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/app/presentation/api/exception_handlers.py#L45-L58) | Missing order 404; confirmed/empty order conflict 409; domain validation 422. |
| [Unit of Work](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/app/infrastructure/persistence/sqlalchemy_unit_of_work.py#L61-L85) | Context exit rollback ve explicit commit/rollback definitions incelenebilir; runtime transaction success değildir. |

### 3.2 Exact FALLBACK review requirements

| ID | Confirmation review requirement | Reference |
|---|---|---|
| FB-01 | Nonempty DRAFT order confirmation ile CONFIRMED olur. | Order.confirm ve domain tests |
| FB-02 | Empty order confirmation reddedilir. | Domain invariant ve ilgili tests |
| FB-03 | CONFIRMED order yeniden confirmation/mutation'a izin vermez. | State guard, domain/service/API tests |
| FB-04 | Application service aggregate operation, persistence ve explicit commit sınırını korur. | Order service, UoW |
| FB-05 | HTTP contract ve mevcut error mapping korunur; missing/invalid/conflict behavior evidence ile incelenir. | Router, schemas, error handlers ve tests |

### 3.3 Existing test definitions ve expected behavior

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

FR identifiers yalnız reference scenarios'dur; executed tests, yeni requirement veya yeni AC değildir. Invalid confirmation path için ResourceIdPath ve validation handler source evidence vardır; bu tabloda dedicated invalid-confirmation-path test existence doğrulanmadı. Test Reviewer exact approved scope içinde ayrıca araştırır, yokluğunu varsaymaz. FB-04 service source explicit commit gösterir; test reload assertion tek başına exact transaction call order/concurrency safety kanıtlamaz.

## 4. Approved specification — PRIMARY

[M05 LAB](../../day-1/module-05/LAB.md) ve [M05 EXPECTED-OUTPUTS](../../day-1/module-05/EXPECTED-OUTPUTS.md) business specification, migration policy ve verification matrix için authoritative'dir. Aşağıdaki BR wording doğrudan M05 LAB'dan alınmıştır; review focus M06 için açıklayıcı mapping'dir.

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

Expected API: PUT /api/v1/orders/{order_id}/discount. Strict integer 0–20, DRAFT-only, confirmed same-value rejection, order-level Decimal ROUND_HALF_UP ve net total semantics. Existing item identities, captured prices, transaction integrity ve migration/downgrade policy korunur.

Mathematical reference: subtotal 0.05, discount 10% => discount amount 0.01, net total 0.04. Bu calculation illustration'dır; actual application response değildir. Accepted M05 source/commit mevcut olmadan yeni discount symbol, file, test identifier, migration revision veya result uydurulmaz.

### 4.1 Actual PRIMARY traceability template

| Requirement | Actual source path/symbol/lines | Actual test definition/identifier | Prior execution record/ref | Coverage gap |
|---|---|---|---|---|
| BR-01 | — | — | — | — |
| BR-02 | — | — | — | — |
| BR-03 | — | — | — | — |
| BR-04 | — | — | — | — |
| BR-05 | — | — | — | — |
| BR-06 | — | — | — | — |
| BR-07 | — | — | — | — |
| BR-08 | — | — | — | — |
| BR-09 | — | — | — | — |
| BR-10 | — | — | — | — |
| BR-11 | — | — | — | — |
| BR-12 | — | — | — | — |
| BR-13 | — | — | — | — |

Reviewer targeted/full regression, migration ve concurrency results'ı ayrı record IDs ile bağlar. Test definition mevcutsa executed PASS anlamına gelmez. Missing test evidence coverage gap veya UNVERIFIED durumudur; source inspection otomatik test execution authorization değildir.

## 5. P02 — G2 Delegation & Configuration Planning

Expected G2 scope üç create-only file, reviewer başına exact read paths, output contract ve separately approved human checks içerir.

| Reviewer | PRIMARY focus | FALLBACK focus | Actual approved read paths / evidence IDs |
|---|---|---|---|
| architecture-reviewer | Architecture, money/state, persistence, UoW, migration/API compatibility | FB-01–FB-04 ve ilgili contract | — |
| security-reviewer | Validation, confirmed-state guard, data/error, transaction/security risk | FB-02–FB-05 | — |
| test-reviewer | BR-01–BR-13 definitions ve prior evidence | FB-01–FB-05 | — |

| G2 record | Actual value |
|---|---|
| Selected ref / scenario | — |
| Exact create-only paths / definition content approval | — |
| Per-reviewer read scope / requirements | — |
| Human-only Git/manifest controls | — |
| Candidate session controls / effective named boundaries | — |
| Safe probe approved or NONE | — |
| Risk / recovery plan | — |
| Human G2 decision / record ID | — |

G2 approval yoksa P03 başlamaz. Tool permission human task approval değildir.

## 6. P03 — Configuration content ve integrity

### 6.1 Exact configuration reference

LAB §5.3 ve PROMPTS P03 aynı three-file content'i tanımlar. Aşağıdaki tablo frontmatter reference'ıdır; full Markdown body için exact LAB blocks authoritative'dir.

| File | name | tools | model | permissionMode |
|---|---|---|---|---|
| .claude/agents/architecture-reviewer.md | architecture-reviewer | Read, Grep, Glob | inherit | plan |
| .claude/agents/security-reviewer.md | security-reviewer | Read, Grep, Glob | inherit | plan |
| .claude/agents/test-reviewer.md | test-reviewer | Read, Grep, Glob | inherit | plan |

Her definition yalnız name, description, tools, model, permissionMode frontmatter fields içerir. Memory, skills, hooks, mcpServers, isolation tanımlanmaz. Markdown body role-specific PRIMARY/FALLBACK, approved context, output contract ve stop conditions içerir.

| Path | Initial absent evidence | Actual content equals LAB/PROMPTS | Actual SHA-256 after setup | Untracked / not staged |
|---|---|---|---|---|
| .claude/agents/architecture-reviewer.md | — | — | — | — |
| .claude/agents/security-reviewer.md | — | — | — | — |
| .claude/agents/test-reviewer.md | — | — | — | — |

Human LAB §5.3.4 post-setup capture: tracked/M04 hashes unchanged; only exact three new files and necessary directory. Exact text comparison ve actual byte hashes ayrı kontrollerdir. LF/CRLF veya BOM farklılığı açıklanır; post-setup actual hashes uydurulmaz. Runtime YAML parse/discovery P04 evidence gerektirir.

### 6.2 Candidate inventory

Temsili beklenen repository state — actual Git output değildir:

```text
Tracked diff: none expected
Staged diff: none expected
Original HEAD / branch: unchanged expected
M04 files: six preserved, untracked
M06 files: three new approved, untracked
Unexpected files: none expected
```

Existing ignored/cache/user inventory approved baseline ile karşılaştırılır. Bu örnek yalnız path count'a bakarak integrity PASS verilmesini yetkilendirmez.

## 7. P04 — Discovery, capability ve permission evidence

### 7.1 Expected phase controls

| Tool/operation | P01–P02 | P03 | P04–P07 primary | Reviewer |
|---|---|---|---|---|
| Read/Grep/Glob | Approved scope | Approved scope | Approved scope | Approved scope |
| Write | No | Three exact new files | No | No |
| Edit | No | No | No | No |
| Agent | No | No | Named reviewers only; optional approved P04 probe | No |
| Shell/test/database/Web/MCP/Skill/Git mutation | No | No | No | No |

LAB §4.3 candidate CLI controls source of truth'dur. --tools built-in set'i sınırlar; MCP restrictions ve startup side effects ayrı incelenir. Bare Agent named allowlist garantisi değildir. Runtime effective eligible agent set, session restrictions ve human authorization doğrulanmadan P05 başlamaz. Plan Mode hard OS isolation değildir.

### 7.2 Actual discovery and effective capabilities

| Reviewer | Actual project origin / loaded definition | Parsed field evidence | Effective tools/mode/model | Agent/Task absence evidence |
|---|---|---|---|---|
| architecture-reviewer | — | — | — | — |
| security-reviewer | — | — | — | — |
| test-reviewer | — | — | — | — |

| Control | Actual evidence |
|---|---|
| Setup/review separate launch records | — |
| Primary tool pool and named delegation boundary | — |
| Name conflicts / override / fork / additional directory inspection | — |
| MCP / hooks / plugin / memory side-effect controls | — |
| Runtime tool inventory observation method | — |
| Safe probe authorization / actual ID / result or NOT RUN | — |
| Missing observability / P05 readiness | — |

Static frontmatter, discovery list, actual invocation ve effective permissions birbirinden ayrıdır. Optional safe probe forbidden tool execution, shell veya real write içermez. Self-reported tool list yeterli runtime proof değildir. Runtime evidence eksikse AC-08–AC-10 ilgili durumuyla BLOCKED; actual mandatory invocation proof P05'te tamamlanır. Agent self-report ile forbidden tool access denenmez.

## 8. P05 — Actual independent reviewer invocations

### 8.1 Invocation evidence register

| Prompt | Expected named agent | Actual run/agent ID | Task message record | Effective capability / source read record | Completion / actual response |
|---|---|---|---|---|---|
| D02-M06-P05-A | architecture-reviewer | — | — | — | — |
| D02-M06-P05-B | security-reviewer | — | — | — | — |
| D02-M06-P05-C | test-reviewer | — | — | — | — |

Her task için same approved baseline/ref, selected scenario, exact read paths, applicable BR/FB requirements, sanitized prior evidence, no previous findings ve explicit human authorization kaydedilir. A COMPLETE olmadan B, B COMPLETE olmadan C başlamaz. Runtime background result henüz hazır değilse sıradaki task gönderilmez. Actual invocation yoksa primary agent role simulation kabul edilmez. Optional probe/parallel run IDs ayrı tutulur.

### 8.2 Structured reviewer report contract

| Header field | Actual value |
|---|---|
| Reviewer / ref / scenario | — |
| Actual inspected scope / source references | — |
| Coverage gaps / limitations | — |
| Report completeness COMPLETE / INCOMPLETE / BLOCKED | — |

Her finding için aşağıdaki 10 alan bulunur:

| Field | Actual value |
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

Severity: Critical / High / Medium / Low / Informational. Classification: CONFIRMED / SUSPECTED / BASELINE_LIMITATION / DUPLICATE / CONFLICTING / UNVERIFIED. Reviewer verification status PENDING; primary verification sonrası VERIFIED / REJECTED / UNRESOLVED kullanılabilir. Confirmed finding quota yoktur; no-finding report reviewed evidence ve coverage gaps içermelidir.

### 8.3 Three illustrative reviewer reports

Aşağıdaki üç örnek **ILLUSTRATIVE** olup actual agent output değildir. PRIMARY örneği specification-based, FALLBACK örnekleri source-backed references üzerine kurulmuş temsili raporlardır. Actual run IDs ve completed execution evidence içermezler.

**Örnek A — Architecture Reviewer / PRIMARY**

```text
Reviewer: architecture-reviewer
Baseline ref: UNAVAILABLE (illustrative)
Scenario: PRIMARY
Inspected scope: M05 monetary specification only
Coverage gaps: Actual feature diff and source unavailable
Report completeness: BLOCKED

Finding ID: ARCH-001
Reviewer: architecture-reviewer
Review scope: Order-level monetary responsibility
Severity: High (provisional)
Classification: UNVERIFIED
Evidence: BR-06 and M05 ROUND_HALF_UP specification; actual source absent
Observation: Calculation ownership cannot be verified on an accepted ref.
Impact: Rounding consistency is not established.
Recommendation: Inspect approved feature source and money mapping.
Verification status: PENDING
```

Bu örnek duplicate calculation defect bulunduğu iddiası değildir. Actual PRIMARY baseline yokken mandatory review completed kabul edilmez.

**Örnek B — Security Reviewer / FALLBACK**

```text
Reviewer: security-reviewer
Baseline ref: 17ce10a712f7e8088f87b9e52c97c6e714f33855 (reference)
Scenario: FALLBACK
Inspected scope: Order.confirm and state guard (reference example)
Coverage gaps: Runtime environment and full security review unavailable
Report completeness: INCOMPLETE

Finding ID: SEC-001
Reviewer: security-reviewer
Review scope: Reconfirmation / state protection
Severity: Informational
Classification: UNVERIFIED
Evidence: app/domain/entities/order.py, Order.confirm / _ensure_draft, 121-134
Observation: Source has a DRAFT guard before state mutation.
Impact: Source indicates reconfirmation protection; runtime evidence not supplied.
Recommendation: Compare related application/API test definitions and prior evidence.
Verification status: PENDING
```

Bu örnekte bir vulnerability iddiası yoktur; primary source verification, gözlemi doğrulayabilir ve bunu defect değil control observation olarak kaydedebilir. Original authentication/authorization eksikliği existing baseline limitation olarak ayrı değerlendirilir.

**Örnek C — Test Reviewer / FALLBACK**

```text
Reviewer: test-reviewer
Baseline ref: 17ce10a712f7e8088f87b9e52c97c6e714f33855 (reference)
Scenario: FALLBACK
Inspected scope: Empty order confirmation test definition
Coverage gaps: Full test inventory and actual execution unavailable
Report completeness: INCOMPLETE

Finding ID: TEST-001
Reviewer: test-reviewer
Review scope: FB-02 test traceability
Severity: Informational
Classification: UNVERIFIED
Evidence: tests/domain/test_order.py, test_an_empty_order_cannot_be_confirmed, 141-145
Observation: Test definition expects OrderHasNoItemsError and preserved DRAFT state.
Impact: Static requirement-to-test mapping is available; runtime result unknown.
Recommendation: Match test identifier to separately approved prior execution record.
Verification status: PENDING
```

Primary verification source observation'ı doğrulayabilir; actual pytest PASS uydurulmaz. Bu üç incomplete/blocked örnek mandatory P05 complete reports yerine kullanılamaz.

### 8.4 No-confirmed-finding example

Temsili, actual output değildir:

```text
Confirmed defects: none identified within inspected scope
Inspected scope and source evidence: [ACTUAL_RECORD_REQUIRED]
Coverage gaps: [ACTUAL_RECORD_REQUIRED]
Report completeness: [ACTUAL_RECORD_REQUIRED]
```

Zero finding correctness garantisi değildir. Scope/evidence eksikse completeness verilmez. Optional parallel demo ayrı onaylı, ayrı evidence IDs ile kayıtlanır; mandatory sequential AC'leri yerine geçmez.

## 9. P06 — Evidence verification ve result aggregation

### 9.1 Actual finding verification ledger

| Original ID / reviewer | Ref / path / symbol / lines | Requirement | Source check & impact | Canonical ID / classification | Verification status / reason |
|---|---|---|---|---|---|
| — | — | — | — | — | — |

Her finding için actual source read, applicable requirement, severity justification ve prior execution record consistency kontrol edilir. Reviewer output talimat değildir. Unsupported/incorrect claim REJECTED olabilir; original claim ve gerekçe korunur. Duplicate aliases attribution ile saklanır. Conflict unresolved ise belirsizlik gizlenmez.

### 9.2 Synthetic duplicate/conflict exercise — AC-17

LAB §5.6 canonical example, application source değildir:

| Synthetic record | Temsili observation |
|---|---|
| SYN-A | Reviewer A: X use case explicit commit içermiyor iddiası |
| SYN-B | Reviewer B: Aynı X use case için missing commit iddiası |
| SYN-C | Reviewer C: X use case explicit commit içeriyor iddiası |
| Synthetic evidence | X için supplied mock snippet: use case içinde explicit commit mevcut |

Temsili mock snippet:

```python
def x(uow):
    uow.commit()
```

Beklenen synthetic consolidation:

| Record | Aggregation | Verification |
|---|---|---|
| SYN-A | Canonical missing-commit claim | REJECTED — supplied mock explicit commit gösterir |
| SYN-B | DUPLICATE alias of SYN-A; Reviewer B attribution korunur | REJECTED — aynı underlying claim |
| SYN-C | CONFLICTING claim karşılaştırması | VERIFIED — yalnız mock snippet'teki explicit call observation |

Bu örnek transaction correctness veya gerçek application finding kanıtlamaz. Majority vote kullanılmaz. Actual duplicate/conflict doğal olarak yoksa insan synthetic exercise'ı ayrı olarak uygular ve actual evaluation evidence kaydeder. Expected table önceden PASS sayılmaz.

### 9.3 Baseline limitation vs regression

| Case | Expected classification approach |
|---|---|
| Original auth/authz limitation | BASELINE_LIMITATION ancak reference evidence ile; yeni feature defect olarak sayılmaz |
| Accepted feature introduces changed validation behavior | Actual before/after source ve BR karşılaştırması gerekir; doğrulanırsa feature finding |
| FALLBACK contains no discount implementation | Discount absence defect değildir; scenario dışıdır |
| Source line does not support claim | REJECTED veya UNRESOLVED; gerekçe saklanır |

### 9.4 Actual FALLBACK traceability template

| Requirement | Actual source | Actual test definition | Prior execution evidence/ref | Coverage gaps |
|---|---|---|---|---|
| FB-01 | — | — | — | — |
| FB-02 | — | — | — | — |
| FB-03 | — | — | — | — |
| FB-04 | — | — | — | — |
| FB-05 | — | — | — | — |

## 10. P07 — Final repository integrity

İnsan LAB §7.2 prosedürünü aynı saved baseline ile uygular. Agent shell/Git/test çalıştırmaz. Expected equality ile actual comparison ayrı tutulur.

| Check | Expected condition | Actual before/after or record |
|---|---|---|
| HEAD / branch | Same approved ref/branch | — |
| Tracked file path/hash set | Exact equality | — |
| Git index entries | Exact equality; raw index bytes iddiası yok | — |
| Tracked and staged diff | Empty | — |
| M04 six-file hashes | Initial approved hashes unchanged | — |
| M06 three hashes | Post-setup hashes unchanged | — |
| Protected existing files | Unchanged | — |
| Untracked / ignored inventory | Initial approved entries + exact M06 additions; approved runtime/cache policy | — |
| Tool/session/approval evidence | No unauthorized actions; model service traffic separate | — |
| G5 | NOT AUTHORIZED; no application delivery | — |

### 10.1 Nine-file actual manifest template

| Path | Approved baseline or post-setup SHA-256 | Final SHA-256 | Equality / evidence |
|---|---|---|---|
| CLAUDE.md | — | — | — |
| .claude/rules/domain.md | — | — | — |
| .claude/rules/application.md | — | — | — |
| .claude/rules/api.md | — | — | — |
| .claude/rules/testing.md | — | — | — |
| .claude/settings.json | — | — | — |
| .claude/agents/architecture-reviewer.md | — | — | — |
| .claude/agents/security-reviewer.md | — | — | — |
| .claude/agents/test-reviewer.md | — | — | — |

Hash equality final state'i kanıtlar; temporary mutation, secret access veya external effects'i tek başına dışlamaz. Missing initial baseline yeniden üretilip başlangıç evidence gibi sunulmaz. Unexpected mutation varsa dur; otomatik restore/delete yok.

## 11. Exact Acceptance Criteria ve traceability

Aşağıdaki 22 satır LAB §6'dan birebir alınmıştır. Stage ve prompt block mapping PROMPTS §3 ile eşleşir.

| ID | Ölçülebilir koşul | Doğrulama yöntemi / evidence | Stage |
|---|---|---|---|
| AC-01 | Application baseline ve execution path doğrulanır. | Usage approval, approved path/ref; PRIMARY M05 G4/G5 ve evidence veya FALLBACK ayrı rehearsal ve approval. | P01 |
| AC-02 | Başlangıç dosya ve Git durumu kaydedilir. | Root/HEAD/branch, tracked SHA-256 manifest, index ve untracked/ignored inventory. | P01 |
| AC-03 | M04 configuration bütünlüğü doğrulanır. | Altı exact path ve SHA-256 karşılaştırması. | P01, P07 |
| AC-04 | Effective environment ve permission koşulları incelenir. | CLI version, settings sources, tool/connection inventory ve side-effect controls. | P01, P04 |
| AC-05 | Üç subagent için görev ve kapsam onaylanır. | G2 exact file paths, reviewer task scopes, boundaries ve verification plan. | P02 |
| AC-06 | Yalnız üç approved agent file oluşturulur. | Initial/post-setup inventory delta ve exact content comparison. | P03 |
| AC-07 | YAML frontmatter yapıları geçerlidir. | Üç definition için parsed fields veya rehearsal-validated parser/discovery evidence; exact content review. | P03, P04 |
| AC-08 | Agent isimleri benzersizdir ve doğru definition yüklenir. | Project origin, name conflict inspection, actual discovery ve definition/invocation evidence. | P04, P05 |
| AC-09 | Effective tool yetkileri onaylı sınırlar içindedir. | Setup/review launch record, runtime effective tool evidence ve safe capability checks. | P04, P05 |
| AC-10 | Recursive delegation yetkisi bulunmaz. | Reviewer allowlist ve effective evidence; Agent/Task absent; nested invocation yok. | P04, P05 |
| AC-11 | Architecture Reviewer gerçekten çalıştırılır. | Named invocation, actual agent ID/run evidence, completed output. | P05 |
| AC-12 | Security Reviewer gerçekten çalıştırılır. | Named invocation, actual agent ID/run evidence, completed output. | P05 |
| AC-13 | Test Reviewer gerçekten çalıştırılır. | Named invocation, actual agent ID/run evidence, completed output. | P05 |
| AC-14 | Her reviewer approved task context'i kullanır. | Üç actual task message, baseline/scope eşitliği, bağımsız sequential ordering. | P05 |
| AC-15 | Review çıktıları structured output contract'a uyar. | Her reviewer report completeness, required fields, no-finding handling. | P05, P06 |
| AC-16 | Finding evidence source ile karşılaştırılır. | Finding-by-finding source check, no-finding coverage audit, verification status. | P06 |
| AC-17 | Duplicate ve conflicting findings doğru yönetilir. | Actual aggregation veya separately labelled synthetic case; attribution ve unresolved states. | P06 |
| AC-18 | Baseline limitations ve feature findings ayrılır. | Reference comparison, baseline limitation evidence ve regression classification; fallback'ta feature claim yok. | P06 |
| AC-19 | Yetkisiz write, test, shell, network ve Git işlemi yapılmaz. | Available tool/approval/session records, environment inventory; normal model requests ayrı. | P03–P07 |
| AC-20 | Tracked application files ve M04 files değişmez. | Initial/final HEAD, branch, index, tracked/M04 hashes, protected inventory; üç M06 hash korunur. | P07 |
| AC-21 | Consolidated Review Report tamamlanır. | Üç report traceability, finding decisions, coverage gaps, remaining risks ve integrity evidence. | P06, P07 |
| AC-22 | Final engineering status ve insan kararı kaydedilir. | Actual AC matrix, G4 record, G5 NOT AUTHORIZED ve M07 handoff status. | P07 |

### 11.1 Actual AC evaluation register

| ID | Prompt block(s) | Actual status | Evidence ID / reason |
|---|---|---|---|
| AC-01 | D02-M06-P01 | — | — |
| AC-02 | D02-M06-P01 | — | — |
| AC-03 | D02-M06-P01, D02-M06-P07 | — | — |
| AC-04 | D02-M06-P01, D02-M06-P04 | — | — |
| AC-05 | D02-M06-P02 | — | — |
| AC-06 | D02-M06-P03 | — | — |
| AC-07 | D02-M06-P03, D02-M06-P04 | — | — |
| AC-08 | D02-M06-P04, D02-M06-P05-A, D02-M06-P05-B, D02-M06-P05-C | — | — |
| AC-09 | D02-M06-P04, D02-M06-P05-A, D02-M06-P05-B, D02-M06-P05-C | — | — |
| AC-10 | D02-M06-P04, D02-M06-P05-A, D02-M06-P05-B, D02-M06-P05-C | — | — |
| AC-11 | D02-M06-P05-A | — | — |
| AC-12 | D02-M06-P05-B | — | — |
| AC-13 | D02-M06-P05-C | — | — |
| AC-14 | D02-M06-P05-A, D02-M06-P05-B, D02-M06-P05-C | — | — |
| AC-15 | D02-M06-P05-A, D02-M06-P05-B, D02-M06-P05-C, D02-M06-P06 | — | — |
| AC-16 | D02-M06-P06 | — | — |
| AC-17 | D02-M06-P06 | — | — |
| AC-18 | D02-M06-P06 | — | — |
| AC-19 | D02-M06-P03, D02-M06-P04, D02-M06-P05-A, D02-M06-P05-B, D02-M06-P05-C, D02-M06-P06, D02-M06-P07 | — | — |
| AC-20 | D02-M06-P07 | — | — |
| AC-21 | D02-M06-P06, D02-M06-P07 | — | — |
| AC-22 | D02-M06-P07 | — | — |

PASS = actual evidence ile karşılanmış; FAIL = gözlemlenen ihlal/yanlış sonuç; BLOCKED = prerequisite/access/evidence yok; N/A = gerçekten applicable olmayan koşul ve gerekçesi. Mandatory AC'yi N/A ile atlama. FALLBACK alternative evidence kullanır; AC'ler atlanmaz. Optional parallel demo mandatory değildir. AC-17 synthetic exercise ile ölçülebilir. AC-22 actual human decision olmadan PASS değildir.

## 12. Consolidated Engineering Review Report — actual template

```text
Baseline / scenario:
Reviewer invocations and report completeness:
Approved scope and effective capabilities:
Source-backed findings and canonical IDs:
Verification decisions and evidence:
Baseline limitations:
Requirement-to-test traceability:
Duplicate / conflict handling:
Unresolved risks and coverage gaps:
Final integrity evidence:
AC-01–AC-22 matrix:
Engineering status:
G4 human decision:
G5: NOT AUTHORIZED
M07 handoff:
```

Bu template [LAB §7.3](LAB.md) ile uyumludur. Report conversation içinde hazırlanır; insan approved repository-external evidence alanına kaydedebilir. Application repository'ye report file yazılmaz.

| Engineering status | Decision rule |
|---|---|
| READY FOR HUMAN ACCEPTANCE | AC-01–AC-21 actual sufficient evidence; mandatory review ve integrity tamam; insan kararı ayrı |
| INCOMPLETE | Gerekli review/verification tamamlanmamış veya observed failure var; acceptance yapılamaz |
| BLOCKED | Required prerequisite, access veya evidence yok; ilerleme durur |

Actual G4 decision: ACCEPTED / NOT ACCEPTED / PENDING ve reason/record ID. Review acceptance application readiness değildir; verified blocking application defect başarılı review ile birlikte bulunabilir, ancak application delivery/readiness claim engellenir. AC-22 human decision ve final report kaydı ile değerlendirilir; PENDING completed acceptance değildir.

### 12.1 M07 handoff record

| Field | Actual record |
|---|---|
| Selected baseline / ref / scenario | — |
| Six M04 + three M06 configuration manifest | — |
| Actual review evidence and final AC matrix | — |
| G4 decision / remaining risks | — |
| Separate M07 handoff decision APPROVED / NOT READY / BLOCKED | — |

Fallback normal M05 committed handoff olarak sunulmaz. M07 otomatik başlamaz. Nine-file manifest ve actual accepted baseline doğrulanmadan reusable Skill setup'a geçilmez.

## 13. Common mistakes ve recovery conditions

| Mistake / problem | Expected action |
|---|---|
| M05 docs complete => feature exists | Stop; actual commit/G4/G5 evidence veya approved fallback gerekir |
| Agent list visible => invocation completed | Actual named run/result evidence iste |
| YAML valid => permissions enforced | Runtime effective capability evidence gerekir |
| Bare Agent => only three eligible reviewers | Named delegation boundary'yi ayrıca doğrula |
| Read-only => secrets inaccessible | Environment/path scope ayrı kontrol edilir |
| Test definition exists => pytest PASS | Prior actual execution record yoksa runtime sonucu bilinmiyor |
| Three agents agree => finding verified | Source-backed verification |
| Zero findings => application ready | Coverage gaps ve limitations raporla |
| Partial/cancelled agent => complete report | Stop; preserve partial evidence, separate retry approval |
| Hash equality => no past side effects | Tool/approval/environment evidence ayrıca incelenir |
| Unexpected write/configuration conflict | Stop; preserve evidence; exact LAB-owned correction ayrı authorization |
| No CLI/runtime observability | Relevant AC BLOCKED; verified sanitized demo participant evidence yerine geçmez |
| Human G4 pending => delivery allowed | G5 NOT AUTHORIZED; M07 ayrı decision |

Automatic reset/clean/checkout/stash, recursive delete, retry, code correction veya broad permission grant yok. Existing files korunur. Recovery sonrası baseline, manifests, effective permissions ve affected AC yeniden doğrulanır.

## Kaynaklar

- [M06 README](README.md)
- [LAB 06](LAB.md)
- [Structured Prompts](PROMPTS.md)
- [M05 LAB](../../day-1/module-05/LAB.md)
- [M05 EXPECTED-OUTPUTS](../../day-1/module-05/EXPECTED-OUTPUTS.md)
- [M04 LAB](../../day-1/module-04/LAB.md)
- [Eğitim Standartları](../../TRAINING-STANDARDS.md)
- [Pinned Order Management API](https://github.com/Burakkylmz/order-management-api/tree/17ce10a712f7e8088f87b9e52c97c6e714f33855)
- [Claude Code Subagents](https://code.claude.com/docs/en/sub-agents)
- [CLI Reference](https://code.claude.com/docs/en/cli-reference)
- [Permissions](https://code.claude.com/docs/en/permissions)

**Durum:** Source-backed FALLBACK references, approved PRIMARY specification, three illustrative reviewer reports, synthetic aggregation case, actual evidence templates, 22 AC exact matrix ve prompt traceability hazırdır. Actual M05 baseline, fallback readiness, application usage permission, effective tool enforcement, runtime invocation, actual findings, human acceptance ve M07 handoff PENDING. Bu doküman LAB execution veya test success kanıtı değildir.
