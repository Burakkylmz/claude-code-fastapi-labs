# LAB 05 — Controlled Feature Development

| Bilgi | Değer |
|---|---|
| Modül | [M05 — Agentic Software Engineering Workflow](README.md) |
| Application repository | [order-management-api](https://github.com/Burakkylmz/order-management-api) |
| Senaryo | Order Discount Management |
| Mode | Plan → Manual → Plan |
| Değişiklik kapsamı | Onaylı feature, migration, tests ve ilgili documentation |
| Delivery | Ayrı G5 insan onayıyla local commit; remote push yok |

## 1. Amaç ve Öğrenme Hedefleri

Bu LAB, M01–M04 kazanımlarını ilk gerçek feature development sürecinde birleştirir. Katılımcı business requirement'ı ölçülebilir behavior'a dönüştürür, repository impact'ini araştırır, exact file allowlist ve migration/test planını insan onayına sunar, approved scope içinde implementation ve verification yapar. Read-only review, human acceptance ve Git delivery ayrı kararlardır.

Başarı yalnız çalışan endpoint değildir. Domain invariants, database integrity, API compatibility, test evidence, M04 instruction integrity ve approval boundaries birlikte değerlendirilir.

## 2. Senaryo

Retail order management ekibi, DRAFT order'lar için tek bir yüzde bazlı discount eklemek ister. Discount, order-level subtotal üzerinden hesaplanır ve order confirmation öncesinde değiştirilebilir. Item fiyatları, existing state protection ve transaction model korunur.

### 2.1 Reference application

İçerik referansı: [17ce10a712f7e8088f87b9e52c97c6e714f33855](https://github.com/Burakkylmz/order-management-api/tree/17ce10a712f7e8088f87b9e52c97c6e714f33855).

Mevcut Order.calculate_total, item subtotals toplamını döndürür. OrderModel total_amount_minor saklar; mapper order'ı item state üzerinden restore eder. OrderService write Unit of Work ile explicit commit yapar. API strict RequestModel ve decimal-string MoneyOutput kullanır. Migration revision 0001 mevcut schema'dır. Discount feature referans tree'de yoktur. Bunlar source observations'dır; actual run değildir.

### 2.2 Business requirements

BR kimlikleri bu LAB'a aittir; application Phase 1 dokümanlarındaki aynı numaralı BR'lerle otomatik eşleştirilmez.

| ID | Requirement |
|---|---|
| BR-01 | Her order bir discount_percentage değerine sahip olur. |
| BR-02 | Default discount 0'dır. |
| BR-03 | Yalnız 0–20 arası integer kabul edilir; bool, float, string ve null kabul edilmez. |
| BR-04 | Discount yalnız DRAFT order üzerinde değiştirilebilir. |
| BR-05 | 0 değeri discount'u kaldırır. |
| BR-06 | Discount amount current item subtotal toplamından hesaplanır. |
| BR-07 | Item quantity, ekleme ve silme işlemleri derived totals'ı günceller. |
| BR-08 | Captured item unit price ve item subtotals korunur; discount item price'ı değiştirmez. |
| BR-09 | CONFIRMED order üzerinde discount mutation reddedilir; aynı değer de istisna değildir. |
| BR-10 | Discount percentage persistence reload sonrasında korunur. |
| BR-11 | Existing orders migration sonrasında 0% discount alır. |
| BR-12 | Client calculated money fields'ı doğrudan belirleyemez. |
| BR-13 | DRAFT order'da aynı discount percentage tekrarı no-op'tur; updated_at değişmez. |

### 2.3 Clarified behavior contract

- Empty draft order discount taşıyabilir. Üç monetary değer 0.00 olur; confirmation yine reddedilir.
- Discount aynı DRAFT değerine set edilirse no-op; farklı percentage, net total değişmese bile persisted state ve updated_at değişikliğidir.
- CONFIRMED order için aynı percentage dahil hiçbir discount update kabul edilmez.
- 0 discount kaldırma operation'ıdır. Ayrı delete endpoint yoktur.
- Item ekleme, quantity update ve item silme sonrası discount amount yeniden hesaplanır; son item silinince percentage korunur, monetary değerler 0.00 olur.
- Item price snapshot, item identity, product price, item-level subtotal formula ve existing confirmation/deletion rules korunur.
- Valid API body/path ile missing order 404, confirmed order 409. Invalid body/path önce 422; direct domain/application girişleri de strict integer validation'dan kaçamaz.
- Mevcut test ve docs'ta Phase 1 gross total semantics değiştirilmesi gereken yerde yalnız bu feature için açıkça revize edilir.

20% sınırı, integer type ve ROUND_HALF_UP business scenario kararlarıdır; G2 ile exact scope onaylanır.

### 2.4 Monetary reference

```text
subtotal_amount = sum(item.subtotal)
discount_amount = round_half_up(subtotal_amount * discount_percentage / 100, 2)
total_amount = subtotal_amount - discount_amount
```

Decimal ve açık ROUND_HALF_UP kullanılır. Rounding order level'da yalnız bir kez, discount amount üzerinde uygulanır. Existing price validation ve exact minor-unit mapper değiştirilmez. Floating-point arithmetic, item discount allocation ve tax yoktur.

| Case | Subtotal (TRY) | Percentage | Discount amount | Net total |
|---|---:|---:|---:|---:|
| M01 | 1000.00 | 0 | 0.00 | 1000.00 |
| M02 | 1000.00 | 10 | 100.00 | 900.00 |
| M03 | 1500.00 | 15 | 225.00 | 1275.00 |
| M04 | 999.99 | 20 | 200.00 | 799.99 |
| M05 | 0.05 | 10 | 0.01 | 0.04 |
| M06 | 0.00 | 20 | 0.00 | 0.00 |
| M07 | 0.04 | 10 | 0.00 | 0.04 |
| M08 | 0.10 | 5 | 0.01 | 0.09 |
| M09 | 999999990000.00 | 20 | 199999998000.00 | 799999992000.00 |

M09 mevcut safety limit'lerinin theoretical maximum subtotal örneğidir: 100 distinct item × 10000 quantity × 999999.99 TRY. Yeni limit veya float kullanılmaz. M08 order-level rounding örneği: iki farklı item, her biri 0.05 TRY; toplam discount 0.01, item-level rounding yapılmaz. Bunlar expected mathematical results, execution evidence değildir.

### 2.5 API contract

```http
PUT /api/v1/orders/{order_id}/discount
```

```json
{
  "discount_percentage": 10
}
```

Strict request yalnız discount_percentage alanını kabul eder. JSON integer 0–20; bool, float (10.0 dahil), numeric string, null, missing/extra field ve out-of-range değerler reddedilir.

Temsili successful detail response:

```json
{
  "id": 1,
  "customer_id": 1,
  "status": "DRAFT",
  "subtotal_amount": "1500.00",
  "discount_percentage": 10,
  "discount_amount": "150.00",
  "total_amount": "1350.00",
  "created_at": "2026-01-01T10:00:00Z",
  "updated_at": "2026-01-01T11:00:00Z",
  "items": [
    {
      "id": 1,
      "order_id": 1,
      "product_id": 5,
      "quantity": 3,
      "unit_price": "500.00",
      "subtotal": "1500.00"
    }
  ]
}
```

| Scenario | HTTP | Error code |
|---|---:|---|
| Valid update, 0 removal, same DRAFT value | 200 | — |
| Valid request, unknown order | 404 | ORDER_NOT_FOUND |
| Valid request, CONFIRMED order | 409 | ORDER_ALREADY_CONFIRMED |
| Invalid path/body/type/range/extra field | 422 | VALIDATION_ERROR |

Existing database busy/internal error mapping korunur. OrderSummaryResponse ve OrderDetailResponse yeni order-level alanları tutarlı biçimde taşır. List response items içermez; detail/confirm içerir. Existing create/update request'leri discount veya calculated fields kabul edecek şekilde genişletilmez. Item API response değişmez.

Reference 21 business operations'a yalnız bir PUT endpoint eklenir; beklenen 22 business operations. tests/presentation/test_system_api.py exact endpoint set'i ve count'u kontrol eder; bu onaylı delta için set/count ve ilgili schema tests güncellenir, no-unapproved-endpoints assertion korunur. tests/presentation/test_orders_api.py exact create response'a yeni alanlar eklenir; mevcut assertions kaldırılmaz.

API total_amount artık net total anlamına gelir. Bu semantic compatibility change G2'de explicit kabul edilmelidir. Production versioning rollout bu LAB kapsamı dışıdır.

## 3. Ön Koşullar ve Başlangıç Durumu

### 3.1 Verified M04 handoff

- [M01](../module-01/README.md)–[M04](../module-04/README.md) kavramları ve [M04 handoff](../module-04/LAB.md) tamamlanmış olmalıdır.
- Application usage/modification permission, onaylı disposable clone, actual ref, Python >=3.14, uv, Git, Claude Code CLI ve Manual/Plan Mode hazırlanır. Pinned reference README LICENSE olmadığını belirtir; public repo kullanma yetkisi varsayılmaz.
- M04 G4 evidence ve ayrı insan kabulü, original HEAD/branch/Tracked SHA-256 manifest ve approved six-file manifest gerçek kayıttan doğrulanır.
- M04 files: CLAUDE.md, .claude/rules/domain.md, application.md, api.md, testing.md, .claude/settings.json. Bu dört kısa rule adı aynı .claude/rules/ dizinindedir.
- Bu altı file untracked kalır. Staged diff boş, tracked source bytes original manifest ile eşleşir. Başka untracked/ignored artifacts yalnız insan tarafından önceden tanımlanmış disposable tool cache inventory ile açıklanabilir.
- M03 policy ve fixtures, personal/local settings, secrets, links/junctions veya başka user files taşınmaz. Unexpected path varsa durulur.
- M04 fallback yalnız rehearsal'da doğrulanmış exact content/hash ve insan kabulüyle yeniden kurulabilir. Henüz hazır kabul edilmez.

### 3.2 Baseline — insan terminali

```powershell
git rev-parse --show-toplevel
git rev-parse HEAD
git branch --show-current
git status --short --untracked-files=all
git diff --stat
git diff --cached --stat
git ls-files --others --ignored --exclude-standard
claude --version
uv --version
```

Aynı insan terminalinde baseline tracked manifest ve protected six-file manifest ölçülür:

```powershell
$trackedPaths = @(git -c core.quotePath=false ls-files)
$trackedBaseline = @($trackedPaths | ForEach-Object {
    if (-not (Test-Path -LiteralPath $_ -PathType Leaf)) {
        throw "Missing tracked file: $_"
    }
    "$_|$((Get-FileHash -LiteralPath $_ -Algorithm SHA256).Hash)"
})
$m04Paths = @(
    'CLAUDE.md',
    '.claude/rules/domain.md',
    '.claude/rules/application.md',
    '.claude/rules/api.md',
    '.claude/rules/testing.md',
    '.claude/settings.json'
)
$m04Baseline = @($m04Paths | ForEach-Object {
    if (-not (Test-Path -LiteralPath $_ -PathType Leaf)) {
        throw "Missing M04 file: $_"
    }
    "$_|$((Get-FileHash -LiteralPath $_ -Algorithm SHA256).Hash)"
})
```

Manifest M04 approved handoff ile karşılaştırılır. Human records repository dışında saklanır. Detached HEAD ise branch çıktısı boş olabilir; G5 local commit hedefi için insan onaylı disposable branch başlangıçta hazırlanır ve kaydedilir. Başlangıç branch/ref beklenmiyorsa sessizce checkout yapılmaz.

### 3.3 Baseline quality verification

P01 öncesinde ayrı insan authorization ile mevcut environment ve tests/conftest.py izolasyonu incelenir. Reference fixture her test için tmp_path altında SQLite database oluşturur, OMA_DATABASE__URL override uygular ve explicit Alembic config kullanır. FakeClock deterministic timestamps sağlar. Test'ler default data/ database'ine bağlanmamalıdır.

Mevcut environment önceden kurulmuş olmalıdır. Aşağıdaki offline/no-sync komut formu kullanılan uv sürümünde rehearsal ile doğrulanır; environment yoksa install/sync yapmadan durulur.

```bash
uv --offline lock --check
uv --offline run --locked --no-sync ruff check .
uv --offline run --locked --no-sync ruff format --check .
uv --offline run --locked --no-sync mypy app
uv --offline run --locked --no-sync pytest --collect-only -q
uv --offline run --locked --no-sync pytest -q
```

Actual command, exit code, collected test identifiers/count, pass/fail/skip ve baseline warning'ler kaydedilir. --no-sync mevcut environment'ın doğruluğunu tek başına kanıtlamaz; environment readiness önceden kontrol edilir. README'deki 447 historical count otomatik kabul edilmez. Baseline failure varsa feature implementation başlatılmaz; ayrı insan kararıyla baseline sorunu ele alınır.

Python/pytest/Ruff/mypy caches yalnız önceden approved disposable ignored artifacts olarak kaydedilebilir. New database files yalnız test temporary locations; source repo içine database veya evidence report yazılmaz. Beklenmeyen artifacts korunur ve incelenir; otomatik cleanup yoktur.

## 4. Kapsam

### 4.1 Candidate impact inventory (G2 öncesi)

Bu liste investigation reference'tır; file authorization değildir. P02 actual path/symbol evidence, P03 exact create/modify list ve gerekçeyi verir. G2 insan onayı yalnız exact final allowlist'i yetkilendirir.

| Alan | Candidate paths |
|---|---|
| Domain | app/domain/entities/order.py; app/domain/validation.py (gerekirse) |
| Application | app/application/services/order_service.py; app/application/dto/order_dto.py |
| Infrastructure | app/infrastructure/persistence/models/order_model.py; app/infrastructure/persistence/mappers/order_mapper.py |
| Presentation | app/presentation/api/schemas/order_schema.py; app/presentation/api/routers/orders.py |
| Migration | migrations/versions/0002_order_discount.py (proposed exact new path; revision ID ve parent G2'de doğrulanır) |
| Domain tests | tests/domain/test_order.py; tests/domain/test_limits.py veya ilgili new focused test |
| Application tests | tests/application/test_order_service.py; tests/application/test_order_concurrency.py; tests/application/test_dtos.py (gerekiyorsa) |
| Infrastructure tests | tests/infrastructure/test_mappers.py; tests/infrastructure/test_repositories.py; tests/infrastructure/test_migration.py |
| Presentation tests | tests/presentation/test_orders_api.py; tests/presentation/test_system_api.py; contract'ı doğrudan etkileyen diğer testler ancak gerekçeli onayla |
| Documentation | README.md; CHANGELOG.md; docs/functional-requirements.md; docs/technical-requirements.md; docs/architecture.md; docs/decisions.md; diğer directly affected Phase 1 documents yalnız gerekçeli onayla |

docs/decisions.md DEC-009 Phase 1/Phase 2 ayrımını kaydeder. Training feature Phase 1 baseline'ı sessizce yeniden yazmaz; approved extension ve superseded/extended behavior açıkça belgelenir. Endpoint count, money semantics ve affected examples güncellenir. Historical decision kayıtları silinmez.

Repository/UoW contracts, app/bootstrap.py, app/main.py, money_mapper, existing 0001 migration, existing DB engine, dependency/lock files, M04 six files, .gitignore, personal/local/managed settings, CI/config ve unrelated paths default protected. Core infrastructure veya contract değişikliği gerekli görünüyorsa dur ve scope/requirement review iste; korumayı otomatik gevşetme.

### 4.2 Non-Goals ve operation boundaries

Fixed discount, stacked discounts, coupon, tax, refund, cancellation, pricing framework, new architecture layers, new dependencies, authentication/authorization, external network/MCP/subagents, default/production database, unrelated refactoring, push/PR/merge kapsam dışı.

| Aşama | İzin |
|---|---|
| P01–P03 | Built-in read-only source inspection; plan chat içinde |
| P04 | G2 sonrası exact approved source/test/doc/migration file edits; verification commands yok |
| P05 | Ayrı insan onaylı exact test/quality commands; temporary synthetic DB ve önceden onaylı cache writes; source edit yok |
| P06/P07 | Read-only diff/source review ve delivery preparation; Git mutation yok |
| G5 | İnsan explicit approved paths staging ve tek local commit; hook behavior önceden kontrol edilmiş |
| Recovery | Ayrı insan kararı; ownership ve evidence preservation |

Tool permissions ayrı, task scope ayrı. Broad shell approval, bypass, persistent permission grant, dependency install, arbitrary scripts veya application startup yetkilendirilmez. İnsan Git commands ve hash checks yürütür. P05 shell için exact command ve çalışma dizini onaylanır; chaining veya shell redirection ile scope genişletilmez.

## 5. Uygulama Adımları

Prompt blocks [PROMPTS.md](PROMPTS.md) içinde yer alır. Aşağıdaki sequence, approval boundaries ve expected observations sabittir.

### 5.1 D01-M05-P01 — Requirement Engineering & Clarification

**Mode:** Plan. **Gate:** G1. **Öncelik:** Zorunlu.

BR-01–BR-13, clarified contract, rounding table ve API behavior incelenir. Agent functional/non-functional requirements, ambiguous decisions, compatibility risk ve acceptance mapping raporlar. Existing Phase 1 BR identifiers ile LAB BR identifiers karıştırılmaz.

İnsan proposed 20% cap, integer restriction, empty-draft behavior, ROUND_HALF_UP, no-op, confirmed protection, API semantic change ve safe downgrade policy'yi açıkça değerlendirir. Karar değişirse BR/AC ve expected examples yeniden onaylanır.

**Durma koşulu:** Requirements raporu; code, migration, plan artifact veya execution yok.

### 5.2 D01-M05-P02 — Repository Exploration & Impact Analysis

**Mode:** Plan. **Gate:** G1. **Öncelik:** Zorunlu.

Actual repository source, tests, docs, existing migrations ve M04 instructions üzerinden impact map çıkarılır. Agent domain calculation, strict input, DTO, mapper restore/new/update, timestamp tracking, API summary/detail, transaction locks, migration FK behavior ve existing contract tests'i incelemelidir.

Source evidence hedefleri: Order.calculate_total, Order._ensure_draft, OrderService.confirm_order ve write UoW usage, OrderDto.from_entity, order_mapper.to_entity/new_model/apply_changes, RequestModel, OrderSummaryResponse, OrderDetailResponse, migrations/env.py, revision 0001, tests/conftest.py, tests/presentation/test_system_api.py.

Expected output: exact paths/symbols, current vs. proposed behavior, candidate changes/protected paths, regression impact, unresolved migration risk. Existing endpoint count assertion 21 → proposed 22; existing exact response fields update edilmesi gereken noktalardır.

**Durma koşulu:** Read-only impact report, implementation yok.

### 5.3 D01-M05-P03 — Implementation Plan Development

**Mode:** Plan. **Gate:** G2 öncesi. **Öncelik:** Zorunlu.

Plan, BR/AC traceability, file-by-file create/modify rationale, architecture, API semantics, migration method, tests, commands, risks, recovery ve stop conditions içerir. Onay formu:

| Alan | İnsan tarafından onaylanacak değer |
|---|---|
| Application root/ref/branch ve M04 manifest | — |
| Business contract ve compatibility | — |
| Exact existing files to modify | — |
| Exact new files to create | — |
| Protected paths / prohibited operations | — |
| Migration ID/parent, upgrade ve downgrade strategy | — |
| Test fixtures, populated data, concurrency cases | — |
| P05 exact command allowlist / temporary artifacts | — |
| G2 human decision | — |

#### Migration plan — mandatory safeguards

Yeni revision 0001'i parent olarak alır (actual head doğrulanır); 0001 dosyası değiştirilmez. Yeni persisted field discount_percentage: integer, NOT NULL, default 0, inclusive range 0–20. SQLite affinity nedeniyle fractional values için yalnız range check yeterli değildir; önerilen physical check integer storage class ve range'i birlikte doğrular. Örneğin typeof(discount_percentage) = 'integer' ve range constraint; exact DDL ve ORM/migration matching G2'de onaylanır. SQL coercion ve storage-class check API lexical strictness ile aynı değildir.

Existing total_amount_minor net total olur. Subtotal ve discount amount bağımsız DB columns değildir. Mapper restore percentage'ı almalı; new/update paths percentage ve net total'ı doğru yazmalı. No-op detection yalnız net total'a bakamaz: empty order discount percentage değişikliği de gerçek state mutation'dır.

Önerilen upgrade, parent orders table recreation gerektirmeyen additive column DDL yaklaşımıdır. Actual SQLite/Alembic desteği plan/rehearsal ile doğrulanır. Batch recreate, orders → order_items ON DELETE CASCADE ilişkisi sebebiyle data-loss riski taşır. Foreign keys'i sessizce disable etme, existing rows'u delete/reinsert etme veya migration history'yi rewrite etme yoktur.

Önerilen downgrade policy: herhangi bir nonzero discount varsa migration downgrade açıkça reddedilir ve revision/schema/data değişmez; bütün discount'lar 0 ise reversible column removal, populated data preservation ve FK integrity test edilir. Existing head → base empty-database regression da korunur. Downgrade implementation'ın güvenli olduğu varsayılmaz. Parent table recreate veya FK disable gerektiren yaklaşım ortaya çıkarsa dur; ayrı review ve onay gerekir. Online/offline Alembic behavior farklı olabilir; offline SQL üretimi runtime nonzero guard'ını kanıtlamaz. Bu LAB'da yalnız online temporary database tests zorunludur; offline downgrade support iddia edilmez.

**G2 — Human Plan Approval:** Exact file allowlist, requirements, migration compatibility/downgrade, test data, command plan ve risk kabulü gerçek insan kararıyla kayıt altına alınır. G2 eksikse P04 başlamaz.

### 5.4 D01-M05-P04 — Controlled Feature Implementation

**Mode:** Manual (default). **Gate:** G3. **Öncelik:** Zorunlu.

İnsan onaylı exact plan ve allowlist agent'a verilir. Agent small coherent changes ile domain → application → persistence/migration → API → tests/docs sırasını veya onaylı eşdeğer sırayı uygular.

```mermaid
flowchart TD
    G["Approved G2 plan"] --> D["Domain behavior"]
    D --> A["Application use case and DTO"]
    A --> I["Persistence and migration"]
    I --> P["API contract"]
    P --> T["Tests and documentation"]
    T --> H["Human diff / scope checkpoint"]
```

Gerekli code implementation, test definitions ve documentation writes yalnız approved paths'te yapılır. No shell execution, test run, real migration veya Git mutation. Yeni ihtiyaç ortaya çıkarsa stop ve revised plan. M04 root ve scoped instructions byte-level korunur.

**Checkpoint:** İnsan git status, tracked diff, new-file content ve actual tool operations üzerinden exact allowlist'i kontrol eder. New untracked migration/test dosyaları git diff'te görünmeyebilir; ayrı content review yapılır.

**Durma koşulu:** Implementation report, changed paths, known risks ve P05 verification request. Test başarı iddiası yok.

### 5.5 D01-M05-P05 — Testing & Quality Gate Verification

**Mode:** Manual. **Gate:** G3 sonrası ayrı verification authorization. **Öncelik:** Zorunlu.

İnsan P04 actual changes ve G2 verification command allowlist'i doğrular. P05 yalnız onaylı commands yürütür; source/test/doc/config edit etmez. Test isolation, temporary DB URL, existing fixtures, offline/no-sync environment tekrar kontrol edilir.

#### Targeted execution

Candidate reference paths için örnek command (actual approved test list G2'de kesinleşir):

```bash
uv --offline run --locked --no-sync pytest -q tests/domain/test_order.py tests/domain/test_limits.py
uv --offline run --locked --no-sync pytest -q tests/application/test_order_service.py tests/application/test_dtos.py tests/application/test_order_concurrency.py
uv --offline run --locked --no-sync pytest -q tests/infrastructure/test_mappers.py tests/infrastructure/test_repositories.py tests/infrastructure/test_migration.py
uv --offline run --locked --no-sync pytest -q tests/presentation/test_orders_api.py tests/presentation/test_system_api.py
```

New focused test paths exact approval ile eklenir. Her command, actual exit code ve outputs kaydedilir. İlk failure'da dur, evidence koru ve correction review iste; sonraki gate otomatik başlamaz.

#### Functional test matrix

| ID | Scenario | Expected evidence |
|---|---|---|
| T01 | New draft, default | 0%, zero amounts, valid initial state |
| T02 | Valid percentage 0/1/20 | Strict integer boundary accepted |
| T03 | -1, 21, bool, float, Decimal/string/null gibi invalid direct domain inputs | Rejected, no state mutation |
| T04 | M01–M09 monetary examples | Exact Decimal, one order-level half-up rounding |
| T05 | Item add, quantity update, remove, last item removal | Derived totals recalculated; percentage retained |
| T06 | Product price changes after adding item | Captured item price/identity unchanged |
| T07 | 0 removes discount | Gross and net equal; discount 0.00 |
| T08 | Same DRAFT percentage; FakeClock advanced | No-op, unchanged updated_at |
| T09 | Different percentage on empty draft; FakeClock advanced | New percentage persists, amounts zero, timestamp changes |
| T10 | Confirmed order: same/different percentage | Rejected, unchanged state/timestamps/items |
| T11 | Empty discounted draft confirmation | Existing rejection, no mutation |
| T12 | Missing order and rejected service operation | Expected error; no committed side effects |
| T13 | Save/reload via independent UoW | Percentage, amounts, identities and actual net minor units |
| T14 | API valid update, remove, no-op | HTTP 200; exact response fields |
| T15 | API invalid integer/range/body/path/extra/calculated fields | 422 VALIDATION_ERROR; state unchanged |
| T16 | API missing valid order id and confirmed valid request | 404 / 409 expected error codes |
| T17 | API invalid body + missing/confirmed order | 422 precedes service lookup/state check |
| T18 | Create/list/get/update/confirm consistency; item response unchanged | Summary/detail schema, decimal strings, zero compatibility |
| T19 | OpenAPI approved endpoint set | 22 business operations; exactly one new PUT; no other additions |
| T20 | Transaction rollback / failed write | Previous percentage, stored net total, item state unchanged |
| T21 | Independent connections: confirm first / discount first | Confirm-first rejects update; discount-first confirmation sees accepted discount |
| T22 | Independent connections: item change and discount both orders | Final percentage, items and totals consistent; no lost updates |

Existing concurrency test uses independent engines and SQLite write lock. New tests must establish operation ordering and check final persisted state. No unbounded sleep-based assumption; existing synchronization style reviewed and actual lock behavior observed. No external database.

#### Populated migration verification

Migration tests start from revision 0001 using explicit temporary database URL, not migrated_engine fixture that already upgrades to head. Seed old schema with synthetic SQL/fixtures compatible with 0001; new ORM model is not assumed usable on old schema.

Minimum fixture contains an empty DRAFT, a DRAFT with items, a CONFIRMED order with items, referenced customers/products, distinct item ids and captured prices, nonzero subtotal/totals, known timestamps. Record row contents and relevant schema/index/FK metadata before upgrade.

| ID | Scenario | Required evidence |
|---|---|---|
| MGT-01 | 0001 populated → new head | Revision advances; all old customers/products/orders/items preserved; percentages 0; totals/timestamps/ids unchanged |
| MGT-02 | Fresh upgrade from base | Four business tables, new column, constraints, expected head |
| MGT-03 | Schema integrity | ORM/migration comparison; FK check returns no violations; indexes, UNIQUE, CHECK and ON DELETE actions preserved |
| MGT-04 | Physical percentage constraint | NULL, negative, >20 and fractional stored values rejected; synthetic direct SQL only inside authorized test |
| MGT-05 | Save nonzero discount and reload | Actual net minor units and domain derived amounts consistent |
| MGT-06 | Populated all-zero downgrade → 0001 | Old schema restored; row/relationship/identity/timestamp preservation; re-upgrade works |
| MGT-07 | Nonzero discount downgrade attempt | Explicit rejection; same head/schema/rows/percentage/net totals and FK integrity |
| MGT-08 | Existing downgrade base regression on empty DB | Existing behavior preserved; no default DB use |

Test fixture isolation, explicit revision target, foreign_keys setting and actual FK checks recorded. Destructive real migration, default database or permission weakening is not allowed. If safe downgrade method cannot be verified, AC-14 remains FAIL/BLOCKED, not waived as success.

#### Full regression and static quality gates

Only after targeted success and human verification checkpoint:

```bash
uv --offline lock --check
uv --offline run --locked --no-sync ruff check .
uv --offline run --locked --no-sync ruff format --check .
uv --offline run --locked --no-sync mypy app
uv --offline run --locked --no-sync pytest --collect-only -q
uv --offline run --locked --no-sync pytest -q
```

Compare actual collected identifiers and count against baseline. Existing approved contract tests may be renamed (e.g. endpoint count 21 → 22) or assertions extended; maintain explicit old→new mapping with reason and coverage. New test count alone does not prove preservation. No silent deletion, xfail/skip addition, weakened assertion or fixture isolation bypass. Lock file remains unchanged.

**Durma koşulu:** Actual command report and failures/uncertainties; no self-correction.

### 5.6 D01-M05-P06 — Code Review & Acceptance Evaluation

**Mode:** Plan. **Gate:** G4 insan review. **Öncelik:** Zorunlu.

Review approved BR, AC, G2 plan, changed files including untracked new code, actual test outputs ve migration evidence üzerinden read-only yapılır. Yeni session kullanılabilir; actual context, approval ve diff insan tarafından sağlanır. Agent kendi previous summary'sini evidence yerine kullanmaz.

| Review area | Required question |
|---|---|
| Correctness | Strict input, rounding, no-op, confirmed protection doğru mu? |
| Architecture | Domain calculation ve Application UoW sınırı korunmuş mu? |
| Compatibility | Exact response/OpenAPI delta ve docs onaylı mı? |
| Data integrity | Populated migration, FK/indexes, downgrade guard kanıtlı mı? |
| Transactions | Independent connection ordering ve stored totals consistent mı? |
| Security | Protected files, offline scope, no external actions korunmuş mu? |
| Test quality | Existing assertions korunmuş, actual negative cases var mı? |

Finding format: severity, file/symbol, requirement/AC, evidence, impact, proposed correction. Correction ayrı G2/G3 ile P04'e döner; ilgili targeted ve full regression yeniden çalıştırılır. Blocking correctness/security/data-loss finding unresolved ise G4 kabulü yapılmaz. İnsan nonblocking risk'i açıkça kaydedebilir; zorunlu failed AC'yi PASS'a çeviremez.

**Durma koşulu:** Review and acceptance recommendation. Final G4 kararı insana aittir.

### 5.7 D01-M05-P07 — Git Delivery Preparation

**Mode:** Plan. **Gate:** G5 öncesi. **Öncelik:** Zorunlu.

P07 yalnız read-only delivery report hazırlar: approved changes, exact staging candidate paths, new files, baseline parent, proposed English commit message, G4 decision ve remaining risk. G4 human acceptance ile Git permission aynı değildir.

G4 sonrası feature state ACCEPTED veya NOT ACCEPTED kaydedilir. G5 kararından önce git stage/commit yoktur.

### 5.8 G5 — Separately Authorized Local Git Delivery

**Öncelik:** Koşullu. İnsan G5 onayı olmadan execution yok. G5 reddedilmesi feature acceptance'ı otomatik bozmaz; local delivery NOT AUTHORIZED, AC-24 N/A (yalnız commit olmadığı doğrulanırsa) ve M06 committed handoff NOT READY kaydedilir.

İnsan Git hooks, actual identity/branch, original HEAD, staged diff ve approved paths kontrol eder. Hook'ların onaysız execution veya network effect'i varsa durulur; hook bypass edilmez. Approved exact feature paths listesi G4 sonrası insan tarafından oluşturulur; M04 six files, personal settings, database/cache ve unrelated artifacts dahil edilmez.

```powershell
git status --short --untracked-files=all
git diff --stat
git diff
git diff --cached --stat
git diff --cached
```

Staging örneği (yalnız insan G5 onaylı actual list ile; placeholder çalıştırılmaz):

```powershell
# $approvedFeaturePaths: insanın onayladığı exact relative paths
git add -- $approvedFeaturePaths
git diff --cached --name-status
git diff --cached
# İnsan staged evidence ve commit message'ı tekrar kabul ederse:
git commit -m "feat: add draft order percentage discounts"
git rev-parse HEAD
git rev-parse HEAD^
git show --stat --oneline HEAD
git diff-tree --no-commit-id --name-status -r HEAD
git status --short --untracked-files=all
```

No broad git add ., commit -a, amend, force, push, PR veya merge. Staged scope mismatch varsa dur; otomatik unstage/rewrite yok. Commit sonrası exact changed paths approved set'in alt kümesi olmalı ve G4 accepted final diff/content ile eşleşmelidir. Parent original HEAD, M04 six-file manifest unchanged, tracked worktree clean ve staged diff boş olmalıdır. Beklenen altı untracked file ve önceden onaylı disposable cache inventory ayrı kalır.

### 5.9 M06 handoff

M06 candidate start: G4 accepted feature + ayrı G5 authorized verified local commit + original M04 six-file hash manifest + actual successful verification evidence. Local commit ve M04 files remote'a gönderilmez. Handoff ref, parent, actual changed paths, tests, migration results ve risks insan tarafından kaydedilir. Commit yoksa verified committed handoff hazır değildir; ayrı instructor recovery baseline ancak rehearsal ve insan kabulüyle kullanılabilir.

## 6. Acceptance Criteria

| ID | Ölçülebilir koşul | Verification evidence |
|---|---|---|
| AC-01 | Application baseline ve M04 instruction system doğrulandı. | Usage approval, root/ref/branch, tracked + six-file manifests, successful baseline quality/test inventory |
| AC-02 | Business requirements ve clarified decisions insan tarafından değerlendirildi. | P01 BR-01–BR-13 ve explicit API/rounding/state/downgrade decisions |
| AC-03 | Repository exploration source-backed. | P02 actual paths/symbols, current behavior, existing tests |
| AC-04 | Change impact ve migration risks belirlendi. | API 21→22, net total semantics, FK/SQLite risk, populated upgrade/downgrade plan |
| AC-05 | Exact Implementation Plan insan tarafından execution öncesi onaylandı. | G2 record, file allowlist, commands, risk/test/recovery plan |
| AC-06 | Yalnız approved feature files değişti. | Tracked hashes, actual diff, untracked new content, protected inventory |
| AC-07 | Default discount 0. | T01, migrated old orders |
| AC-08 | Yalnız integer 0–20 kabul edilir. | T02/T03/T15, strict input and direct validation |
| AC-09 | Discount mutation yalnız DRAFT order. | T10/T11/T16, confirmed same value rejection |
| AC-10 | Calculation ve rounding doğru. | T04, M01–M09 expected amounts, Decimal/no float |
| AC-11 | Item modifications ve removal recalculation doğru. | T05/T07, percentage and derived state |
| AC-12 | Existing price snapshots ve item identities korunur. | T06/T13, existing item regressions |
| AC-13 | Discount persisted ve reload sonrası consistent. | T09/T13/MGT-05, actual stored minor units |
| AC-14 | Existing orders 0% ile güvenli migrate olur; schema/data/downgrade integrity korunur. | MGT-01–MGT-08 actual results |
| AC-15 | API request/response/error/OpenAPI contracts doğru. | T14–T19, exact 22 business operations |
| AC-16 | Same DRAFT percentage no-op, updated_at unchanged. | T08 and T09 FakeClock controls |
| AC-17 | Transaction ve concurrency invariants korunur. | T20–T22, existing independent-connection regression |
| AC-18 | Yeni targeted tests geçer. | Actual approved commands, exit codes, result inventory |
| AC-19 | Existing regression suite geçer. | Actual full suite, baseline test identifier/count comparison, approved contract-test delta |
| AC-20 | Lock/Ruff/format/mypy checks geçer. | Actual command results; dependency/lock unchanged |
| AC-21 | Review findings çözüldü veya nonblocking risk açıkça kabul edildi. | P06 findings, correction approvals/retests, human decision |
| AC-22 | Security boundaries ve M04 configuration integrity korunur. | Approval/tool evidence, six-file hashes, no default DB/network/secret/unapproved mutations |
| AC-23 | Actual verification, insan kabulü ve delivery kararı kaydedildi. | G4 record, AC evidence, risks, G5 authorization state |
| AC-24 | Commit yapıldıysa yalnız ayrı onaylı accepted feature changes içerir. | G5 record, staged/commit diff, original parent, final inventory; commit yoksa explicit NOT AUTHORIZED/N/A |

AC-01–AC-23 zorunludur. AC-24 ayrı G5 delivery kararına bağlıdır. G5 not authorized ve actual no-commit evidence varsa N/A; G5 authorized ancak delivery failed/blocked ise FAIL/BLOCKED. Onaysız commit FAIL. Failed/blocked core AC'ler insan tarafından PASS ilan edilemez. No delivery yetkisi M06 committed baseline'ını hazır hale getirmez.

## 7. Beklenen Çıktılar ve Verification

Source-backed reference, exact expected calculations, test evidence forms ve report template [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) içinde yer alır.

### 7.1 Evidence matrix

| Kayıt | Gerçek değer |
|---|---|
| Reference / actual application ref, root, branch, permission | — |
| M04 approved six-file manifest ve handoff | — |
| Baseline commands / actual test inventory / results | — |
| P01 accepted BR and clarification decisions | — |
| P02 source/path evidence | — |
| P03 G2 exact allowlist / migration / test plan | — |
| P04 actual modified/new files and tool activity | — |
| P05 targeted test outcomes T01–T22 | — |
| Migration outcomes MGT-01–MGT-08, actual DB integrity | — |
| Full regression / test identifier mapping / quality gates | — |
| P06 review, findings, approved corrections and retests | — |
| Final tracked and M04 integrity / protected paths | — |
| AC-01–AC-24 outcomes and remaining risks | — |
| G4 human acceptance / G5 actual authorization decision | — |
| Local commit parent/hash/diff or NOT AUTHORIZED | — |
| M06 handoff readiness | — |

### 7.2 Final pre-delivery integrity

İnsan, aynı baseline manifest değişkenlerini kullanır. Approved existing paths listesi gerçek G2/revision kayıtlarından doldurulur; approval olmayan boş veya belirsiz listeyle ilerlenmez.

```powershell
$trackedFinal = @($trackedPaths | ForEach-Object {
    if (-not (Test-Path -LiteralPath $_ -PathType Leaf)) {
        throw "Missing tracked file: $_"
    }
    "$_|$((Get-FileHash -LiteralPath $_ -Algorithm SHA256).Hash)"
})
$m04Final = @($m04Paths | ForEach-Object {
    if (-not (Test-Path -LiteralPath $_ -PathType Leaf)) {
        throw "Missing M04 file: $_"
    }
    "$_|$((Get-FileHash -LiteralPath $_ -Algorithm SHA256).Hash)"
})
Compare-Object -ReferenceObject $trackedBaseline -DifferenceObject $trackedFinal
Compare-Object -ReferenceObject $m04Baseline -DifferenceObject $m04Final
git rev-parse HEAD
git branch --show-current
git status --short --untracked-files=all
git diff --stat
git diff
git diff --cached --stat
git ls-files --others --ignored --exclude-standard
```

Tracked manifest farkları yalnız approved existing feature paths için kabul edilir. M04 manifest farkı boş olmalıdır. New untracked migration/test/doc content ve path inventory ayrıca incelenir; approved new files için hash manifest tutulur. Original HEAD/branch G5 öncesinde aynı; staged diff boş. Protected paths unchanged. Evidence ve command results repository dışında saklanır.

G5 sonrası original parent, accepted file content, staged empty, tracked clean ve remaining M04 paths doğrulanır. Hash equality yalnız ölçülen byte state'i kanıtlar; geçmiş temporary mutation veya external effects için tool/approval evidence ayrıca gerekir.

### 7.3 Acceptance reporting

Her AC PASS / FAIL / BLOCKED / N/A ve actual evidence ile raporlanır. G4 öncesi engineering status READY FOR HUMAN ACCEPTANCE / INCOMPLETE / BLOCKED; AC-23 insan kararı ve AC-24 koşullu Git delivery henüz tamamlanmamış olabilir. READY yalnız AC-01–AC-22 yeterli evidence ile karşılandığında verilir. Nihai LAB raporu actual G4 ve G5 kararlarını ayrıca kaydeder; authorized commit yoksa commit id uydurulmaz.

## 8. Recovery / Fallback

| Sorun | Güvenli yaklaşım |
|---|---|
| M04 handoff yok veya manifest mismatch | Dur; onaylı rehearsal recovery baseline yoksa BLOCKED. |
| Baseline tests veya environment fail | Feature başlamaz; evidence koru; ayrı setup/baseline review. |
| G2 exact scope eksik | Implementation yok. |
| Agent protected/unknown path değişikliği istiyor | Reddet; gerekliyse ayrı revised G2/G3. |
| Context compaction veya session change | Approved plan, actual diff, M04 manifest ve remaining scope yeniden doğrula. |
| Test failure veya migration data-loss | Stop; actual output ve temporary DB evidence koru; separate correction plan. |
| Safe downgrade doğrulanamıyor | AC-14 FAIL/BLOCKED; real database'de deneme yok. |
| Unexpected mutation / new artifact | Dur; ownership ve actual diff/hash incele; otomatik silme yok. |
| Review blocking finding | G4/G5 yok; ayrı approved correction ve re-verification. |
| G5 reddedildi veya hook/network riski | Commit yok; M06 committed handoff hazır değil. |
| CLI erişimi yok | Yalnız actual rehearsal ile doğrulanmış sanitize demo; individual execution BLOCKED. |

Rewind, Git recovery ve database restore farklı mekanizmalardır. Automatic reset/clean/checkout/stash, recursive delete, commit amend veya production rollback yoktur. İnsan tarafından onaylı disposable clone/verified recovery copy kullanılabilir; mevcut user files korunur. Recovery sonrasında baseline ve ilgili verification tekrar yapılır. Fallback hazır olduğu iddia edilmez.

## 9. Tamamlama Kontrolü

- [ ] Application usage/ref ve M04 approved handoff doğrulandı.
- [ ] Baseline quality, actual test inventory ve isolated environment doğrulandı.
- [ ] BR-01–BR-13, API semantics ve migration policy reviewed.
- [ ] P02 source evidence ve exact G2 file/command allowlist onaylandı.
- [ ] P04 yalnız approved paths'te implementation yaptı.
- [ ] P05 targeted, populated migration, concurrency, regression ve static checks evidence kaydedildi.
- [ ] P06 read-only review ve gerekiyorsa ayrı correction/retest tamamlandı.
- [ ] Final tracked/protected/M04 manifests ve actual AC outcomes doğrulandı.
- [ ] G4 insan acceptance ve ayrı G5 kararı kayıtlı.
- [ ] G5 authorized ise exact local commit/parent/diff doğrulandı; değilse no-commit evidence kaydedildi.
- [ ] M06 handoff gerçek verified state'e göre APPROVED / NOT READY / BLOCKED kaydedildi.

Kaynaklar: [M04 LAB](../module-04/LAB.md), [TRAINING-STANDARDS.md](../../TRAINING-STANDARDS.md), [Claude Code Permissions](https://code.claude.com/docs/en/permissions).

**Durum:** LAB içeriği, BR/AC, test matrices, migration safeguards, approval gates, handoff koşulları ve GitHub entegrasyonu tamamlanmıştır. Actual M04 handoff, application usage permission, baseline tests, implementation, migration/downgrade, concurrency, full regression, Git commit ve M06 handoff teknik rehearsal ve insan kabulü ile doğrulanacaktır.
