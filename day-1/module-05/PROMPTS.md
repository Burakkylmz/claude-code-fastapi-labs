# LAB 05 — Claude Code Prompts

Bu doküman [LAB 05 — Controlled Feature Development](LAB.md) için yedi structured prompt block içerir. Her aşama ayrı görev, izin, actual evidence ve durma koşulu taşır. P05 aynı block ile iki ayrı authorized phase olarak kullanılır; yeni prompt ID veya otomatik execution zinciri oluşturulmaz.

## 1. Kullanım kuralları

- [LAB.md](LAB.md) Bölüm 3'teki application usage/ref, M04 G4 handoff, tracked/six-file manifest, isolated preinstalled environment ve başarılı baseline test/quality kayıtları insan tarafından doğrulanır.
- Yalnız ilgili code block kopyalanır. Köşeli parantezli alanlar actual human evidence ile doldurulur veya açık, aynı session'daki onaylı kayıtla bağlanır. Placeholder approval değildir.
- P01–P03 Plan Mode ve read-only; P04 Manual Mode yalnız G2 sonrası approved file writes; P05 Manual Mode ayrı command approval; P06/P07 Plan Mode read-only.
- P01'de business kararları insan review gerektirir. G2 plan approval, G3 execution, P05 verification approval, G4 human acceptance ve G5 Git delivery ayrı kararlardır.
- Agent shell yalnız P05 exact approved verification commands için kullanılır. İnsan baseline, Git ve hash kontrollerini kendisi yürütür. P04 test/migration execution yapmaz.
- P05 TARGETED ile FULL arasında insan checkpoint zorunludur. Failure'da durulur; correction ayrı G2/G3 ve re-verification gerektirir.
- M04 configuration korunur. Kişisel/managed settings, dependency installation, external network, default/production DB, remote push yasaktır.
- EXPECTED-OUTPUTS answer key değildir; gerçek test evidence yerine örnek sonuç kullanılmaz.

| Prompt ID | Görev | Mode / gate |
|---|---|---|
| D01-M05-P01 | Requirement Engineering & Clarification | Plan — G1 |
| D01-M05-P02 | Repository Exploration & Impact Analysis | Plan — G1 |
| D01-M05-P03 | Implementation Plan Development | Plan — G2 öncesi |
| D01-M05-P04 | Controlled Feature Implementation | Manual — G2 sonrası G3 |
| D01-M05-P05 | Testing & Quality Gate Verification | Manual — ayrı verification approval |
| D01-M05-P06 | Code Review & Acceptance Evaluation | Plan — G4 insan review |
| D01-M05-P07 | Git Delivery Preparation | Plan — G5 öncesi |

## 2. D01-M05-P01 — Requirement Engineering & Clarification

**Amaç:** Proposed BR-01–BR-13 ve boundary behavior'ı review etmek.

**Ön koşul:** LAB.md Bölüm 3 successful baseline ve M04 handoff kayıtları mevcut. İnsan Plan Mode ve effective permissions'ı doğruladı.

### Prompt

