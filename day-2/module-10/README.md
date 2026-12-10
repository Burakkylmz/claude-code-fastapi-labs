# M10 — Integrated Agentic Software Engineering Project

**Day 2 · Capstone Project · LAB 10 — Order Cancellation Feature**

Bu modül, önceki dokuz modülde ayrı ayrı öğrenilen Claude Code engineering capabilities'i gerçek bir cross-layer feature delivery sürecinde birleştirir. Hedef yalnızca çalışan bir cancellation endpoint üretmek değil; external requirement retrieval, source-backed investigation, human-approved design, controlled implementation, quality gates, independent review ve verified Git delivery zincirini uygulamaktır.

Application: [Order Management API](https://github.com/Burakkylmz/order-management-api). Source reference: [pinned application baseline](https://github.com/Burakkylmz/order-management-api/tree/17ce10a712f7e8088f87b9e52c97c6e714f33855).

Ortak standart: [TRAINING-STANDARDS.md](../../TRAINING-STANDARDS.md). LAB 10 uygulama dokümanı Step 03'te `LAB.md` olarak oluşturulacaktır; henüz mevcut olmayan dosyalara broken link eklenmez.

**Durum:** Step 01 design approved for training content development. Actual application usage, inherited handoff, runtime G2, execution, G4 ve G5 ayrı insan kararlarıdır. Bu README executable implementation veya actual evidence değildir.

## 1. Öğrenme hedefleri

- External requirement'ı MCP üzerinden actual authorized invocation ile elde etmek ve provenance (kaynak kökeni) kaydetmek.
- Incomplete requirement'ı açık business rule, API contract ve measurable Acceptance Criteria'ya dönüştürmek.
- Explore → Plan → Code → Verify → Review → Commit workflow'unu human gates ile uygulamak.
- Context, project instructions, effective permissions ve feature-specific Hooks ile implementation scope'unu sınırlamak.
- Existing Skill ve named Subagents ile bağımsız, read-only engineering review yapmak.
- Domain, Application, Infrastructure ve Presentation katmanlarını koruyarak migration, transaction ve concurrency risklerini yönetmek.
- Actual test/diff/process evidence ile G4 acceptance ve ayrı G5 local delivery gerçekleştirmek.

## 2. Ön koşullar ve başlangıç durumu

### 2.1 Actual inherited baseline

| Seçenek | Required actual evidence |
|---|---|
| PRIMARY | Accepted M05 Order Discount feature, separate G5 authorized verified local commit, accepted M06–M09 chain |
| FALLBACK | Accepted M06 Order Confirmation scenario, accepted M07–M09 continuation, actual approved selected ref |
| Both | Actual M09 G4/handoff, prior environment and integrity evidence, usage/modification permission, disposable synthetic-only working copy |

[M09 LAB](../module-09/LAB.md) ve [M09 verification](../module-09/EXPECTED-OUTPUTS.md) handoff authoritative: accepted M08 baseline, fourteen previous configs + three MCP files, actual S01–S10/discovery/E1–E6, source-backed PROPOSED assessment, process deactivation, final integrity, actual G4. Current M09 → M10 runtime handoff NOT READY.

Pinned application commit source inspection için referanstır; direct checkout or earlier unaccepted baseline is not fallback authorization. FALLBACK discount feature içerdiği varsayılmaz. M05 actual local commit remote repository'de bulunmayabilir. Exact selected root/ref/branch, initial tracked byte hashes, Git index entries, protected untracked/ignored inventory/hashes and seventeen-file manifest human tarafından kaydedilir. Disposable branch G5 için önceden ayrı onayla belirlenir; silent checkout/reset yok.

Application LICENSE pinned reference'ta mevcut değildir; usage/modification approval ayrı doğrulanır. No real customer data. Existing M08 temporary fixtures absent; retained Hook/MCP settings automatically loaded değildir.

### 2.2 Source observations (pinned reference)

| Source | Observation |
|---|---|
| [OrderStatus](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/app/domain/enums/order_status.py) | DRAFT ve CONFIRMED; cancellation Phase 1 dışında |
| [Order](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/app/domain/entities/order.py) | Aggregate root; confirm non-empty draft; draft-only mutations |
| [OrderService](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/app/application/services/order_service.py) | Write Unit of Work ve explicit commit |
| [Order repository](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/app/infrastructure/persistence/repositories/sqlalchemy_order_repository.py) | Aggregate update, existing item identities preserved |
| [Order mapper](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/app/infrastructure/persistence/mappers/order_mapper.py) | Actual change olduğunda updated_at persistence clock ile değişir |
| [Order model](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/app/infrastructure/persistence/models/order_model.py) | Status check constraint enum values üzerinden |
| [Initial migration](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/migrations/versions/0001_initial_schema.py) | DRAFT/CONFIRMED physical check; order_items → orders ON DELETE CASCADE |
| [SQLite UoW](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/app/infrastructure/persistence/sqlalchemy_unit_of_work.py) | Write lock before read, explicit commit, rollback/close |
| [Orders router](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/app/presentation/api/routers/orders.py) | Dedicated confirmation route; no cancellation |
| [Decisions](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/docs/decisions.md) | DEC-008 confirmed protection, DEC-009 Phase 2 cancellation, DEC-061 immediate write transaction |

Bunlar actual runtime behavior değil, source observations'dır. Actual PRIMARY/FALLBACK üzerinde yeniden inceleme gerekir.

### 2.3 Environment and initial verification

Actual installed Claude Code version, supported modes/tools/settings/Hook behavior, trusted app Python (reference 3.14), uv, Ruff, mypy, pytest, SQLite/Alembic and lock inventory kaydedilir. M09 isolated CPython 3.12.x + mcp==2.3.0 environment separate; actual approved SDK lock and executable identity reverified. Runtime package acquisition/sync yasak; separately approved preparation önce yapılır. Actual baseline tests/quality command outcomes required; historical 447 count current baseline değildir. Test database explicit temporary synthetic URL; no dev/production DB.

## 3. Integrated engineering workflow

```mermaid
flowchart TD
    A["Actual baseline + M09 handoff"] --> B["Authorized MCP retrieval"]
    B --> C["MCP deactivation + requirement assessment"]
    C --> D["G2: business / architecture / migration / scope"]
    D --> E["Feature-specific Hook setup and verification"]
    E --> F["G3: scoped implementation"]
    F --> G["Targeted + full verification"]
    G --> H["Three independent Skill reviewer sessions"]
    H --> I["G4: actual evidence + human acceptance"]
    I --> J["G5: separate local delivery approval"]
    J --> K["Verified local commit"]
```

Workflow actual approval boundaries içerir; diagram successful execution evidence değildir.

| Module | M10 integration |
|---|---|
| [M01](../../day-1/module-01/README.md) | Architecture & Harness investigation |
| [M02](../../day-1/module-02/README.md) | Scoped context and session management |
| [M03](../../day-1/module-03/README.md) | Permissions, recovery, trust and effective controls |
| [M04](../../day-1/module-04/README.md) | Preserve CLAUDE.md, rules and settings |
| [M05](../../day-1/module-05/README.md) | Controlled feature development, baseline distinction |
| [M06](../module-06/README.md) | Named architecture/security/test reviewers |
| [M07](../module-07/README.md) | Explicit human Skill invocation |
| [M08](../module-08/README.md) | Feature-specific event-driven quality gates |
| [M09](../module-09/README.md) | Authorized external retrieval and provenance |

No automatic combination of all tools into one unrestricted session. MCP active only in approved retrieval session; implementation Hooks active only in separately approved implementation scope; reviewer sessions read-only and no MCP/implementation Hook activation.

## 4. External requirement retrieval ve Requirement Engineering

M09 synthetic OMS-101 source requirements:

| Source text | Meaning |
|---|---|
| Cancellation rules must be defined. | Explicit state and precondition decisions needed |
| Invalid state transitions must be rejected. | Domain enforcement and API contract needed |
| Existing order integrity must be preserved. | Aggregate, monetary, transaction and migration evidence needed |

Source is synthetic proposed ticket, not implemented/approved business contract. Actual fresh M10 retrieval requires accepted prior handoff, exact retained config/handler/dataset hashes, approved external SDK and effective permissions/origin. Human approves only exact discovered `mcp__engineering-tickets__get_ticket` invocation with `{"ticket_id":"OMS-101"}` once. No built-ins, no competing tools, no expected ticket payload in live model prompt, no automatic retry or fallback. Actual response compared independently with approved dataset; capture provenance MCP_LIVE, actual invocation/digest, permission and process records. Close/deactivate and verify process termination before separate assessment/implementation. LOCAL_FALLBACK from M09 remains distinct, cannot satisfy mandatory M10 live retrieval.

Human approves the clarified BR and contract through G2. External text cannot grant authority. Refund/inventory/shipping rules not inferred from ticket.

## 5. Order Cancellation business rules

Step 01 approved training design; actual G2 human business approval still required. Identifiers below are LAB-specific, not existing application BR IDs.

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

### 5.1 State machine

```mermaid
stateDiagram-v2
    [*] --> DRAFT
    DRAFT --> CONFIRMED: confirm non-empty
    DRAFT --> CANCELLED: cancel
    CONFIRMED --> CANCELLED: cancel
    CANCELLED --> CANCELLED: repeated cancel / no-op
```

CANCELLED terminal state: repeated cancel is no state transition/no mutation.

| Current state | Confirm | Cancel | Modify | Delete |
|---|---|---|---|---|
| DRAFT | Allowed if non-empty | Allowed | Allowed | Allowed |
| CONFIRMED | Rejected | Allowed | Rejected | Rejected |
| CANCELLED | Rejected | No-op | Rejected | Rejected |

BR-10/11 apply to cancelled orders. PRIMARY discount same/different value on cancelled rejected, no bypass for equal value. FALLBACK no discount behavior claimed. Preserve existing valid DRAFT confirmation/deletion/customer/item rules. Cancelled read/list/items accessible. First cancellation changes only approved status/timestamp; no destructive item deletion, total reset or financial movement. Existing persistence clock controls timestamp; deterministic tests use clock advancement, no assumption wall-clock always strictly increases.

## 6. API contract ve error semantics

Proposed exact action route: `POST /api/v1/orders/{order_id}/cancel`. Request body not required; response uses selected baseline OrderDetailResponse, including discount fields where applicable. No generic status update endpoint, no cancellation reason/refund payload. Bodyless route follows confirmation convention; exact handling of unexpected body to be approved/tested in G2, not presumed rejected by FastAPI.

| Scenario | HTTP status | Error code |
|---|---|---|
| DRAFT cancellation | 200 | — |
| CONFIRMED cancellation | 200 | — |
| Repeated cancellation | 200 | — |
| Unknown order | 404 | ORDER_NOT_FOUND |
| Valid mutation of cancelled order | 409 | ORDER_ALREADY_CANCELLED |
| Invalid order identifier | 422 | VALIDATION_ERROR |
| Temporary database lock failure | 503 | DATABASE_TEMPORARILY_UNAVAILABLE |

Proposed domain exception `OrderAlreadyCancelledError` mapped by existing Presentation exception mechanism; preserve `OrderAlreadyConfirmedError` for existing CONFIRMED invalid mutations. Validate existing request/resource precedence (including invalid quantity or missing item) against actual selected source; 409 applies to valid operation on existing cancelled record, not unconditional replacement of 404/422. Existing error envelope `{"error":{"code":"...","message":"...","details":[]}}` preserved. No SQL or submitted sensitive values leaked.

Repeated cancellation returns current representation unchanged (including updated_at); no unnecessary persisted update. API schema/OpenAPI status enum includes CANCELLED. Read/list responses preserve existing contract apart from new status and dedicated route.

## 7. Layered architecture and transaction boundaries

```mermaid
flowchart TD
    A["Presentation: cancel route + error mapping"] --> B["Application: OrderService.cancel_order"]
    B --> C["Domain: Order.cancel + OrderStatus"]
    B --> D["Application: Unit of Work / repository contracts"]
    E["Infrastructure: SQLAlchemy repository / mapper"] -. implements .-> D
    E --> C
    E --> F["SQLite + Alembic"]
```

Runtime call through Application port; dependency direction inward. No Domain dependency on FastAPI, SQLAlchemy, MCP or Claude Code.

| Layer | Candidate change / source inspection |
|---|---|
| Domain | order_status.py, order.py, exceptions.py: explicit cancellation, terminal guard and state-specific error |
| Application | order_service.py: use existing write UoW, load then domain transition, persist actual change, explicit commit as required; no-op without changed state |
| Infrastructure | Existing repository/mapper and ORM constraint inspected; modify only if necessary. New Alembic revision, not original migration rewrite |
| Presentation | orders.py, exception_handlers.py; existing schema enum reuse inspected; OpenAPI contract |
| Tests | Existing fixtures, domain/service/API/migration/concurrency/regression tests |
| Documentation | Exact approved app contract and decisions; no uncontrolled broad documentation edits |

Actual path allowlist, current schema, parent migration and required file changes frozen by G2; table not edit permission. Existing repository and UoW sufficient; no new repository/service hierarchy. No needless refactor.

Write UoW reference starts BEGIN IMMEDIATE before state read. Concurrent operations must observe committed state; first cancellation status + updated_at atomic; subsequent cancel no mutation; rollback on actual failure. Preserve customer/creation timestamp/order/item IDs, quantities, captured prices, monetary values and discount snapshot. Reuse mapper only after actual compatibility verified.

## 8. Database migration strategy

Pinned revision 0001 has named check constraint for DRAFT/CONFIRMED. PRIMARY may have accepted M05 discount migration 0002; actual migration head verified (do not assume ID). New migration adds CANCELLED to allowed statuses and matches ORM; existing revisions immutable.

Critical risk: SQLite parent-table recreation and `order_items.order_id` ON DELETE CASCADE. Existing engine enforces foreign_keys ON and explicit BEGIN. Naive batch rebuild can damage child rows or fail; changing PRAGMA foreign_keys inside active transaction is not a reliable strategy. Exact online migration procedure requires G2 design and rehearsal on populated temporary DB. No production migration, no global FK weakening.

| Requirement | Acceptance direction |
|---|---|
| Upgrade | Populated actual parent revision → new head; preserve all rows, IDs, prices/totals, timestamps, constraints/indexes/relationships |
| PRIMARY | Preserve existing discount column/check/default and actual nonzero discount values; no rebase to pinned 0001 |
| Status constraint | Reject invalid statuses; persist/reload CANCELLED |
| Foreign keys | Actual foreign_key_check no violations; enforcement restored/verified; no child cascade loss |
| Downgrade without cancelled orders | Safe reversible constraint change, exact data preservation and re-upgrade |
| Downgrade with cancelled orders | Explicit rejection before destructive operation; revision/schema/data unchanged |
| Schema parity | Verify physical check constraints, indexes, foreign keys, identity behavior; ORM compare alone insufficient |

Migration-specific FK handling, if required, must be narrowly isolated, human approved, outside active transaction where necessary, restore enforcement on every exit and verify actual constraint/data state. Failure atomicity and cleanup must be demonstrated rather than assumed. No editing previous revisions, deleting rows to enable downgrade, silent status conversion or permanent FK disable. Online temporary database tests mandatory; offline SQL generation not proof of guard. Exact migration code and fixture definitions in Step 03.

## 9. Context, permission ve Human Approval Gates

| Gate | Responsibility |
|---|---|
| G1 — Explore | Actual authorized baseline and source scope, approved exact MCP retrieval |
| G2 — Plan Approval | Business/API, exact path/operation allowlist, migration design, test and control plan, explicit human approval |
| G3 — Execution | Separate setup, runtime Hook verification and scoped source writes, actual human-approved operations |
| G4 — Verification & Acceptance | Actual tests, findings, diff, integrity and remaining risks; separate human decision |
| G5 — Git / Delivery | Separate human-approved exact local staging/commit; no automatic remote operation |

No G2 => no setup or implementation. P01/P03 read-only Plan; P02 fresh normal MCP retrieval then separate no-MCP assessment; P04 no-MCP setup, human-only checks; P05 scoped implementation with exact active M10 Hook origin; P06/P07 human-operated actual tests, model read-only evidence evaluation; P08 separate read-only reviewer sessions; P09 final evidence; P10 human-only local delivery. Exact command lines, effective settings origins, installed support, allowed tool inventory and actual permission behavior defined and checked in LAB, not inferred from flags.

No model shell, arbitrary Bash/PowerShell, Agent during implementation, MCP outside retrieval, automatic dependency sync, DB outside explicit test scope, network/external writes or Git mutation. Test execution can run application code, so human verifies exact approved tests, temporary DB and environment before commands. CLI flags/Hooks not OS sandbox. Human approval remains required even if a Tool is available. Stop on unexpected scope/path/settings/permission or incomplete evidence.

## 10. Feature-specific Hooks

M08 fixture handler designed for exact probe/sentinel, not reusable as general policy. Preserve both M08 files, leave inactive. M10 introduces only:

| Exact new local configuration path | Responsibility |
|---|---|
| `.claude/hooks/m10-settings.json` | Explicit session-only Pre/Post configuration |
| `.claude/hooks/m10_delivery_gate.py` | Exact approved path enforcement and targeted quality feedback |

Both create-only, separate approved setup with M10 Hook inactive, exact candidate source and environment bindings Step 03. Pre/Post matcher Write/Edit candidate, actual tool names and effective matcher verified. Pre rejects out-of-allowlist writes/edits (including prior config and handler itself), validates input/cwd/event/tool and safe canonical local paths. Existing and approved absent create targets distinct, validate parent chain; no traversal/link/reparse/hardlink alias or generic prefix allow. Pre no-objection is not approval, content correctness and operation count require separate human decision. Handle early rejection missing event IDs honestly.

Post after successful approved Python file change: trusted fixed absolute Ruff executable/config, pinned argv, no shell/fix/network/test execution, bounded subprocess and sanitized output. Exact one-file lint/format behavior and selected target verified. Non-Python approved documentation changes handled as explicit nonapplicable quality check, not Ruff PASS. PASS/FAIL/ERROR distinguish actual process/quality and Hook delivery; failure does not roll back writes. No direct reuse of M08 exact probe-content policy.

Fail-closed candidate Pre onFailure block requires installed version/effective schema and actual verification; missing capability => BLOCKED. Synthetic input checks, harmless actual out-of-scope proposal (attempt only; human denies ordinary permission if Hook does not block), actual successful approved implementation write + post feedback. No deliberate source corruption, no extra persistent fixture or new config. Synthetic checks not actual runtime evidence. No absolute race-proof or OS confinement claim. Handler/binary/config/hash trust, actual argv/trace, permission and file evidence separately verified. Exact policy and test cases in Step 03.

## 11. Testing and quality verification

| Test category | Required evidence |
|---|---|
| Domain | Both cancellation paths, empty DRAFT, repeated no-op, terminal mutations, confirmation invariants |
| Application | Transaction/load/persist/commit, rollback, no-op and preserved data |
| API | 200/404/409/422/503 applicable contracts, actual response/OpenAPI, read behavior and prior precedence |
| Migration | Actual populated upgrade, physical status/FK constraints, identities and snapshots, safe downgrade and guard |
| Concurrency | Independent connections, competing confirm/cancel and item mutation/cancel in both orders, cancel/cancel no-op |
| Regression | Actual accepted baseline tests, PRIMARY discount tests where applicable; no test weakening |

For confirm/cancel: if cancellation wins, later confirmation rejected; if confirmation wins, cancellation allowed and final CANCELLED with preserved items. For mutation/cancel: mutation wins → cancellation preserves updated items/totals; cancellation wins → valid mutation rejected. Two cancellations serialize, second no-op; use deterministic synchronization/actual connection observation, not timing assumption alone. Exact fixtures/counts Step 03. No invented historical count as baseline.

Reference CI checks from [application CI](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/.github/workflows/ci.yaml):

```powershell
uv lock --check
uv run --locked ruff check .
uv run --locked ruff format --check .
uv run --locked mypy app
uv run --locked pytest --cov=app --cov-report=term-missing -q
```

Reference only; human verifies installed uv offline/no-sync behavior and prepares exact safe execution commands before approval. --locked alone does not prohibit dependency sync/network. Targeted tests before full regression; actual lock and dependency integrity, exits, counts, failures and coverage recorded. No automatic formatting/fix, test weakening or hidden retry. Coverage not sole correctness evidence. Actual test artifacts external or approved temporary paths; original protected inventory preserved.

## 12. Skills and specialized Subagent reviews

Reuse [M07 LAB Skill](../module-07/LAB.md) and [M06 reviewer definitions](../module-06/LAB.md) unchanged. `disable-model-invocation: true`; explicit human slash invocation and actual role-specific approved task record.

| Prompt | Exact Skill invocation | Named reviewer |
|---|---|---|
| P08-A | /order-engineering-review architecture | architecture-reviewer |
| P08-B | /order-engineering-review security | security-reviewer |
| P08-C | /order-engineering-review test | test-reviewer |

Three separate fresh read-only review sessions, actual Skill origin, shared checklist read for each; test-evidence.md only test mode. Actual prior accepted M06 context and M10 applicable BR/scope, sanitized evidence and exact role-specific read allowlist. No previous reviewer findings in later reviewer task; independent source inspection of same verified snapshot. Actual named child identity and complete output, no role simulation/nested delegation. No shell, tests, Write/Edit, report files, MCP, Git mutation or self-acceptance.

Finding contract: Finding ID, Reviewer, Review scope, Severity, Classification, Evidence, Observation, Impact, Recommendation, Verification status. Primary verifies actual findings independently; no manufactured issue quota. Blocking verified/unresolved relevant findings must be resolved via separate G2/G3 correction, targeted + full re-verification and affected reviewers rerun on changed snapshot. No auto-fix by reviewer; partial/cancelled run not COMPLETE. G5 not authorized inside Skill; separate human P10 authority only.

## 13. LAB 10 — Order Cancellation Feature

### 13.1 Mandatory workflow

Ten stages, twelve structured prompts. P08 divided into three separate reviewer blocks; no additional stage.

| Prompt ID | Responsibility |
|---|---|
| D02-M10-P01 | Baseline Investigation & M09 Handoff |
| D02-M10-P02 | MCP Requirement Retrieval & Assessment |
| D02-M10-P03 | Business Rules, Architecture & G2 Planning |
| D02-M10-P04 | Feature-specific Hook Setup & Verification |
| D02-M10-P05 | Controlled Feature Implementation |
| D02-M10-P06 | Targeted Tests, Migration & Concurrency |
| D02-M10-P07 | Full Regression & Quality Verification |
| D02-M10-P08-A | Architecture Review |
| D02-M10-P08-B | Security Review |
| D02-M10-P08-C | Test Review |
| D02-M10-P09 | Evidence Aggregation & Human Acceptance |
| D02-M10-P10 | Controlled Git Delivery |

P04 setup/verification separated from feature writes; P06 migration/concurrency tests human-controlled; P07 full regression; P09 evaluates all actual evidence; P10 only after actual G4 and distinct G5. Step 03 detailed nine-section LAB, Step 04 seven-field structured prompts.

### 13.2 Acceptance Criteria

Exact 32 criteria from approved Step 01. Expected conditions, not actual results.

| ID | Acceptance Criterion |
|---|---|
| AC-01 | Application baseline and usage permission verified |
| AC-02 | Actual accepted M09 handoff verified |
| AC-03 | Seventeen previous configuration files recorded and preserved |
| AC-04 | Actual installed environment and baseline quality results verified |
| AC-05 | Actual authorized MCP requirement retrieval and provenance verified |
| AC-06 | MCP requirement session closed and deactivated |
| AC-07 | Exact business rules and API contract approved |
| AC-08 | Exact architecture, migration, file scope and test plan approved through G2 |
| AC-09 | Only two approved new Hook configuration files created |
| AC-10 | Hook input validation, path policy and execution boundaries verified |
| AC-11 | Actual PreToolUse protection verified |
| AC-12 | Actual PostToolUse quality feedback verified |
| AC-13 | Order Cancellation domain behavior implemented |
| AC-14 | All approved state transitions verified |
| AC-15 | Repeated cancellation idempotency verified |
| AC-16 | Cancelled order mutation and deletion protection verified |
| AC-17 | Order identity, item identity and monetary integrity preserved |
| AC-18 | Existing discount functionality preserved where applicable |
| AC-19 | Application service and transaction boundaries verified |
| AC-20 | Cancellation endpoint and HTTP error contract verified |
| AC-21 | New migration and ORM schema compatibility verified |
| AC-22 | Populated database migration and foreign-key integrity verified |
| AC-23 | Safe downgrade and cancelled-order downgrade rejection verified |
| AC-24 | Cancellation concurrency behavior verified |
| AC-25 | Targeted tests and full regression suite successfully verified |
| AC-26 | Ruff, formatting, mypy and dependency integrity checks verified |
| AC-27 | Actual Architecture, Security and Test reviewer invocations recorded |
| AC-28 | Review findings evaluated and blocking findings resolved |
| AC-29 | Final source diff, nineteen-file configuration manifest and deactivation verified |
| AC-30 | No unauthorized mutation, external operation or Git delivery |
| AC-31 | Final engineering evidence and actual G4 human decision recorded |
| AC-32 | Separately authorized local Git commit and final delivery integrity verified |

AC-18 PRIMARY actual discount preservation; FALLBACK N/A only with actual evidence discount absent and explicit reason, not discount PASS. AC-32 local delivery is required for complete capstone delivery but cannot override G5; if human declines, record actual no-commit evidence, feature G4 separately, delivery NOT AUTHORIZED and capstone delivery incomplete. No mandatory criterion waived. No blanket N/A for missing evidence.

### 13.3 Non-Goals and optional demonstration

No payments, refunds, inventory adjustments, shipping cancellation, production authentication, distributed transactions, new database or architecture redesign. No real data, remote production actions, automatic push/PR/merge, new MCP server/Skill/agent definitions or general purpose security sandbox. Remote delivery optional theory/discussion; actual push, PR, merge each requires separate human authorization beyond mandatory local commit. Optional discussion cannot replace required evidence.

## 14. Configuration lifecycle and final integrity

| Group | Count |
|---|---:|
| M04 project instructions | 6 |
| M06 Subagents | 3 |
| M07 Skill/resources | 3 |
| M08 Hooks | 2 |
| M09 MCP | 3 |
| M10 delivery Hooks | 2 |
| Total | 19 |

Exact candidate manifest (first 17 unchanged, last 2 create-only and retained):

| Path | Origin |
|---|---|
| `CLAUDE.md` | M04 |
| `.claude/rules/domain.md` | M04 |
| `.claude/rules/application.md` | M04 |
| `.claude/rules/api.md` | M04 |
| `.claude/rules/testing.md` | M04 |
| `.claude/settings.json` | M04 |
| `.claude/agents/architecture-reviewer.md` | M06 |
| `.claude/agents/security-reviewer.md` | M06 |
| `.claude/agents/test-reviewer.md` | M06 |
| `.claude/skills/order-engineering-review/SKILL.md` | M07 |
| `.claude/skills/order-engineering-review/references/review-checklist.md` | M07 |
| `.claude/skills/order-engineering-review/references/test-evidence.md` | M07 |
| `.claude/hooks/m08-settings.json` | M08 |
| `.claude/hooks/engineering_gate.py` | M08 |
| `.claude/mcp/m09-config.json` | M09 |
| `.claude/mcp/ticket_server.py` | M09 |
| `.claude/mcp/fixtures/engineering_tickets.json` | M09 |
| `.claude/hooks/m10-settings.json` | M10 |
| `.claude/hooks/m10_delivery_gate.py` | M10 |

Nineteen intentionally untracked/not ignored local config files, outside feature commit. Preserve prior protected untracked/ignored files and hashes, original branch/root/index and unrelated tracked content. Before G4 compare actual approved app diff and exact path allowlist; no unintended application/dependency/CI changes, no M08 temporary fixtures, no active MCP process or M10 Hook session. Actual process deactivation and effective capability state separate from config presence.

Final hashes do not establish absence of transient side effects; use actual relevant Tool/Hook/process records and observation limitations. Human evidence outside repository, not committed. Retained settings not automatically loaded after LAB.

## 15. Evidence, G4 and controlled Git delivery

| Evidence group | Actual record required |
|---|---|
| Baseline | Authorized selected ref/root/branch, original inventory, inherited M09 handoff |
| Requirements | Actual authorized MCP result, provenance/digest, closed session, human-approved BR/API |
| Scope | G2 exact migration/test/path/permission plan, two Hook setup hashes, actual controls |
| Execution | Actual approved writes, Pre denial, Post feedback, target checks and diff |
| Verification | Actual baseline/target/full commands, tests, migration and concurrency records |
| Review | Three actual Skill/reviewer runs, findings and verification decisions |
| Integrity | Actual nineteen-file manifest, protected inventory, process/session closure |
| Acceptance | Actual 32 AC status/evidence, remaining risks, G4 human decision |
| Delivery | Separate G5 authorization, exact staged paths/diff, verified local commit and final status |

Status: PASS sufficient actual evidence; FAIL observed violation; BLOCKED missing prerequisite/access/observation; N/A only genuinely nonapplicable with reason. AC-01–30 sufficient → READY FOR HUMAN ACCEPTANCE; AC-31 actual engineering report and separate G4 decision; AC-32 distinct G5 execution. Actual human rejection not overridden. No success claim from expected outputs.

Human G5 only on approved disposable branch with exact accepted diff/hash, original HEAD and clean intended index; inspect Git hooks/config behavior and protected inventory before staging. Stage only explicitly approved app paths (no git add .), compare staged diff with accepted snapshot, no inherited configuration/staged secret/evidence. Separate one local commit, verify actual parent, changed paths, tree, final branch/HEAD/status and unchanged nineteen local config hashes. If hooks mutate content or fail, stop and preserve evidence; no bypass. No push, PR, merge, tag, force or branch mutation without separate approval. No model Git mutation.

## 16. Risks, recovery and Definition of Done

| Risk | Safe response |
|---|---|
| Missing actual accepted M09/usage | BLOCKED; no direct pinned bypass |
| SDK/permission/origin mismatch | Stop; separately approved correction, no automatic retry or fallback |
| Hook failure or missing effective controls | Stop; no broader grants or fail-open implementation |
| Migration parent or FK safety uncertain | Stop before schema mutation; separately approved populated rehearsal |
| Baseline or regression failure | Preserve actual results; do not weaken tests |
| Reviewer blocking finding | Separate approved correction and re-verification |
| Unexpected app/config/protected mutation | Preserve evidence, stop; separate targeted recovery |
| G4 pending / G5 denied | No delivery; actual status and no-commit evidence |
| Actual environment unavailable | Theory/illustrative walkthrough only, verified sanitized rehearsal only if actually available |

No automatic reset, clean, stash, checkout, recursive delete, broad process kill, automatic retry, sync, refactor or commit. Only proven LAB-owned paths/processes and separately approved recovery. Actual baseline tests, isolated SDK environment, candidate Hook handler, migration feasibility, concurrency tests, technical rehearsal and visual acceptance pending. No verified fallback recording yet.

Final capstone accepted feature: actual approved BR, scoped implementation, all applicable technical AC, complete verification/review/integrity, actual G4. Complete local delivery additionally requires actual separate G5 and verified local commit (AC-32). Content closure does not imply feature or training runtime acceptance.

## 17. Modül özeti ve presentation plan

Approved 24-slide structure (Step 06):

| Slide | Title |
|---:|---|
| 01 | Integrated Agentic Software Engineering Project |
| 02 | Learning Objectives |
| 03 | From Individual Capabilities to Integrated Delivery |
| 04 | Capstone Project Architecture |
| 05 | Baseline & M09 Handoff |
| 06 | External Requirement Retrieval |
| 07 | Requirement Engineering |
| 08 | Order Cancellation Business Rules |
| 09 | Order State Machine |
| 10 | API Contract Design |
| 11 | Domain-driven Implementation |
| 12 | Application & Transaction Boundaries |
| 13 | Database Migration Strategy |
| 14 | Context & Permission Management |
| 15 | Feature-specific Hooks |
| 16 | Human Approval Gates |
| 17 | Controlled Feature Implementation |
| 18 | Testing Strategy |
| 19 | Migration & Concurrency Verification |
| 20 | Regression & Quality Gates |
| 21 | Skills & Specialized Subagent Reviews |
| 22 | Controlled Git Delivery |
| 23 | LAB 10 — Order Cancellation Feature |
| 24 | Final Definition of Done |

M10: 18 BR, 10 stages, 12 structured prompts, 32 AC, 2 new Hook files, 3 named reviewers, 1 Skill, 1 retained MCP Server, 19 final local configuration paths, 24 slides. Local commit separately approved. No feature implementation performed in training README development.

## Kaynaklar

- [Training standards](../../TRAINING-STANDARDS.md)
- [M05 LAB](../../day-1/module-05/LAB.md)
- [M06 LAB](../module-06/LAB.md)
- [M07 LAB](../module-07/LAB.md)
- [M08 LAB](../module-08/LAB.md)
- [M09 LAB](../module-09/LAB.md)
- [M09 Expected Outputs](../module-09/EXPECTED-OUTPUTS.md)
- [Application pinned source](https://github.com/Burakkylmz/order-management-api/tree/17ce10a712f7e8088f87b9e52c97c6e714f33855)
- [Application migration environment](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/migrations/env.py)
- [Application concurrency tests](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/tests/application/test_order_concurrency.py)
- [Application migration tests](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/tests/infrastructure/test_migration.py)

## Geliştirme durumu

| Materyal / stage | Durum |
|---|---|
| Step 01 — Module Design & Scope | Approved training design |
| Step 02 — README.md | Hazır |
| Step 03 — LAB.md | Pending |
| Step 04 — PROMPTS.md | Pending |
| Step 05 — EXPECTED-OUTPUTS.md | Pending |
| Step 06 — PRESENTATION.pptx | Pending |
| Step 07 — INSTRUCTOR-GUIDE.md | Pending |
| Step 08 — Cross-document review & navigation | Pending |

**Content development: IN PROGRESS. Technical rehearsal: PENDING. M09 runtime handoff: NOT READY.** Actual usage permission, baseline environment, M09 acceptance, MCP retrieval, business/G2 approval, exact Hook candidate implementation, migration safety, application execution, test/review evidence, deactivation, G4 and G5 pending. No application files changed or commands executed in this documentation stage.
