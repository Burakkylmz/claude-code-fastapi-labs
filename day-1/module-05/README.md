# M05 — Agentic Software Engineering Workflow

M01–M04 modüllerinde agentic çalışma modeli, context yönetimi, permission boundaries ve persistent project instructions ele alınmıştır. M05, bu kontrollerin gerçek bir application feature geliştirme sürecinde birlikte uygulanmasını sağlar.

| Bilgi | Değer |
|---|---|
| Eğitim günü | Day 1 |
| Uygulama | LAB 05 — Controlled Feature Development |
| Application repository | [Order Management API](https://github.com/Burakkylmz/order-management-api) |
| Business scenario | Order Discount Management |
| Mode | Plan → Manual → Plan |
| Değişiklik kapsamı | İnsan onaylı feature, migration, tests ve ilgili documentation |
| Delivery | Ayrı G5 onayıyla local commit; remote push yok |

Temel amaç, agent'a kod yazdırmaktan daha kapsamlıdır: requirement, architecture, security, verification ve delivery sorumluluğu insanda kalır.

## 1. Öğrenme hedefleri

Katılımcının:

- Business requirement'ları ölçülebilir Acceptance Criteria'ya dönüştürmesi,
- Source-backed repository exploration ve change impact analysis yapması,
- Implementation Plan, file scope, migration riskleri ve test yaklaşımını değerlendirmesi,
- Human Approval Gates ile planlama ve execution aşamalarını ayırması,
- Existing architectural layers içinde feature geliştirmesi,
- Decimal money behavior ve database consistency'yi koruması,
- Targeted tests, regression tests ve static quality gates uygulaması,
- Read-only code review ve kontrollü correction cycle yönetmesi,
- Gerçek evidence üzerinden insan kabulü ve ayrı Git delivery kararı oluşturması

hedeflenir.

## 2. Ön koşullar ve başlangıç state'i

- [M01](../module-01/README.md), [M02](../module-02/README.md), [M03](../module-03/README.md) ve [M04](../module-04/README.md) kavramları anlaşılmış olmalıdır.
- Eğitmen onaylı disposable application clone, application kullanım/değiştirme izni, final ref, Python >=3.14, uv, Git ve Claude Code interactive CLI doğrulanmalıdır.
- M04 G4 verification ve ayrı insan kabulüyle oluşturulan six-file handoff manifest'i kullanılmalıdır. M04 içerik geliştirmesi tamamlandı; actual handoff henüz doğrulanmadı.
- Application root, HEAD, branch, tracked SHA-256 manifest, staged/unstaged diff, untracked ve ignored inventory, effective instructions/settings ve permission boundaries yeniden kontrol edilir.
- M04'ten kalan yalnız altı onaylı untracked dosya beklenir. Bu dosyalar source change veya M05 staging kapsamına otomatik dahil edilmez.
- Baseline quality checks insan tarafından ayrı onaylanır ve gerçek test count kaydedilir. README'deki geçmiş 447 test sayısı güncel execution sonucu değildir.
- Test environment önceden hazırlanır. Network, dependency installation, production database ve gerçek müşteri verisi kullanılmaz.

İçerik referansı: [17ce10a712f7e8088f87b9e52c97c6e714f33855](https://github.com/Burakkylmz/order-management-api/tree/17ce10a712f7e8088f87b9e52c97c6e714f33855). Bu ref'te application LICENSE yoktur; eğitim kullanım yetkisi ayrıca doğrulanır. Rehearsal sırasında farklı bir ref seçilirse source evidence, requirements ve test baseline tekrar değerlendirilir.

M04 fallback baseline ancak ayrı rehearsal ve insan kabulünden sonra kullanılabilir. Hazır olmadığı halde verified başlangıç noktası olarak sunulmaz.

## 3. Agentic Software Engineering Fundamentals

Agentic development, modelin repository context'ini incelemesi, tool kullanması, sonuçları değerlendirmesi ve onaylı görev içinde ilerlemesidir. Agent'ın otonom çalışma kapasitesi, engineering accountability'yi ortadan kaldırmaz.

| Geleneksel workflow | Agent-assisted workflow |
|---|---|
| Developer requirement'ı inceler | Developer requirement'ı belirler; agent clarification ve impact analysis destekler |
| Developer source code araştırır | Agent ilgili source evidence'ı toplar; insan doğrular |
| Developer planlar ve kod yazar | Agent approved plan içinde implementation yapabilir |
| Developer tests ve review yürütür | Agent approved checks ve review destekler; gerçek sonuçlar insan tarafından incelenir |
| Developer delivery kararı verir | Human acceptance ve ayrı Git authorization korunur |

İki workflow'da da business correctness, architecture, security ve delivery sorumluluğu engineering ekibindedir. Daha fazla tool call veya daha büyük diff daha kaliteli engineering anlamına gelmez.

## 4. Engineering lifecycle ve Human Approval Gates

```mermaid
flowchart TD
    R["Requirement Engineering"] --> E["G1 - Explore and impact analysis"]
    E --> P["Implementation Plan"]
    P --> G2{"G2 - Human plan approval"}
    G2 -->|Revise| P
    G2 -->|Approved| I["G3 - Controlled implementation"]
    I --> V["Targeted tests and regression"]
    V --> Q["Read-only code review"]
    Q --> G4{"G4 - Human acceptance"}
    G4 -->|Correction required| P
    G4 -->|Accepted| D["G5 - Separate Git authorization"]
    D --> C["Scoped local commit"]
```

| Gate | Engineering kontrolü |
|---|---|
| G1 — Explore | Read-only scope, actual baseline ve source investigation |
| G2 — Plan Approval | Requirement, exact file scope, migration, API compatibility, tests, risks ve stop conditions |
| G3 — Execution | Yalnız onaylı code changes ve ayrıca onaylı operations |
| G4 — Verification & Acceptance | Actual diff, quality results, Acceptance Criteria, code review ve kalan riskler |
| G5 — Git / Delivery | Ayrı staging ve local commit onayı; push/PR/merge kapsam dışı |

Plan Mode investigation ve planning için kullanılır; tek başına hard read-only security boundary değildir. Manual Mode mevcut permissions içinde kontrollü implementation içindir. Tool permission verilmesi task authorization anlamına gelmez. Scope değişirse agent durur, revised plan insan tarafından incelenir.

## 5. Requirement Engineering

Requirement Engineering, business ihtiyacını açık davranışlara ve test edilebilir koşullara dönüştürür. Feature implementation başlamadan önce business terminology, input contract, state transitions, rounding, persistence ve compatibility belirlenir.

| Requirement türü | M05 örneği |
|---|---|
| Functional | Draft order'a yüzde bazlı discount uygulanması |
| Business constraint | Discount integer 0–20; confirmed order değiştirilemez |
| Non-functional | Decimal precision, existing architecture, transaction integrity |
| API contract | Strict request, consistent response fields, existing error mapping |
| Data compatibility | Mevcut order'lar migration sonrası 0% discount |
| Delivery constraint | Approved paths, no unrelated refactoring, no remote push |

Belirsiz requirement örneği: "Order'lara indirim ekle."

Ölçülebilir requirement örneği: "DRAFT order için 0–20 arasında integer discount percentage kabul et; discount amount'u current subtotal üzerinden iki decimal place'e ROUND_HALF_UP ile hesapla; confirmed order'ı değiştirme."

Acceptance Criteria, implementation yöntemini gereksiz yere dikte etmek yerine gözlemlenebilir davranışı tanımlar. Business kararı source'dan çıkarılamıyorsa agent varsayımı gerçek requirement olarak sunmaz; insan clarification ister.

## 6. Repository Exploration ve Change Impact Analysis

Repository exploration sırasında ilgili source, tests, migrations, API contract ve documentation incelenir. Mevcut davranış ile proposed feature birbirinden ayrılır.

| Mevcut source | Reference davranışı |
|---|---|
| app/domain/entities/order.py | Order aggregate root; calculate_total item subtotals toplamı; draft gate |
| app/domain/entities/order_item.py | Immutable item, captured unit_price ve subtotal |
| app/domain/validation.py | Exact Decimal, TRY, quantity ve price limits |
| app/application/services/order_service.py | Use case orchestration, injected Unit of Work, explicit commit |
| app/application/dto/order_dto.py | OrderDto ve OrderItemDto |
| app/infrastructure/persistence/models/order_model.py | OrderModel, total_amount_minor, constraints ve customer relationship |
| app/infrastructure/persistence/mappers/order_mapper.py | Aggregate restoration, new_model, apply_changes ve change tracking |
| app/infrastructure/persistence/mappers/money_mapper.py | Exact integer minor-unit conversion; rounding yapmaz |
| app/presentation/api/schemas/common.py | Strict RequestModel, extra fields forbidden, decimal-string MoneyOutput |
| app/presentation/api/schemas/order_schema.py | OrderSummaryResponse ve OrderDetailResponse |
| app/presentation/api/routers/orders.py | Create, list, get, update, delete ve confirm |
| migrations/versions/0001_initial_schema.py | Initial schema; mevcut orders ve order_items ilişkileri |

Reference source'da order-level discount bulunmaz. Mevcut total_amount, item subtotals toplamını ifade eder; discount feature sonrası net total anlamı önerilmektedir.

```mermaid
flowchart LR
    REQ["Approved discount requirement"] --> D["Domain"]
    D --> A["Application / DTO"]
    D --> I["Infrastructure / migration"]
    A --> P["API contract"]
    I --> T["Persistence and migration tests"]
    P --> T2["API and regression tests"]
```

Bu diagram change impact ilişkilerini gösterir; source dependency diagram değildir. M04 architecture constraints geçerliliğini korur. Existing repository ve Unit of Work contracts, somut bir ihtiyaç kanıtlanmadıkça değiştirilmez.

## 7. Implementation Planning

Implementation Plan, code change öncesinde şu bilgileri içermelidir:

| Plan alanı | Beklenen içerik |
|---|---|
| Requirements | BR ve AC traceability; unresolved decisions |
| Source evidence | Actual path, symbol ve mevcut behavior |
| File allowlist | Create/modify edilecek exact paths; protected paths |
| Architecture impact | Domain, Application, Infrastructure, Presentation |
| Data migration | Upgrade/downgrade, old data, constraints ve integrity |
| API compatibility | New fields, net total semantics ve existing clients |
| Verification | Baseline, targeted tests, full regression ve static checks |
| Recovery | Safe stop, approved restoration ve evidence preservation |

Exact file allowlist P02/P03 sırasında source inspection üzerinden hazırlanır; bu README implementation authorization değildir. G2'den sonra yeni path, dependency, API behavior veya migration risk ortaya çıkarsa scope yeniden onaylanır. Unrelated refactoring ve broad architecture redesign yapılmaz.

## 8. LAB 05 — Order Discount Management

### 8.1 Business requirements

Aşağıdaki kurallar M05 training scenario için önerilen business specification'dır. Reference application'ın mevcut davranışı değildir.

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

Empty draft order discount taşıyabilir; subtotal, discount amount ve total 0.00 olur. Empty order confirmation yasağı korunur. 20% sınırı, integer percentage ve rounding policy eğitim senaryosunun business kararlarıdır.

### 8.2 Monetary precision

```text
subtotal_amount = sum(item.subtotal)
discount_amount = round_half_up(subtotal_amount * discount_percentage / 100, 2)
total_amount = subtotal_amount - discount_amount
```

Python implementation'da Decimal kullanılır. ROUND_HALF_UP yalnız derived discount amount için açıkça uygulanır. Mevcut price validation, fazla decimal basamakları reddeder; money_mapper rounding yapmaz. Bu ayrım korunur. Item-level allocation, tax ve float arithmetic kapsam dışıdır.

| Subtotal (TRY) | Percentage | Discount amount | Net total |
|---:|---:|---:|---:|
| 1000.00 | 0 | 0.00 | 1000.00 |
| 1000.00 | 10 | 100.00 | 900.00 |
| 1500.00 | 15 | 225.00 | 1275.00 |
| 999.99 | 20 | 200.00 | 799.99 |
| 0.05 | 10 | 0.01 | 0.04 |
| 0.00 | 20 | 0.00 | 0.00 |

Örnekler mathematical expected outputs'tur; actual application execution değildir. Rounding once at order level yapılır; item fiyatları yeniden fiyatlandırılmaz.

### 8.3 Proposed API contract

```http
PUT /api/v1/orders/{order_id}/discount
```

```json
{
  "discount_percentage": 10
}
```

Başarılı response mevcut OrderDetailResponse yaklaşımını korur ve order-level subtotal_amount, discount_percentage, discount_amount, total_amount alanlarını taşır. OrderSummaryResponse da yeni alanları içerir; create, list, get, update ve confirm gibi mevcut order response'ları tutarlı hale getirilir. Item response contract değişmez.

Temsili response; timestamps ve identifiers synthetic örnektir:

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

| Scenario | HTTP | Expected error code |
|---|---:|---|
| Valid DRAFT discount update | 200 | — |
| Remove discount with 0 | 200 | — |
| Repeated same DRAFT value | 200 | — |
| Unknown valid order id | 404 | ORDER_NOT_FOUND |
| Valid request on CONFIRMED order | 409 | ORDER_ALREADY_CONFIRMED |
| Invalid percentage, type, missing/extra field veya invalid path | 422 | VALIDATION_ERROR |

Strict request/path validation service invocation öncesinde uygulanır. Confirmed order ve invalid request birlikte verilirse request validation önceliği korunur. Domain validation da direct use case için korunmalıdır. Existing database busy ve internal error mappings değiştirilmez.

**Compatibility risk:** Yeni fields additive görünse de exact-response clients etkilenebilir. total_amount'ın gross subtotal'dan net total'a dönüşmesi semantic contract change'dir. Zero discount mevcut money değerlerini korur. Existing create response test'i exact JSON karşılaştırır; yeni fields için ilgili contract assertion'lar açıkça güncellenebilir, eski davranış kontrolleri kaldırılmaz veya gevşetilmez. Production API versioning kararı bu local eğitim LAB'ının kapsamı dışındadır; gerçek sistemde ayrıca review gerekir.

### 8.4 Architecture boundaries

```mermaid
flowchart TD
    P["Presentation: strict request / response"] --> A["Application: discount use case"]
    A --> D["Domain: validate, state gate, derived totals"]
    A --> U["Unit of Work contract"]
    U --> I["Infrastructure: mapped state and commit"]
    I --> DB["SQLite: integer percentage and net minor units"]
```

Runtime akışı kavramsaldır; source dependency yönü değildir.

- Domain, discount state, validation ve derived calculation'ı sahiplenir.
- Application service, mevcut write UoW içinde aggregate'ı yükler, domain operation uygular, repository update ve explicit commit yapar.
- Infrastructure, percentage restoration ve change tracking dahil persistence consistency'yi korur.
- Presentation, HTTP validation ve mapping yapar; business calculation router'da yapılmaz.
- Existing item identity, captured price, transaction lock ve no-op timestamp behavior korunur.

## 9. Database Migration ve Persistence Integrity

Reference migration revision 0001, orders.total_amount_minor ve order_items ilişkilerini tanımlar. Proposed feature için mevcut revision değiştirilmeden yeni bir Alembic revision eklenmesi planlanır.

| Persisted alan | Proposed behavior |
|---|---|
| discount_percentage | Integer; NOT NULL; server default 0; 0–20 range constraint |
| total_amount_minor | Mevcut BigInteger field; net total |
| subtotal_amount | Derived; bağımsız stored field değil |
| discount_amount | Derived; bağımsız stored field değil |

Domain ve API integer validation'ı zorunludur. SQLite type affinity nedeniyle yalnız range check, fractional direct-SQL input'u her durumda engellemez; physical schema constraint tasarımı G2 migration planında ayrıca değerlendirilir. DB'de domain dışı writes yetkilendirilmez.

Upgrade sırasında mevcut DRAFT ve CONFIRMED order'lar 0% değerini alır. Existing totals, identifiers, timestamps, order_items, foreign keys, indexes ve constraints korunur. Reference engine her connection'da foreign keys'i etkinleştirir; Alembic env.py batch rendering kullanır.

**Migration risk:** SQLite table recreation, orders tablosuna bağlı order_items ve ON DELETE CASCADE davranışı nedeniyle data-loss riski taşır. Agent otomatik batch migration'ı güvenli varsayamaz. Approved plan, mümkünse parent table recreation gerektirmeyen yöntemleri, gerçek SQLite/Alembic behavior ve temporary populated database tests ile değerlendirir. Foreign key enforcement sessizce kapatılmaz. Schema/model consistency ve foreign key integrity gerçek verification ile kontrol edilir.

Downgrade ayrı karardır. Önerilen güvenli policy: nonzero discount bulunan database'de downgrade'i açıkça reddet; zero-discount database'de reversible downgrade'i ve data preservation'ı test et. Exact migration strategy ve bu policy G2'de insan onayına tabidir. Default/production database üzerinde upgrade veya downgrade yapılmaz.

## 10. Controlled Implementation ve Context Management

G3 execution, approved plan ve exact path allowlist üzerinden yürütülür. M04 altı instruction file'ı korunur. Feature requirement, mevcut business invariant değişikliğini açıkça yetkilendirmelidir; confirmed state koruması ve price snapshot kuralları geçerlidir.

| Uygulama kontrolü | Beklenen davranış |
|---|---|
| Small coherent changes | Onaylı feature dışında edit yok |
| Context selection | İlgili source ve tests; answer key veya başka session sonucu taşınmaz |
| Plan approval | Yeni path/risk oluşursa dur ve insan review iste |
| Tool approval | Normal permission flow; persistent grant/bypass yok |
| Context continuation | Approved plan, actual diff ve remaining tasks doğrulanır |
| Stop condition | Implementation tamamlandığında verification için ayrı onay |

İnsan /context ve gerektiğinde session management mekanizmalarıyla context'i izler. Compaction veya session continuation sonrası scope, approved plan ve actual changed paths yeniden doğrulanır. Context summary, yeni execution yetkisi değildir.

## 11. Targeted Testing, Regression ve Quality Gates

Testler feature behavior'ı ve mevcut application invariants'ı doğrular. Baseline önce ölçülür; implementation sonrası targeted checks full regression'dan önce çalıştırılır.

| Test seviyesi | Mandatory scenarios |
|---|---|
| Domain | Default, boundaries 0/20, invalid types/range, half-cent rounding, empty draft, confirmed rejection |
| Application | Update, missing order, no-op, rejected mutation, explicit transaction behavior |
| Infrastructure | Save/reload, derived totals, actual stored minor units, timestamp/change tracking |
| Migration | Populated revision 0001 → new head, existing rows/relationships/constraints, model consistency, safe downgrade policy |
| API | Strict input, response fields, list/detail/confirm consistency, error mapping, 0% compatibility |
| Concurrency | Independent connections: discount vs. confirmation, discount vs. item changes; no lost updates |
| Regression | Existing customer, product, order, item, database ve API behavior |

Reference test sources arasında tests/domain/test_order.py, tests/application/test_order_service.py, tests/application/test_order_concurrency.py, tests/infrastructure/test_mappers.py, tests/infrastructure/test_repositories.py, tests/infrastructure/test_migration.py ve tests/presentation/test_orders_api.py vardır.

Existing concurrency mechanism SQLite write transaction lock kullanır. Yeni use case bu mekanizmayı korumalıdır. Concurrency test'leri operation ordering ve final state'i doğrulamalı; yalnız iki çağrının exception üretmediğini kontrol etmemelidir.

Onaylı quality commands:

```bash
uv lock --check
uv run --locked ruff check .
uv run --locked ruff format --check .
uv run --locked mypy app
uv run --locked pytest -q
```

Environment önceden hazırlanır; bu komutlar automatic network/install authorization değildir. Gerekiyorsa preinstalled environment ve offline/no-sync execution koşulları rehearsal'da doğrulanır. Targeted pytest paths G2 planında belirlenir. Actual command, exit code ve test outcomes kaydedilir. Baseline failure gizlenmez, existing tests silinmez veya assertion zayıflatılmaz. Migration test'leri yalnız synthetic temporary database üzerinde yürütülür.

## 12. Code Review, Correction ve Recovery

P06 read-only review, implementation yapan agent'ın başarı beyanından ayrı evidence sağlar. Yeni session kullanılırsa approved requirement, exact plan ve actual diff insan tarafından kontrol edilir; unrelated context taşınmaz.

| Review dimension | Kontrol |
|---|---|
| Correctness | 13 BR, monetary examples, validation precedence |
| Architecture | Domain rules, application orchestration, persistence boundaries |
| Compatibility | Net total semantics, additive fields, existing client/test implications |
| Data integrity | Populated migration, FK/index/constraint preservation, downgrade policy |
| Transactions | Atomic write, no-op timestamp, independent connection concurrency |
| Security | Approved paths, no secrets, no external actions |
| Maintainability | No unnecessary abstraction or dependency; focused tests |

```mermaid
flowchart TD
    T["Actual verification evidence"] --> R["Read-only review"]
    R --> F{"Findings or failed checks?"}
    F -->|Yes| P["Revised plan / human approval"]
    P --> I["Scoped correction"]
    I --> T
    F -->|No| A["G4 human acceptance"]
```

Correction automatic değildir. Finding, severity, source location, evidence ve önerilen değişiklik raporlanır. Yeni correction scope ayrı G2/G3 onayı ve ilgili targeted/regression re-verification gerektirir. Blocking correctness/security/data-loss finding'i açık kaldığında delivery yapılmaz. Remaining nonblocking risk ancak açık insan kararıyla kabul edilebilir.

Unexpected mutation veya failure durumunda durulur; actual diff, Git state, test output ve temporary database evidence korunur. Rewind, backup ve Git recovery farklı mekanizmalardır. Destructive reset/clean, automatic stash, checkout veya database rollback yetkisi varsayılmaz.

## 13. Git Integration ve Controlled Delivery

G4 acceptance, Git commit authorization değildir. P07 read-only delivery preparation yapar. İnsan actual changed paths, staged/unstaged diff, approved allowlist ve remaining risk'leri kontrol eder.

```bash
git status --short --untracked-files=all
git diff --stat
git diff
git diff --cached --stat
git diff --cached
```

G5 ayrı onayından sonra yalnız accepted M05 feature paths explicit staging ve local commit için seçilir. Broad git add ., commit -a veya remote push kullanılmaz. M04 altı untracked file, personal settings ve unrelated artifacts stage edilmez. İnsan commit message, staged diff ve exact paths'i inceler. Local commit sonrası HEAD, parent, commit diff ve remaining working-tree inventory doğrulanır.

M05 handoff M06 için candidate feature baseline oluşturabilir; ancak commit hash, accepted changes, M04 six-file manifest ve actual test evidence ölçülmeden hazır sayılmaz. G5 onayı yoksa Git delivery yapılmaz ve durum açıkça kaydedilir.

## 14. LAB 05 — Controlled Feature Development

| Prompt ID | Görev | Mode / Gate |
|---|---|---|
| D01-M05-P01 | Requirement Engineering & Clarification | Plan — G1 |
| D01-M05-P02 | Repository Exploration & Impact Analysis | Plan — G1 |
| D01-M05-P03 | Implementation Plan Development | Plan — G2 öncesi |
| D01-M05-P04 | Controlled Feature Implementation | Manual — G2 sonrası G3 |
| D01-M05-P05 | Testing & Quality Gate Verification | Manual — ayrı onaylı verification |
| D01-M05-P06 | Code Review & Acceptance Evaluation | Plan — G4 insan review |
| D01-M05-P07 | Git Delivery Preparation | Plan — G5 öncesi read-only |

P01–P03 read-only'dir. Baseline quality execution insanın ayrı authorization'ı ile yapılır. P04 approved implementation scope ile sınırlıdır. P05 actual checks yürütür; başarısızlık halinde kendi kendine source correction yapmaz. P06 review ve G4 acceptance ayrıdır. P07 yalnız delivery hazırlığıdır; actual staging/commit insanın ayrı G5 onayıyla yürütülür.

### Non-Goals

Fixed discount, stacked promotions, coupon, tax, refund, order cancellation, authentication/authorization feature'ı, generalized pricing engine, yeni design pattern hierarchy, dependency upgrade, unrelated refactoring, production migration ve remote delivery kapsam dışıdır.

24 Acceptance Criteria, exact file allowlist hazırlama prosedürü, detailed migration verification, baseline checks, test commands ve recovery/handoff koşulları [LAB.md](LAB.md) içinde tanımlanmıştır. [PROMPTS.md](PROMPTS.md) structured prompts, [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) source-backed reference ve evidence forms içerir. Bu README proposed feature design ve theoretical material'dır; feature implementation değildir.

## 15. Definition of Done

| Koşul | Evidence |
|---|---|
| Requirement ve scope | BR/AC traceability, G2 approved plan |
| Feature correctness | Domain/application/API/persistence tests |
| Data integrity | Populated migration ve downgrade policy evidence |
| Regression | Actual baseline comparison ve full suite result |
| Quality gates | Ruff, format, mypy, lock check |
| Review | Actual findings, resolution veya açık nonblocking risk acceptance |
| Security | Approved file diff, M04 integrity ve permission evidence |
| Acceptance | G4 human decision |
| Delivery | G5 ayrı authorization ve actual local commit evidence veya not authorized durumu |

Agent'ın "completed" demesi Definition of Done değildir. AC sonuçları PASS / FAIL / BLOCKED / N/A ve evidence ile raporlanır. Zorunlu kriter yerine N/A kullanılmaz; G5 ayrı ve koşullu delivery kararıdır. READY FOR HUMAN ACCEPTANCE, INCOMPLETE veya BLOCKED durumu gerçek evidence'a dayanır; insan kabulü ayrı tutulur.

## 16. Modül özeti

```text
Clarify Requirements
→ Explore Repository
→ Plan and Approve
→ Implement within Scope
→ Verify and Review
→ Human Acceptance
→ Separately Authorized Local Delivery
```

> The agent implements the approved change. The engineer remains responsible for requirements, architecture, security, verification and delivery.

M05, Day 1 engineering workflow'unu tamamlar. Day 2'de subagents, skills, hooks ve MCP bu kontrollü development workflow üzerine eklenir.

## Kaynaklar

- [Claude Code Docs — How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works)
- [Claude Code Docs — Best practices](https://code.claude.com/docs/en/best-practices)
- [Claude Code Docs — Permissions](https://code.claude.com/docs/en/permissions)
- [Order Management API — reference tree](https://github.com/Burakkylmz/order-management-api/tree/17ce10a712f7e8088f87b9e52c97c6e714f33855)
- [M04 — Project Instruction System](../module-04/LAB.md)
- [Eğitim Standartları](../../TRAINING-STANDARDS.md)

[Day 1 — Modül Rehberi](../README.md) · [Ana Sayfa](../../README.md)

## Geliştirme durumu

| Materyal | Kullanım |
|---|---|
| [LAB.md](LAB.md) | 13 BR, 30 scenario ve 24 AC |
| [PROMPTS.md](PROMPTS.md) | 7 structured prompt; ayrı TARGETED/FULL approvals |
| [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) | Reference outputs ve actual evidence templates |
| [PRESENTATION.pptx](PRESENTATION.pptx) | 24 slide; editable shapes |
| [INSTRUCTOR-GUIDE.md](INSTRUCTOR-GUIDE.md) | 11 demo stage (10 zorunlu, 1 koşullu) |

| Content verification | Durum |
|---|---|
| Altı materyal ve navigation | Tamamlandı |
| BR / AC exact matrix equivalence | 13 BR / 24 AC |
| Structured prompt fields | 7 block × 7 field |
| Functional / migration scenario equivalence | 22 / 8 |
| Monetary reference / derived-state calculations | 9 / 8 |
| Instructor slide / demo coverage | 24 / 11 |
| PowerPoint package integrity | Doğrulandı |
| PowerPoint visual acceptance | Bekliyor |
| Actual M04 handoff, baseline, implementation ve migration/concurrency | Bekliyor |
| Actual quality gates, G4/G5 decisions ve M06 handoff | Bekliyor |

**Content development: COMPLETE. Technical rehearsal: PENDING. M06 committed handoff: NOT VERIFIED.** Discount feature, schema, tests ve application documentation değiştirilmemiştir. Scenario definitions ve mathematical examples actual application test results değildir. Application usage permission, final baseline, safe migration/downgrade ve insan kabulü teknik rehearsal ile doğrulanır.