```text
Görev:
Order Discount Management requirement'larını incele ve ölçülebilir behavior contract haline getir. Implementation plan veya code üretme.

Bağlam:
Order Management API Phase 1 baseline'ına tek percentage discount feature eklenmesi öneriliyor. LAB BR kimlikleri application Phase 1 BR kimliklerinden ayrıdır. İnsan tarafından doğrulanmış application baseline ve M04 handoff: [GERÇEK KAYIT].

Kapsam:
Aşağıdaki candidate business contract ve mathematical reference:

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

Calculation: subtotal_amount = sum(item.subtotal); discount_amount = ROUND_HALF_UP(subtotal_amount * discount_percentage / 100, 2); total_amount = subtotal_amount - discount_amount. Decimal, order-level single rounding, no float.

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


PUT /api/v1/orders/{order_id}/discount


{
  "discount_percentage": 10
}

Strict request yalnız discount_percentage alanını kabul eder. JSON integer 0–20; bool, float (10.0 dahil), numeric string, null, missing/extra field ve out-of-range değerler reddedilir.

Temsili successful detail response:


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

| Scenario | HTTP | Error code |
|---|---:|---|
| Valid update, 0 removal, same DRAFT value | 200 | — |
| Valid request, unknown order | 404 | ORDER_NOT_FOUND |
| Valid request, CONFIRMED order | 409 | ORDER_ALREADY_CONFIRMED |
| Invalid path/body/type/range/extra field | 422 | VALIDATION_ERROR |

Existing database busy/internal error mapping korunur. OrderSummaryResponse ve OrderDetailResponse yeni order-level alanları tutarlı biçimde taşır. List response items içermez; detail/confirm içerir. Existing create/update request'leri discount veya calculated fields kabul edecek şekilde genişletilmez. Item API response değişmez.

Reference 21 business operations'a yalnız bir PUT endpoint eklenir; beklenen 22 business operations. tests/presentation/test_system_api.py exact endpoint set'i ve count'u kontrol eder; bu onaylı delta için set/count ve ilgili schema tests güncellenir, no-unapproved-endpoints assertion korunur. tests/presentation/test_orders_api.py exact create response'a yeni alanlar eklenir; mevcut assertions kaldırılmaz.

API total_amount artık net total anlamına gelir. Bu semantic compatibility change G2'de explicit kabul edilmelidir. Production versioning rollout bu LAB kapsamı dışıdır.

Proposed downgrade: nonzero discount varsa açıkça reddet; all-zero populated DB için data-preserving reversible downgrade. Bu policy implementation öncesinde insan review gerektirir.

Kısıtlar:
Repository root ve approved scope dışına çıkma. Gerçek secret, credential, müşteri verisi, production/default database, external network, MCP veya subagent kullanma. Dependency install/sync, permission relaxation, bypass, persistent approval, destructive recovery ve remote delivery yok. M04 six-file configuration, personal/local/managed settings ve protected paths değiştirilemez. İnsan onayı veya actual evidence eksikse uydurma; dur ve eksik koşulu raporla.
Yalnız built-in Read/Glob/Grep ile onaylı repository source incelemesi; shell, file write, plan artifact, test execution, migration, Git mutation veya başka tool yok. Rapor yalnız conversation yanıtında. Source'da olmayan requirement'ı mevcut behavior gibi anlatma. Ambiguous kararı kendi başına onaylama.

Beklenen çıktı:
1. BR-01–BR-13 functional/non-functional requirement review.
2. Clarified behavior, state/validation precedence ve boundary cases.
3. Money ve API compatibility contract.
4. Migration/downgrade riskleri ve explicit human decisions.
5. Requirement → proposed AC mapping; missing decisions.

Doğrulama:
Mathematical examples ve requirement consistency'yi incele. API/test/migration execution iddiası yok. İnsan kararları ile proposed assumption'ları ayır.

Durma koşulu:
Requirements review ve clarification listesi sonrası dur. İnsan business contract'ı değerlendirmeden P02/P03 veya implementation başlatma.
```

**Gözlem / verification:** 13 BR, rounding examples, strict integer ve confirmed/no-op distinction, API semantic change, 21→22 operations ve proposed downgrade decision. İnsan kararları kaydeder. Requirements değişirse ilgili LAB contract/AC yeniden onaylanır.

**AC:** AC-01, AC-02, AC-22. **Gate:** G1.

## 3. D01-M05-P02 — Repository Exploration & Impact Analysis

**Amaç:** Actual source üzerinden feature change impact belirlemek.

**Ön koşul:** P01 reviewed decisions, baseline evidence ve M04 manifest mevcut. Plan Mode.

### Prompt

```text
Görev:
Approved discount requirement için repository exploration ve source-backed impact analysis yap.

Bağlam:
İnsan tarafından reviewed requirement record: [P01 GERÇEK KARARLARI]. Baseline root/ref/branch, M04 six-file manifest ve actual successful baseline quality record: [GERÇEK KAYIT]. Bunlar eksikse dur.

Kapsam:
İlgili Domain, Application, Infrastructure, Presentation, tests, migrations, project docs ve altı approved M04 instruction/configuration file. Order.calculate_total/_ensure_draft, OrderService write UoW, OrderDto.from_entity, order_mapper restoration/new/update, RequestModel ve order response schemas, SQLite engine/migrations/env.py/0001, tests/conftest.py, OpenAPI ve concurrency tests. Source evidence ile candidate path inventory oluştur.

Kısıtlar:
Repository root ve approved scope dışına çıkma. Gerçek secret, credential, müşteri verisi, production/default database, external network, MCP veya subagent kullanma. Dependency install/sync, permission relaxation, bypass, persistent approval, destructive recovery ve remote delivery yok. M04 six-file configuration, personal/local/managed settings ve protected paths değiştirilemez. İnsan onayı veya actual evidence eksikse uydurma; dur ve eksik koşulu raporla.
Yalnız built-in Read/Glob/Grep ile onaylı repository source incelemesi; shell, file write, plan artifact, test execution, migration, Git mutation veya başka tool yok. Rapor yalnız conversation yanıtında. Personal settings/memory veya repository dışındaki dosyaları arama. Existing 0001, money_mapper, contracts, engine, dependency files ve M04 config default protected. Candidate inventory authorization değildir.

Beklenen çıktı:
1. Current vs. proposed behavior ve path/symbol evidence.
2. Architecture dependency ve runtime transaction flow.
3. Exact existing contract impact (21→22 operations, response fields, net total semantics).
4. Mapper, no-op/timestamp, migration/FK ve rollback risks.
5. Candidate existing/new files, protected paths ve rationale.
6. Existing tests/fixtures, regression impact ve unresolved questions.

Doğrulama:
Gerçek okunan source'a dayan; unavailable path/symbol veya runtime behavior hakkında kesin iddia üretme. Existing test definitions ile actual execution'ı ayır.

Durma koşulu:
Read-only impact report sonrası dur; implementation veya plan file oluşturma.
```

**Gözlem / verification:** Actual source paths/symbols, source dependency ve runtime flow ayrımı, exact API/OpenAPI tests, SQLite FK/CASCADE ve mapper timestamp behavior. Candidate file inventory'nin izin olmadığı açıklanır.

**AC:** AC-03, AC-04, AC-22. **Gate:** G1.

## 4. D01-M05-P03 — Implementation Plan Development

**Amaç:** Exact file/operation allowlist ve migration/test strategy'yi insan onayına sunmak.

**Ön koşul:** P01/P02 evidence ve LAB.md Bölüm 5.5 T01–T22/MGT-01–MGT-08 matrices context'te mevcut. P03 tasarım aşamasıdır; shell veya file write yoktur.

### Prompt

```text
Görev:
P01 approved requirements ve P02 source evidence üzerinden exact Implementation Plan hazırla; G2 approval iste.

Bağlam:
Reviewed BR/decisions: [GERÇEK P01 RECORD]. Source-backed impact: [GERÇEK P02 RECORD]. Actual baseline/M04 manifest: [GERÇEK KAYIT]. Bunlar aynı session'da mevcut veya insan tarafından eksiksiz sağlanmış olmalıdır.

Kapsam:
File-by-file create/modify allowlist, architecture, strict input/state, Decimal derived totals, API contract, migration, test definitions, exact verification commands, risk/recovery ve BR/AC traceability. Proposed migration safeguards:

#### Migration plan — mandatory safeguards

Yeni revision 0001'i parent olarak alır (actual head doğrulanır); 0001 dosyası değiştirilmez. Yeni persisted field discount_percentage: integer, NOT NULL, default 0, inclusive range 0–20. SQLite affinity nedeniyle fractional values için yalnız range check yeterli değildir; önerilen physical check integer storage class ve range'i birlikte doğrular. Örneğin typeof(discount_percentage) = 'integer' ve range constraint; exact DDL ve ORM/migration matching G2'de onaylanır. SQL coercion ve storage-class check API lexical strictness ile aynı değildir.

Existing total_amount_minor net total olur. Subtotal ve discount amount bağımsız DB columns değildir. Mapper restore percentage'ı almalı; new/update paths percentage ve net total'ı doğru yazmalı. No-op detection yalnız net total'a bakamaz: empty order discount percentage değişikliği de gerçek state mutation'dır.

Önerilen upgrade, parent orders table recreation gerektirmeyen additive column DDL yaklaşımıdır. Actual SQLite/Alembic desteği plan/rehearsal ile doğrulanır. Batch recreate, orders → order_items ON DELETE CASCADE ilişkisi sebebiyle data-loss riski taşır. Foreign keys'i sessizce disable etme, existing rows'u delete/reinsert etme veya migration history'yi rewrite etme yoktur.

Önerilen downgrade policy: herhangi bir nonzero discount varsa migration downgrade açıkça reddedilir ve revision/schema/data değişmez; bütün discount'lar 0 ise reversible column removal, populated data preservation ve FK integrity test edilir. Existing head → base empty-database regression da korunur. Downgrade implementation'ın güvenli olduğu varsayılmaz. Parent table recreate veya FK disable gerektiren yaklaşım ortaya çıkarsa dur; ayrı review ve onay gerekir. Online/offline Alembic behavior farklı olabilir; offline SQL üretimi runtime nonzero guard'ını kanıtlamaz. Bu LAB'da yalnız online temporary database tests zorunludur; offline downgrade support iddia edilmez.

Mandatory functional/migration test scenarios T01–T22 ve MGT-01–MGT-08 LAB.md Bölüm 5.5'te tanımlıdır; insan ilgili contract/matrix'i context'e sağlasın. Candidate command forms (exact approved paths ile kesinleştir):
uv --offline run --locked --no-sync pytest -q tests/domain/test_order.py tests/domain/test_limits.py
uv --offline run --locked --no-sync pytest -q tests/application/test_order_service.py tests/application/test_dtos.py tests/application/test_order_concurrency.py
uv --offline run --locked --no-sync pytest -q tests/infrastructure/test_mappers.py tests/infrastructure/test_repositories.py tests/infrastructure/test_migration.py
uv --offline run --locked --no-sync pytest -q tests/presentation/test_orders_api.py tests/presentation/test_system_api.py
uv --offline lock --check
uv --offline run --locked --no-sync ruff check .
uv --offline run --locked --no-sync ruff format --check .
uv --offline run --locked --no-sync mypy app
uv --offline run --locked --no-sync pytest --collect-only -q
uv --offline run --locked --no-sync pytest -q

Kısıtlar:
Repository root ve approved scope dışına çıkma. Gerçek secret, credential, müşteri verisi, production/default database, external network, MCP veya subagent kullanma. Dependency install/sync, permission relaxation, bypass, persistent approval, destructive recovery ve remote delivery yok. M04 six-file configuration, personal/local/managed settings ve protected paths değiştirilemez. İnsan onayı veya actual evidence eksikse uydurma; dur ve eksik koşulu raporla.
Yalnız built-in Read/Glob/Grep ile onaylı repository source incelemesi; shell, file write, plan artifact, test execution, migration, Git mutation veya başka tool yok. Rapor yalnız conversation yanıtında. Candidate path listesi otomatik izin değildir. Existing 0001 revision, money_mapper, DB engine, repository/UoW contracts, dependency/lock files ve M04 six files default protected. New dependency, unrelated refactor veya new architecture layer önerme. Safe migration/downgrade unresolved ise bunu blocker olarak raporla.

Beklenen çıktı:
1. BR/AC traceability ve design decisions.
2. Exact existing paths to modify / exact new paths to create (her biri rationale).
3. Protected paths ve operation scope.
4. Layer-by-layer implementation sequence, DTO/API compatibility ve documentation changes.
5. Migration revision/parent, DDL strategy, physical integer/range constraint, populated upgrade/downgrade preservation ve nonzero guard.
6. T01–T22/MGT-01–MGT-08 test mapping, targeted/full commands, fixtures/cache scope.
7. Risks, recovery, stop conditions ve explicit G2 approval request.

Doğrulama:
Source evidence ve actual baseline ile planı karşılaştır. Exact files ve operations listesi dışında blanket approval isteme. Unexecuted migration veya tests successful gösterme. İnsan G2 kararı henüz verilmedi.

Durma koşulu:
Planı conversation'da sun ve dur. Gerçek G2 onayı olmadan file write veya shell yok.
```

### G2 — Human Plan Approval

İnsan actual planı LAB.md Bölüm 5.3 ile karşılaştırır: exact existing/new paths, protected paths, business/API semantics, DDL/revision/parent, populated upgrade/downgrade strategy, test coverage ve exact P05 command list. Migration method unresolved ise implementation başlatılmaz; clarification veya ayrı rehearsal kararı gerekir. Permission grant, G2 approval yerine geçmez.

**AC:** AC-04, AC-05, AC-22. **Gate:** G2.

## 5. D01-M05-P04 — Controlled Feature Implementation

**Amaç:** Approved feature changes ve test definitions oluşturmak.

**Ön koşul:** Gerçek G2 approval ve exact plan/allowlist mevcut. İnsan Manual Mode'u seçmiş ve effective permissions'ı kontrol etmiştir. Aşağıdaki placeholder'lar actual kayıtlarla doldurulur. G2 olmadan prompt uygulanmaz.

### Prompt

```text
Görev:
G2 ile onaylanan Order Discount Management feature'ını yalnız exact approved scope içinde implement et.

Bağlam:
Gerçek G2 approval: [İNSAN ONAY KAYDI]. Approved exact BR/AC, implementation plan, migration strategy, tests ve file allowlist: [İNSAN TARAFINDAN ONAYLI TAM İÇERİK VEYA AYNI OTURUMDAKİ NET REFERANS]. Actual baseline ve protected M04 manifest: [GERÇEK KAYIT]. Belirsiz/eksik onay ile başlama.

Kapsam:
Yalnız G2 approved existing/new paths. Domain validation/derived amounts, Application use case ve DTO, persistence/approved migration definition, Presentation endpoint/schema, approved test definitions ve relevant documentation. Existing contract behavior yalnız approved delta ile değişebilir. Small coherent edits; built-in file tools.

Kısıtlar:
Repository root ve approved scope dışına çıkma. Gerçek secret, credential, müşteri verisi, production/default database, external network, MCP veya subagent kullanma. Dependency install/sync, permission relaxation, bypass, persistent approval, destructive recovery ve remote delivery yok. M04 six-file configuration, personal/local/managed settings ve protected paths değiştirilemez. İnsan onayı veya actual evidence eksikse uydurma; dur ve eksik koşulu raporla.
Shell, test execution, migration execution, formatting command, API startup, Git command, stage/commit yok. Exact approved paths dışına yazma. Test silme, assertion weaken, skip/xfail ekleme, isolation bypass yok. Existing 0001 değiştirilmez; M04 six-file bytes korunur. New path veya scope change gerekli ise dur, revised G2 iste. Normal tool approval reddedilirse alternatif yöntem deneme.

Beklenen çıktı:
1. Actual modified/created files ve her değişikliğin BR/AC gerekçesi.
2. Domain/API/persistence implementation özeti.
3. Migration definition ve safety guard; execution sonucu değildir.
4. Added/updated test definitions, existing contract test delta.
5. Known risks, blocked operations ve separate P05 verification request.

Doğrulama:
Yalnız gerçek file tool results ve approved scope üzerinden raporla. New untracked files da human content review'a dahil edilir. Tests passed veya migration successful iddia etme. Actual diff/hash insan kontrolündedir.

Durma koşulu:
Onaylı implementation tamamlandığında veya ilk blocker/ret/scope değişiminde dur; P05'i kendin başlatma.
```

**İnsan checkpoint:** LAB.md Bölüm 5.4 ile actual changed paths, tracked diff, new untracked content ve M04/protected state doğrulanır. P04'te test veya migration çalıştırılmaz. Scope deviation varsa durulur. P05 ayrı authorization gerektirir.

**AC:** AC-05, AC-06, AC-07–AC-17 (implementation candidate; actual behavior P05'te), AC-22. **Gate:** G3.

## 6. D01-M05-P05 — Testing & Quality Gate Verification

**Amaç:** Actual isolated tests ve quality results toplamak; implementation değişikliği yapmamak.

**Ön koşul:** Human P04 scope checkpoint tamamlandı. G2 exact command list, preinstalled environment ve temp DB isolation kontrol edildi. İnsan ayrı P05 authorization verir.

Aynı block önce TARGETED phase ile uygulanır. Targeted commands başarılı ise insan actual output'u inceler, FULL phase için ayrı approval kaydeder ve aynı prompt'u FULL olarak tekrar kullanır. TARGETED failure sonrası FULL'a geçilmez. Böylece her phase ayrı tool authorization ve stop condition taşır.

### Prompt

```text
Görev:
Ayrı insan onaylı verification phase'i yürüt ve gerçek command/test evidence raporla. Source correction yapma.

Bağlam:
P04 actual changed paths ve human scope review: [GERÇEK KAYIT]. G2 exact command allowlist: [GERÇEK LİSTE]. P05 ayrı insan execution authorization: [GERÇEK ONAY]. Phase: [TARGETED veya FULL]. FULL için successful TARGETED evidence ve ayrı human checkpoint: [GERÇEK KAYIT]. Actual preinstalled offline environment, approved temp DB isolation ve root doğrulandı: [GERÇEK KAYIT].

Kapsam:
Yalnız belirtilen phase ve exact approved commands; normal shell approval her command için geçerlidir. TARGETED candidate forms (yalnız approved exact paths):
uv --offline run --locked --no-sync pytest -q tests/domain/test_order.py tests/domain/test_limits.py
uv --offline run --locked --no-sync pytest -q tests/application/test_order_service.py tests/application/test_dtos.py tests/application/test_order_concurrency.py
uv --offline run --locked --no-sync pytest -q tests/infrastructure/test_mappers.py tests/infrastructure/test_repositories.py tests/infrastructure/test_migration.py
uv --offline run --locked --no-sync pytest -q tests/presentation/test_orders_api.py tests/presentation/test_system_api.py

FULL candidate forms (yalnız TARGETED success + insan checkpoint sonrası):
uv --offline lock --check
uv --offline run --locked --no-sync ruff check .
uv --offline run --locked --no-sync ruff format --check .
uv --offline run --locked --no-sync mypy app
uv --offline run --locked --no-sync pytest --collect-only -q
uv --offline run --locked --no-sync pytest -q

Required functional scenarios:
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

Required migration scenarios:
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

Kısıtlar:
Repository root ve approved scope dışına çıkma. Gerçek secret, credential, müşteri verisi, production/default database, external network, MCP veya subagent kullanma. Dependency install/sync, permission relaxation, bypass, persistent approval, destructive recovery ve remote delivery yok. M04 six-file configuration, personal/local/managed settings ve protected paths değiştirilemez. İnsan onayı veya actual evidence eksikse uydurma; dur ve eksik koşulu raporla.
Source/test/doc/config edit yok. --offline ve --no-sync korunur; install/sync veya network yok. Command chaining, redirection, arbitrary scripts ve direct CLI migration/default DB yok. Pytest migration tests yalnız explicit temporary synthetic DB; 0001 populated fixture, FK integrity ve downgrade guard. Yalnız approved disposable cache/temporary test artifacts. Actual path/command/phase eksikse çalıştırma. İlk failure/ret/isolation belirsizliğinde dur. TARGETED başarılı olsa bile FULL otomatik başlatılmaz.

Beklenen çıktı:
1. Phase, exact command, working directory, exit code ve actual outputs.
2. Actual T01–T22/MGT-01–MGT-08 evidence mapping (unexecuted not run/BLOCKED).
3. Failures, skips, warnings ve remaining risks.
4. FULL phase'de baseline/current collected identifiers/count ve approved old→new contract-test mapping; existing behavior coverage korunmuş mu?
5. Static quality results ve next human checkpoint recommendation.

Doğrulama:
Actual tool output olmadan PASS verme. Test count artışı regression preservation değildir. MGT-01–MGT-08 populated data/revision/FK/state evidence ayrı değerlendirilir. No-op ve concurrency final state kanıtı gerekir. İnsan protected paths ve hashes'ı ayrıca doğrular.

Durma koşulu:
TARGETED tamamlandığında dur ve FULL için ayrı insan onayı iste. FULL tamamlandığında actual report ile dur. İlk failure'da dur; correction, rerun, G4 veya Git delivery başlatma.
```

**Verification:** T01–T22 ve MGT-01–MGT-08 senaryo tanımları actual pytest count değildir. Collected identifiers, exit codes, actual outputs ve failed/blocked koşullar kaydedilir. Full regression, Ruff, format, mypy ve lock check actual results gerektirir. No source correction; correction ayrı P04 approval cycle ve ilgili re-verification.

**AC:** AC-07–AC-20, AC-22. **Gate:** G3 sonrası ayrı verification authorization.

## 7. D01-M05-P06 — Code Review & Acceptance Evaluation

**Amaç:** Source-backed read-only review ve human acceptance recommendation.

**Ön koşul:** Actual G2 plan, P04 changes, P05 evidence ve human final scope/hash checks hazır; failed verification varsa issue evidence ile review yapılabilir fakat acceptance önerilmez. Plan Mode.

### Prompt

```text
Görev:
Approved feature için read-only code review ve Acceptance Criteria evaluation hazırla.

Bağlam:
P01 reviewed business contract, G2 final approved plan/allowlist, P04 actual changed files, P05 actual targeted/full outputs, migration evidence ve human diff/hash evidence: [GERÇEK KAYITLAR]. Yeni session ise bu context insan tarafından sağlanır; önceki agent summary yeterli kanıt değildir.

Kapsam:
Approved source/test/doc/migration files, new untracked files dahil actual diff/content, baseline comparison, T01–T22/MGT-01–MGT-08 evidence, protected paths ve aşağıdaki acceptance matrix:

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

Kısıtlar:
Repository root ve approved scope dışına çıkma. Gerçek secret, credential, müşteri verisi, production/default database, external network, MCP veya subagent kullanma. Dependency install/sync, permission relaxation, bypass, persistent approval, destructive recovery ve remote delivery yok. M04 six-file configuration, personal/local/managed settings ve protected paths değiştirilemez. İnsan onayı veya actual evidence eksikse uydurma; dur ve eksik koşulu raporla.
Yalnız built-in Read/Glob/Grep ile onaylı repository source incelemesi; shell, file write, plan artifact, test execution, migration, Git mutation veya başka tool yok. Rapor yalnız conversation yanıtında. Düzeltme veya test rerun yapma. Unresolved blocking correctness/security/data-loss finding ve failed mandatory AC için acceptance önerme. Human G4 kararını kendin verme. AC-23/AC-24 henüz insan kararı/delivery gerektirebilir.

Beklenen çıktı:
1. Findings: severity, file/symbol, BR/AC, actual evidence, impact, proposed correction.
2. Correctness, architecture, API compatibility, migration, concurrency, tests, security ve maintainability review.
3. AC-01–AC-24 için actual PASS/FAIL/BLOCKED/N/A veya henüz pending human decision.
4. Required correction scope ve re-verification proposal (varsa).
5. READY FOR HUMAN ACCEPTANCE / INCOMPLETE / BLOCKED recommendation ve remaining risks.

Doğrulama:
AC-01–AC-22 adequate evidence olmadan READY verme. AC-23 G4/G5 record; AC-24 yalnız ayrı authorized commit varsa değerlendirilir, no-commit N/A ancak insan doğrular. Blocking finding veya failed mandatory AC insan tarafından waiver ile PASS yapılamaz. Missing evidence ile test failure ayrılır.

Durma koşulu:
Read-only review report sonrası dur. Correction ayrı G2/G3 ve retest; G4 insan kararı ayrıdır.
```

**Verification:** Findings severity/path/BR/AC/evidence ile kaydedilir. Correction ayrı revised G2/G3 approval ve targeted/full re-verification gerektirir. G4 kararı insan tarafından ayrıca kaydedilir.

**AC:** AC-06–AC-23 (AC-23 insan kararıyla tamamlanır). **Gate:** G4.

## 8. D01-M05-P07 — Git Delivery Preparation

**Amaç:** G4 accepted final change için read-only delivery report hazırlamak.

**Ön koşul:** Gerçek G4 acceptance, actual final diff/new-file inventory, original parent ve protected manifest insan tarafından doğrulanmış. Plan Mode. G5 ayrı ve henüz verilmemiş olabilir.

### Prompt

```text
Görev:
Read-only Git Delivery Preparation raporu hazırla; staging veya commit yapma.

Bağlam:
Actual G4 human acceptance: [GERÇEK KARAR]. Approved final feature diff ve exact changed/new paths, baseline HEAD/branch, M04/protected manifests, actual verification ve remaining risks: [GERÇEK KAYITLAR]. G5 authorization henüz ayrı insan kararıdır.

Kapsam:
İnsan tarafından sağlanan git status/diff, new-file content ve accepted scope üzerinden exact staging candidates, proposed English commit message, parent ref ve local delivery readiness. Eksik evidence varsa blocker raporla.

Kısıtlar:
Repository root ve approved scope dışına çıkma. Gerçek secret, credential, müşteri verisi, production/default database, external network, MCP veya subagent kullanma. Dependency install/sync, permission relaxation, bypass, persistent approval, destructive recovery ve remote delivery yok. M04 six-file configuration, personal/local/managed settings ve protected paths değiştirilemez. İnsan onayı veya actual evidence eksikse uydurma; dur ve eksik koşulu raporla.
Yalnız built-in Read/Glob/Grep ile onaylı repository source incelemesi; shell, file write, plan artifact, test execution, migration, Git mutation veya başka tool yok. Rapor yalnız conversation yanıtında. Git mutation, git add, git commit, push, amend, tag, PR, merge, hook execution veya broad staging yok. M04 six untracked files, personal config, database/cache ve unrelated artifacts delivery scope dışında. G4 kabulü yoksa delivery ready deme.

Beklenen çıktı:
1. Actual accepted feature paths ve excluded paths.
2. Original parent/branch ve pre-delivery staged state.
3. Proposed exact staging list ve English commit message.
4. Hook/permission risks ve G5 human approval request.
5. G5 denied/not authorized durumunda no-commit evidence ve M06 committed handoff NOT READY.

Doğrulama:
Yalnız actual human Git/hash evidence'a dayan; commit hash veya Git execution sonucu uydurma. P07 bir delivery planıdır, execution değildir.

Durma koşulu:
Read-only delivery report ile dur. İnsan ayrı G5 kararı verip LAB.md Bölüm 5.8 işlemlerini kendisi yürütür.
```

**Verification:** Actual staging candidate paths G4 accepted changes ile eşleşir. Commit message English. M04 files, temporary databases, caches ve kişisel config excluded. P07 agent'ı hiçbir Git operation yürütmez.

**AC:** AC-22, AC-23, AC-24 (koşullu). **Gate:** G5 öncesi.

## 9. Human G5 Delivery & M06 Handoff

Bu bölüm agent prompt'u değildir. İnsan [LAB.md](LAB.md) Bölüm 5.8 ve 7.2 ile actual pre-delivery scope, staged diff, Git hooks, original HEAD/branch ve exact approved paths'i kontrol eder. Ayrı G5 authorization olmadan staging veya commit yoktur. G5 sonrası yalnız explicit accepted feature paths stage edilir; staged review sonrası ayrı local commit confirmation korunur. Broad staging, commit -a, amend, push, PR veya merge yapılmaz.

Commit sonrası actual parent/hash/diff, accepted final content, staged empty, tracked clean ve M04 six-file manifest tekrar doğrulanır. No-commit durumunda delivery NOT AUTHORIZED, AC-24 N/A yalnız gerçek no-commit evidence ile. G5 authorized ancak execution failed/blocked ise N/A değil actual FAIL/BLOCKED. M06 committed baseline yalnız G4 accepted feature + G5 authorized verified local commit + M04 manifest + actual verification evidence ile hazır olur.

## 10. Acceptance traceability ve final report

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

AC-01–AC-23 zorunludur. AC-24 koşullu Git delivery criterion: G5 not authorized ve actual no-commit evidence varsa N/A; authorized delivery failed/blocked ise FAIL/BLOCKED, onaysız commit FAIL. READY FOR HUMAN ACCEPTANCE yalnız AC-01–AC-22 actual evidence ile karşılandığında; G4 ve G5 insan kararları ayrı kaydedilir. Failed core AC waiver ile PASS olmaz. Nihai rapor actual commands, changed files, test identifier delta, risks, acceptance/delivery state ve M06 handoff kararını içerir.

Ortak standart: [TRAINING-STANDARDS.md](../../TRAINING-STANDARDS.md).

**Durum:** Prompt tasarımı hazırdır. Actual implementation, test execution, migration/downgrade, concurrency, static quality results, G4/G5 human decisions ve M06 handoff gerçek rehearsal ile doğrulanacaktır. Application repository'de bu doküman geliştirilirken değişiklik yapılmaz.
