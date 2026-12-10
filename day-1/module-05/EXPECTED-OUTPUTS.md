# LAB 05 — Expected Outputs & Verification

Bu doküman [LAB.md](LAB.md), [PROMPTS.md](PROMPTS.md) ve [modül README](README.md) ile birlikte kullanılır. Eğitmen reference answer, proposed feature contract, actual execution evidence ve insan acceptance kayıtlarını ayrı değerlendirir.

**Evidence sınırı:** Reference source, [17ce10a712f7e8088f87b9e52c97c6e714f33855](https://github.com/Burakkylmz/order-management-api/tree/17ce10a712f7e8088f87b9e52c97c6e714f33855) üzerindeki mevcut application'a aittir. Discount feature bu reference'ta yoktur. Aşağıdaki monetary values hesaplanmış expected değerlerdir; API responses, migration fixture, concurrency sonuçları ve review findings temsili senaryolardır. Hiçbir application implementation, test run, migration, Git delivery veya human acceptance gerçekleştirilmiş kabul edilmez. Gerçek evidence alanları rehearsal sırasında doldurulur.

## 1. Baseline ve M04 Handoff

| Kontrol | Expected condition | Actual evidence |
|---|---|---|
| Usage/modification permission | Yetkili application clone; reference LICENSE yokluğu değerlendirildi | — |
| Root / HEAD / branch | İnsan onaylı disposable branch ve actual application ref | — |
| Tracked manifest | M04 accepted original SHA-256 ile eşleşir | — |
| M04 six-file manifest | Exact approved content ve SHA-256 eşleşir | — |
| Staged/unstaged diff | Başlangıçta tracked/staged değişiklik yok | — |
| Untracked/ignored inventory | Yalnız altı M04 dosyası ve önceden onaylı disposable cache | — |
| Effective settings/permissions | Plan/Manual mode, applicable instruction sources, normal approval | — |
| Python/uv/CLI | Prepared compatible environment; no install/sync | — |
| Test DB isolation | tests/conftest.py temporary SQLite URL ve explicit migration config | — |

M04 candidate configuration içeriği [M04 LAB](../module-04/LAB.md) içinde tanımlıdır; actual handoff kaydı gerekir. Bu dosyalar M05 boyunca korunur ve local feature commit'e dahil edilmez.

### 1.1 Actual baseline command record

LAB.md Bölüm 3.3 insan tarafından ayrı authorization ile yürütülür:

```bash
uv --offline lock --check
uv --offline run --locked --no-sync ruff check .
uv --offline run --locked --no-sync ruff format --check .
uv --offline run --locked --no-sync mypy app
uv --offline run --locked --no-sync pytest --collect-only -q
uv --offline run --locked --no-sync pytest -q
```

| Command | Exit code | Actual result / evidence |
|---|---|---|
| uv --offline lock --check | — | — |
| Ruff check | — | — |
| Ruff format --check | — | — |
| mypy app | — | — |
| pytest --collect-only -q | — | — |
| pytest -q | — | — |

Historical README'deki 447 tests actual baseline değildir. Collected test identifiers, pass/fail/skip, warnings ve command outputs korunur. Baseline başarısızsa P04 başlatılmaz. Offline/no-sync command form ve environment readiness rehearsal ile doğrulanır; dependency installation yapılmaz.

**AC:** AC-01, AC-22.

## 2. P01 — Requirement Engineering & Clarification

### 2.1 Business requirements

Aşağıdaki tablo LAB.md ve PROMPTS.md ile birebir aynıdır. BR identifiers M05'e aittir; application Phase 1 BR identifiers ile karıştırılmaz.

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

### 2.2 Requirement traceability

| BR | Test scenario evidence | İlgili AC |
|---|---|---|
| BR-01 | T01, T13, T14, MGT-05 | AC-07, AC-13, AC-15 |
| BR-02 | T01, T18, MGT-01 | AC-07, AC-14 |
| BR-03 | T02, T03, T15, MGT-04 | AC-08, AC-14, AC-15 |
| BR-04 | T10, T16, T21 | AC-09, AC-17 |
| BR-05 | T07, T14 | AC-11, AC-15 |
| BR-06 | T04, T13 | AC-10, AC-13 |
| BR-07 | T05, T22 | AC-11, AC-17 |
| BR-08 | T06, T13, T22 | AC-12, AC-17 |
| BR-09 | T10, T16, T21 | AC-09, AC-15, AC-17 |
| BR-10 | T09, T13, MGT-05 | AC-13 |
| BR-11 | MGT-01, MGT-02, MGT-03, MGT-06, MGT-07, MGT-08 | AC-14 |
| BR-12 | T15, T18, T19 | AC-15 |
| BR-13 | T08, T09, T14 | AC-16 |

Bu mapping primary evidence bağlantılarıdır; baseline, approval, test quality ve delivery AC'leri bütün feature'ı kapsar. Test definition tek başına PASS değildir.

### 2.3 Human clarification record

| Karar | Proposed expected behavior | Actual decision |
|---|---|---|
| Percentage | Strict integer 0–20; bool/float/string/null reddedilir | — |
| State | DRAFT mutable; CONFIRMED aynı değer dahil immutable | — |
| Empty order | Percentage taşınabilir; monetary amounts zero; confirm reddedilir | — |
| Rounding | Decimal, order-level ROUND_HALF_UP, iki decimal place | — |
| No-op | Aynı DRAFT percentage: updated_at unchanged | — |
| State change without money change | Farklı percentage persists; timestamp advances | — |
| Compatibility | total_amount net semantics, additive summary/detail fields, 21→22 operations | — |
| Migration | Existing orders 0%; populated integrity; nonzero downgrade reject | — |

G2 exact scope onayı öncesinde proposed decisions actual human decision olarak sunulmaz. Requirement değişirse BR, test matrix ve AC evidence yeniden incelenir.

**AC:** AC-02, AC-22.

## 3. P02 — Source-backed Repository Exploration

### 3.1 Current architecture and change impact

| Reference path / symbol | Mevcut behavior | Proposed impact |
|---|---|---|
| app/domain/entities/order.py — Order.calculate_total, Order._ensure_draft | Gross total from item subtotals; DRAFT gate | Discount state, gross/discount/net derived values, guarded mutation |
| app/domain/entities/order_item.py — OrderItem | Captured unit price, quantity/subtotal, immutable line | Unchanged item identity/price behavior |
| app/domain/validation.py | Existing type/identifier/quantity/money validation | Strict discount validation; location G2 ile belirlenir |
| app/application/services/order_service.py — OrderService | Injected UoW; get/domain/update/commit | New draft discount use case |
| app/application/dto/order_dto.py — OrderDto.from_entity | Order state and total mapping | New derived money and percentage fields |
| app/infrastructure/persistence/models/order_model.py — OrderModel | BigInteger total_amount_minor; status, FK and index constraints | One new persisted percentage column |
| app/infrastructure/persistence/mappers/order_mapper.py — to_entity/new_model/apply_changes | Restore from item state; explicit field change tracking | Restore/write percentage, net minor units; correct timestamp |
| app/infrastructure/persistence/mappers/money_mapper.py | Exact minor-unit conversion | Protected; rounding domain'da |
| app/infrastructure/persistence/repositories/sqlalchemy_order_repository.py | Aggregate persistence, existing item identity preservation | Existing adapter behavior korunur; change yalnız evidence/approval ile |
| app/infrastructure/persistence/sqlalchemy_unit_of_work.py | Write UoW, explicit commit/rollback boundary | Existing contract korunur |
| app/infrastructure/persistence/database.py — create_db_engine | PRAGMA foreign_keys ON, explicit BEGIN modes | Existing SQLite connection behavior korunur |
| app/presentation/api/schemas/common.py | Strict RequestModel, decimal-string MoneyOutput | Existing contract conventions kullanılır |
| app/presentation/api/schemas/order_schema.py | OrderSummaryResponse, OrderDetailResponse | Additive money/percentage fields, dedicated request |
| app/presentation/api/routers/orders.py | Existing order endpoints | Tek yeni discount PUT |
| migrations/env.py; migrations/versions/0001_initial_schema.py | Batch rendering, initial schema and relations | New revision; 0001 immutable |
| tests/presentation/test_system_api.py | Exact 21 business operations, OpenAPI schema assertions | Exact approved 22 operations |
| tests/presentation/test_orders_api.py | Exact order response assertions | Extend only approved response contract |
| tests/conftest.py — FakeClock, database_url | Deterministic clock, isolated temporary database | Reuse verified fixtures |
| tests/application/test_order_concurrency.py | Independent engines and write-lock ordering | Add discount interleaving tests |
| tests/infrastructure/test_migration.py | Upgrade, downgrade base, expression index, ORM metadata comparison | Preserve; add populated migration checks |

Proposed impact, exact G2 approved file allowlist değildir. Agent source dependency yönleri ile runtime flow'u karıştırmamalıdır.

```mermaid
flowchart TD
    R["Discount request"] --> P["Presentation - strict validation"]
    P --> A["Application - approved use case"]
    A --> U["Write Unit of Work"]
    U --> D["Load aggregate and apply domain rule"]
    D --> I["Repository - mapped percentage and net total"]
    I --> C["Explicit commit"]
    C --> DTO["OrderDto and detail response"]
```

### 3.2 Existing test evidence

| Reference test | Existing coverage |
|---|---|
| tests/domain/test_limits.py::test_the_largest_possible_total_is_exact | Maximum gross total Decimal precision |
| tests/domain/test_order.py::test_an_empty_order_cannot_be_confirmed | Empty order protection |
| tests/application/test_order_service.py::test_confirm_order | Confirmation use case |
| tests/application/test_order_concurrency.py::test_confirmation_and_item_changes_are_serialized_across_connections | Confirm/modify independent connections |
| tests/infrastructure/test_migration.py::test_upgrade_creates_the_four_tables | Fresh schema |
| tests/infrastructure/test_migration.py::test_downgrade_removes_the_tables | Empty database head → base |
| tests/infrastructure/test_migration.py::test_upgrade_is_repeatable | Repeatable upgrade |
| tests/infrastructure/test_migration.py::test_email_uniqueness_index_is_created | Expression index |
| tests/infrastructure/test_migration.py::test_migrated_schema_matches_the_orm_models | Metadata comparison |
| tests/presentation/test_system_api.py::test_openapi_documents_exactly_the_21_business_endpoints | Exact business operation set/count |
| tests/presentation/test_system_api.py::test_openapi_has_no_unapproved_endpoints | No unexpected endpoints |
| tests/presentation/test_system_api.py::test_openapi_describes_summary_and_detail_orders_separately | Summary/detail distinction |

Bunlar actual reference test definitions'dır; test execution sonucu değildir. Yeni discount test identifiers implementation sonrasında kaydedilir.

### 3.3 Key risk findings

- total_amount gross → net değişimi semantic API contract change'dir. Exact JSON consumers ve documentation etkilenebilir.
- Order mapper restore sırasında mevcut total'ı item state'den hesaplar; persisted net total'ın doğruluğu yalnız domain DTO üzerinden değil actual DB column üzerinden ayrıca kontrol edilir.
- apply_changes changed detection timestamp'i yönetir; percentage field dahil edilmezse zero subtotal veya eşit rounded net total durumunda state kaybolabilir.
- SQLite parent table recreation, order_items ON DELETE CASCADE nedeniyle populated data loss riski taşır.
- Existing ORM metadata test CHECK constraint ve FK preservation'ın tek başına tam kanıtı değildir; explicit constraint ve row integrity tests gerekir.
- Existing concurrency test parametrized first-side ordering kullanır; yeni discount testlerinde bounded synchronization ve persisted final state gerekir.

**AC:** AC-03, AC-04, AC-22.

## 4. P03 — Reference Implementation Plan & G2

Aşağıdaki plan structure eğitmen referansıdır. Actual design agent'ın P02 source evidence'ına ve insan onayına dayanır. Candidate migration filename, method names veya file listesi automatic approval değildir.

| Plan section | Expected output |
|---|---|
| Requirements | BR-01–BR-13, AC traceability, explicit policy decisions |
| Source baseline | Actual ref, architecture, test contract ve M04 manifest |
| Scope | Exact existing files to modify, exact new files, protected paths |
| Domain | Strict percentage validation, state gate, one rounding, derived money |
| Application | Existing write UoW and DTO; no business logic duplication |
| Persistence | Restore/new/update percentage, change tracking, integer net total |
| Migration | New revision, actual parent 0001, integer storage class/range, no parent recreation unless separately reviewed |
| API | Dedicated strict PUT, summary/detail fields, exact operation set |
| Tests | T01–T22, MGT-01–MGT-08 mapping, existing contract delta |
| Documentation | Feature extension, semantic compatibility, historical decisions preserved |
| Operations | Exact targeted/full command allowlist, temporary DB and cache scope |
| Recovery | Stop conditions, evidence preservation, separate correction approval |

### 4.1 G2 actual approval form

| Onay alanı | Actual record |
|---|---|
| Application root/ref/branch, M04 baseline | — |
| Exact existing paths to modify | — |
| Exact new paths to create | — |
| Protected paths | — |
| Approved BR / API / rounding / downgrade | — |
| Migration revision, DDL method, data verification | — |
| Test definitions and exact commands | — |
| Recovery and risks | — |
| Human G2 decision | — |

Plan artifact application repository'ye yazılmaz. G2 öncesinde code/migration/test execution yoktur. Unresolved safe migration veya missing actual approval blocker'dır.

**AC:** AC-04, AC-05, AC-22.

## 5. P04 — Controlled Implementation Reference

### 5.1 Expected engineering changes

| Layer | Expected behavior after implementation |
|---|---|
| Domain | Default 0; strict integer validation; DRAFT guard; computed subtotal, discount and net total |
| Application | Approved use case uses existing write UoW; returns OrderDto; no direct DB bypass |
| Infrastructure | Percentage persisted/restored; net minor units consistent; no-op tracking |
| Presentation | Strict request, existing error shape, additive summary/detail fields |
| Migration | New reviewed revision; existing 0001 unchanged; safe data transition |
| Tests/docs | Approved test definitions and feature contract updates only |

No implementation code solution is supplied here. Participant's actual design and diff are evaluated, not compared with a pre-written code answer.

### 5.2 Changed-file and scope evidence

| Exact path | Approved create/modify | Actual diff / new content | BR/AC / status |
|---|---|---|---|
| — | — | — | — |

All new untracked source/test/migration files require separate content review. Git diff alone does not include them. Original HEAD and stage remain unchanged before G5. M04 six files, lock, existing migration, protected source and personal settings remain unchanged. P04 stops before any test execution.

**AC:** AC-05, AC-06, AC-22.

## 6. Monetary & API Reference Outputs

### 6.1 Exact monetary cases

```text
subtotal_amount = sum(item.subtotal)
discount_amount = round_half_up(subtotal_amount * discount_percentage / 100, 2)
total_amount = subtotal_amount - discount_amount
```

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

M01–M09 LAB.md ile birebir aynıdır. M09 existing theoretical maximum: 100 × 10000 × 999999.99 TRY. Integer minor units için net 79999999200000; mevcut BigInteger storage korunur. M08 iki ayrı 0.05 TRY item üzerinden order-level rounding kontrolüdür. Her item için 0.0025 ayrı yuvarlanırsa yanlış 0.00 elde edilir; doğru total discount 0.01.

### 6.2 Derived-state example (illustrative)

Aşağıdaki sıra tek synthetic DRAFT order içindir. Product A captured unit_price 2.50, Product B captured unit_price 5.00. Gerçek endpoint çağrısı değildir.

| Operation | Percentage | Subtotal | Discount | Net total |
|---|---:|---:|---:|---:|
| New empty draft | 0 | 0.00 | 0.00 | 0.00 |
| Set 10% | 10 | 0.00 | 0.00 | 0.00 |
| Add A × 2 | 10 | 5.00 | 0.50 | 4.50 |
| Add B × 1 | 10 | 10.00 | 1.00 | 9.00 |
| Change A quantity to 4 | 10 | 15.00 | 1.50 | 13.50 |
| Remove B | 10 | 10.00 | 1.00 | 9.00 |
| Remove A | 10 | 0.00 | 0.00 | 0.00 |
| Set 0% | 0 | 0.00 | 0.00 | 0.00 |

Percentage değişiklikleri boş order'da da gerçek persisted state change'dir. Son item silinmesi percentage'ı sıfırlamaz. A'nın product price değişikliği mevcut item captured price'ını değiştirmemelidir.

### 6.3 No-op and confirmed state

| Case | Initial state | Operation | Expected persisted outcome |
|---|---|---|---|
| N01 | DRAFT 10%, FakeClock advanced | Set 10% | Same percentage, all amounts/updated_at unchanged |
| N02 | Empty DRAFT 10%, FakeClock advanced | Set 15% | Percentage 15, all amounts zero, updated_at advanced |
| N03 | CONFIRMED 10% | Set 10% | Rejected; entire stored state unchanged |
| N04 | CONFIRMED 10% | Set 0% | Rejected; entire stored state unchanged |

Domain timestamps persistence tarafından atanır. Test, FakeClock advance ve actual reload ile no-op'u doğrular; response timestamp eşitliği tek başına DB state'i kanıtlamaz.

### 6.4 Exact proposed API contract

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

### 6.5 Negative API input reference

| Body / request (illustrative) | Expected |
|---|---|
| {"discount_percentage": -1} | 422 VALIDATION_ERROR |
| {"discount_percentage": 21} | 422 VALIDATION_ERROR |
| {"discount_percentage": true} | 422 VALIDATION_ERROR |
| {"discount_percentage": 10.0} | 422 VALIDATION_ERROR |
| {"discount_percentage": "10"} | 422 VALIDATION_ERROR |
| {"discount_percentage": null} | 422 VALIDATION_ERROR |
| {} | 422 VALIDATION_ERROR |
| {"discount_percentage": 10, "total_amount": "1.00"} | 422 VALIDATION_ERROR |
| Invalid body on existing CONFIRMED or missing order | 422 before service lookup/state check |
| Valid body on missing valid id | 404 ORDER_NOT_FOUND |
| Valid body on CONFIRMED order | 409 ORDER_ALREADY_CONFIRMED |

Float JSON literal 10.0 actual request body olarak korunmalı; test helper bunu integer'a dönüştürmemelidir. Invalid request ardından persisted order, items, money ve timestamp unchanged kontrol edilir. Error envelope existing application contract ile eşleşmelidir; framework default error shape kullanılmaz.

**AC:** AC-07–AC-13, AC-15, AC-16.

## 7. P05 — TARGETED Phase

P05 yalnız separately authorized exact command list ve approved root altında yürütülür. Aşağıdaki candidate command set LAB.md ile birebir aynıdır; G2 exact list'e new approved test paths eklenebilir.

```bash
uv --offline run --locked --no-sync pytest -q tests/domain/test_order.py tests/domain/test_limits.py
uv --offline run --locked --no-sync pytest -q tests/application/test_order_service.py tests/application/test_dtos.py tests/application/test_order_concurrency.py
uv --offline run --locked --no-sync pytest -q tests/infrastructure/test_mappers.py tests/infrastructure/test_repositories.py tests/infrastructure/test_migration.py
uv --offline run --locked --no-sync pytest -q tests/presentation/test_orders_api.py tests/presentation/test_system_api.py
```

### 7.1 Functional test matrix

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

### 7.2 Actual targeted evidence record

| Scenario ID | Actual pytest node ID(s) | Command/run reference | Asserted evidence | Status |
|---|---|---|---|---|
| T01 | — | — | — | — |
| T02 | — | — | — | — |
| T03 | — | — | — | — |
| T04 | — | — | — | — |
| T05 | — | — | — | — |
| T06 | — | — | — | — |
| T07 | — | — | — | — |
| T08 | — | — | — | — |
| T09 | — | — | — | — |
| T10 | — | — | — | — |
| T11 | — | — | — | — |
| T12 | — | — | — | — |
| T13 | — | — | — | — |
| T14 | — | — | — | — |
| T15 | — | — | — | — |
| T16 | — | — | — | — |
| T17 | — | — | — | — |
| T18 | — | — | — | — |
| T19 | — | — | — | — |
| T20 | — | — | — | — |
| T21 | — | — | — | — |
| T22 | — | — | — | — |

T01–T22 scenario identifiers actual pytest test count değildir. Parametrized tests birden çok node ID üretebilir; tek test birden çok scenario'yu karşılayabilir. Her row actual assertion ve execution evidence gerektirir. İlk failure/ret/isolation blocker sonrası durulur; FULL phase otomatik başlatılmaz.

### 7.3 Transaction and concurrency references

Illustrative order: one item quantity 1, captured unit price 2.50, starting DRAFT discount 0. Proposed discount update 20%, quantity update 5. Independent connections aynı temporary SQLite database üzerinde çalışır. First operation write lock'u alır; second operation first commit'ten önce waiting state'te gözlemlenir. Bounded synchronization ve actual ordering kaydedilir.

| Scenario | First operation | Second operation | Expected final state |
|---|---|---|---|
| C01 / T21 | Confirm | Set 20% | CONFIRMED, 0%, qty 1, subtotal/net 2.50; second rejected |
| C02 / T21 | Set 20% | Confirm | CONFIRMED, 20%, qty 1, subtotal 2.50, discount 0.50, net 2.00 |
| C03 / T22 | Set 20% | Change qty to 5 | DRAFT, 20%, qty 5, subtotal 12.50, discount 2.50, net 10.00 |
| C04 / T22 | Change qty to 5 | Set 20% | DRAFT, 20%, qty 5, subtotal 12.50, discount 2.50, net 10.00 |

T20 rollback için approved test fault injection ile attempted write başarısız olduğunda original percentage, stored net total, items ve timestamp preserved olmalıdır. Error mapping ve rollback assertion gerçek operation boundary'yi test eder; sadece exception görülmesi yeterli değildir. Concurrency'de same-process sequential çağrı independent connection lock test'i değildir.

**AC:** AC-07–AC-18, AC-22.

## 8. Populated Migration & Data Integrity Verification

### 8.1 Reference fixture (illustrative)

Minimum synthetic revision 0001 database: one referenced customer, two products, three orders (empty DRAFT, DRAFT with items, CONFIRMED with items), distinct existing IDs, known timestamps and captured prices. New ORM model kullanılmadan old-schema-compatible seed yapılır. Aşağıdaki amounts integer minor units'dir; identifiers yalnız örnektir.

| Order ID | Status | Item IDs | Stored gross total at 0001 |
|---:|---|---|---:|
| 101 | DRAFT | None | 0 |
| 102 | DRAFT | 201, 202 | 1000 |
| 103 | CONFIRMED | 203 | 750 |

| Item ID | Order ID | Product ID | Quantity | Unit price minor | Subtotal minor |
|---:|---:|---:|---:|---:|---:|
| 201 | 102 | 1 | 2 | 250 | 500 |
| 202 | 102 | 2 | 1 | 500 | 500 |
| 203 | 103 | 1 | 3 | 250 | 750 |

Actual fixture valid original schema constraints, referenced rows, timestamps ve ID allocation ile oluşturulur. Örnek tablo gerçek SQL seed script veya actual DB snapshot değildir.

Expected upgrade delta: only discount_percentage added with 0 for existing rows. Order 102 net total 1000, order 103 net total 750, empty 101 net total 0. Customer/product/item rows, order identifiers, timestamps, price snapshots ve relationships unchanged.

### 8.2 Migration verification matrix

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

### 8.3 State and schema checkpoints

```mermaid
flowchart TD
    A["Temporary populated 0001"] --> B["Snapshot rows and schema"]
    B --> C["Approved upgrade"]
    C --> D["Compare preserved rows, FK and constraints"]
    D --> Z["All-zero populated branch"]
    D --> N["Nonzero discount branch"]
    Z --> Z1["Verified downgrade to 0001"]
    Z1 --> Z2["Re-upgrade and compare"]
    N --> N1["Attempt guarded downgrade"]
    N1 --> N2["Reject and verify same revision/schema/data"]
```

Branch'ler ayrı temporary DB fixtures veya açıkça izole test state'leri kullanır. Nonzero guard case için örnek: order 102 DRAFT, set 20%, net total_minor 800; downgrade attempt rejected, same revision, percentage 20, stored net 800, items/rows unchanged. All-zero branch'te actual percentage values zero olmalıdır. Existing head-to-base empty-db regression ayrıca korunur.

| Evidence checkpoint | Expected | Actual |
|---|---|---|
| Revision before/after upgrade | 0001 → approved new head | — |
| Existing row snapshots | All original field values preserved, percentage 0 | — |
| Foreign keys enforcement | ON in relevant connection | — |
| Foreign key check | No violations | — |
| Indexes / UNIQUE / CHECK / FK actions | Existing definitions preserved; new approved constraint | — |
| ORM/migration metadata | No unintended differences | — |
| Integer storage-class / range checks | Reject NULL, -1, 21, fractional stored values | — |
| Net minor units | Direct stored value matches derived net | — |
| Zero-discount downgrade/re-upgrade | Old schema and rows preserved, then upgrade repeatable | — |
| Nonzero-discount downgrade | Explicit rejection; identical revision/schema/rows | — |

SQLite affinity, numeric-looking strings veya integral float SQL values'ı storage öncesi integer'a dönüştürebilir. Storage-class constraint API lexical validation yerine geçmez. Physical CHECK için fractional stored values test edilir; strict API type check T15 ile ayrı doğrulanır.

Foreign key enforcement kapatılmadan approved migration method doğrulanmalıdır. Parent table recreation veya unsafe downgrade ortaya çıkarsa G2 revised review gerekir; data loss kabul edilemez. Offline SQL generation, online populated downgrade guard'ın çalıştığını kanıtlamaz.

### 8.4 Actual migration test record

| Scenario | Actual pytest node ID(s) | Database/revision and assertions evidence | Status |
|---|---|---|---|
| MGT-01 | — | — | — |
| MGT-02 | — | — | — |
| MGT-03 | — | — | — |
| MGT-04 | — | — | — |
| MGT-05 | — | — | — |
| MGT-06 | — | — | — |
| MGT-07 | — | — | — |
| MGT-08 | — | — | — |

AC-14 için sekiz migration senaryosunun actual evidence'ı gerekir; yalnız empty-database migration PASS yeterli değildir. No direct default/production DB migration.

**AC:** AC-13, AC-14, AC-17, AC-18, AC-22.

## 9. P05 — FULL Phase & Regression Comparison

Targeted success ve ayrı human checkpoint sonrası:

```bash
uv --offline lock --check
uv --offline run --locked --no-sync ruff check .
uv --offline run --locked --no-sync ruff format --check .
uv --offline run --locked --no-sync mypy app
uv --offline run --locked --no-sync pytest --collect-only -q
uv --offline run --locked --no-sync pytest -q
```

| Check | Expected | Actual command / exit code / result |
|---|---|---|
| Lock | Check passes; lock bytes unchanged | — |
| Ruff lint | Pass | — |
| Ruff format check | Pass; no automatic formatting | — |
| mypy app | Pass | — |
| pytest collection | Actual node IDs recorded | — |
| pytest full suite | All required existing/new tests pass | — |

### 9.1 Baseline-to-final comparison

| Metric | Baseline actual | Final actual | Explanation |
|---|---|---|---|
| Collected node count | — | — | — |
| Passed | — | — | — |
| Failed | — | — | — |
| Skipped / xfail | — | — | — |
| Missing baseline IDs | — | — | — |
| Approved replacement IDs | — | — | — |
| New IDs | — | — | — |
| Warnings | — | — | — |

Illustrative approved contract delta: existing tests/presentation/test_system_api.py::test_openapi_documents_exactly_the_21_business_endpoints can be renamed to a 22-operation counterpart. Actual new symbol is recorded after implementation. Original set assertion, no-unapproved-endpoints check and summary/detail tests retained; only approved discount PUT and new fields added. Old exact order create JSON includes new zero-discount fields without dropping old fields/assertions.

| Existing node ID | Actual new/retained node ID | Approved reason | Coverage preservation evidence |
|---|---|---|---|
| — | — | — | — |

No new skip/xfail, silent test deletion or weakened assertion to obtain green results. Actual test identifiers and assertions matter; greater count alone is not evidence of regression preservation. First failed quality command stops the phase, no automatic correction. Corrections require separate G2/G3, relevant targeted checks and full regression again.

**AC:** AC-18, AC-19, AC-20, AC-22.

## 10. P06 — Read-only Code Review

Finding format: severity, file/symbol, BR/AC, actual evidence, impact, proposed correction. Aşağıdaki örnekler hypothetical defects'tir; actual application'da gözlemlenen yeni defect değildir.

| Illustrative severity | Candidate finding | Impact | Suggested review action |
|---|---|---|---|
| High | Mapper omits percentage in change tracking (BR-10/13; AC-13/16) | Empty draft discount lost or timestamp incorrect | Approved mapper correction + T08/T09/T13 |
| High | Migration recreates parent orders and loses child rows (BR-11; AC-14) | Data loss | Stop, revise migration method, populated MGT rerun |
| High | Same-percentage early return bypasses CONFIRMED gate (BR-09; AC-09) | State protection bypass | Reorder state gate, T10/T16/T21 |
| High | API accepts bool or numeric string (BR-03; AC-08/15) | Invalid contract | Strict validation + negative API/direct domain tests |
| Medium | Discount rounded per item (BR-06; AC-10) | Incorrect monetary result | Order-level half-up, M05/M08 tests; correctness blocker until resolved |
| Medium | OpenAPI test count changed without preserving exact set assertion (AC-15/19) | Unapproved endpoints may escape test | Restore exact set coverage |
| Low | Unrelated duplicate wording in feature docs | Maintenance friction | Record or separately approve focused edit |

Severity label alone does not determine acceptance. Any failed required correctness, security or data-integrity AC blocks acceptance even if labelled medium. Actual findings require observed source/diff or test evidence.

### 10.1 Actual review record

| Finding ID | Severity | Path/symbol | BR/AC | Actual evidence/impact | Approved correction or decision | Retest evidence |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — |

```mermaid
flowchart TD
    V["Actual verification evidence"] --> R["Read-only code review"]
    R --> F{"Blocking finding or failed AC?"}
    F -->|Yes| P["Revised plan and separate G2/G3"]
    P --> T["Targeted and full re-verification"]
    T --> R
    F -->|No| A["G4 human acceptance decision"]
```

Agent P06'da fix, rerun, Git mutation veya human acceptance yapmaz. Nonblocking risk yalnız açık insan kararıyla kaydedilir; failed mandatory AC PASS'a çevrilmez.

**AC:** AC-06–AC-23 (AC-23 insan kararıyla tamamlanır).

## 11. Application Integrity, G4/G5 Delivery & M06 Handoff

### 11.1 Protected manifest verification

| Protected M04 path | Baseline SHA-256 | Final SHA-256 | Actual equality |
|---|---|---|---|
| CLAUDE.md | — | — | — |
| .claude/rules/domain.md | — | — | — |
| .claude/rules/application.md | — | — | — |
| .claude/rules/api.md | — | — | — |
| .claude/rules/testing.md | — | — | — |
| .claude/settings.json | — | — | — |

LAB.md Bölüm 7.2 human tracked manifest checks kullanılır. Tracked hash differences only approved existing feature files; approved new file inventory ayrı ölçülür. Existing migration, dependency lock, personal/managed settings ve protected paths unchanged. Hash match yalnız measured state'i kanıtlar; actual operation/approval evidence ayrıca incelenir.

### 11.2 Pre-delivery and human decision

| Kontrol | Expected | Actual |
|---|---|---|
| Original HEAD/branch | Unchanged before G5 | — |
| Staged diff | Empty before authorized staging | — |
| Changed/new feature paths | Exact accepted scope | — |
| M04 files | Six unchanged untracked files | — |
| G4 acceptance | Separate actual human decision | — |
| P07 delivery report | Read-only exact paths / excluded files / parent / proposed message | — |
| Git hooks | Inspected; no unauthorized side effects | — |
| G5 | Separate actual human authorization | — |

Proposed English commit message (not an actual commit):

```text
feat: add draft order percentage discounts
```

### 11.3 Post-delivery record

| Alan | Actual evidence |
|---|---|
| G5 actual authorization | — |
| Exact staged paths and accepted diff | — |
| Actual local commit SHA | — |
| Actual parent SHA | — |
| Commit path/diff and accepted content match | — |
| Staged empty / tracked clean | — |
| Remaining M04 untracked hashes and approved cache inventory | — |
| Remote push | Gerçek durum; yapılmaması gerekir |
| Delivery status | — |
| M06 committed handoff readiness | — |

G5 not authorized and actual no-commit verified → AC-24 N/A, delivery NOT AUTHORIZED, M06 committed baseline NOT READY. G5 authorized but commit failed/blocked → actual FAIL/BLOCKED, not N/A. No invented commit hash. Authorized verified commit contains only accepted feature changes; M04 files excluded.

M06 candidate baseline: G4 accepted feature + G5 authorized verified local commit + preserved M04 six-file manifest + actual verification evidence. Rehearsal recovery copy yalnız separately verified human-approved alternative olabilir.

**AC:** AC-06, AC-22, AC-23, AC-24.

## 12. Acceptance Criteria — Final Evidence Matrix

Aşağıdaki standard LAB.md ve PROMPTS.md ile birebir aynıdır.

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

### 12.1 Actual AC record

| ID | Actual status | Evidence reference / limitation |
|---|---|---|
| AC-01 | — | — |
| AC-02 | — | — |
| AC-03 | — | — |
| AC-04 | — | — |
| AC-05 | — | — |
| AC-06 | — | — |
| AC-07 | — | — |
| AC-08 | — | — |
| AC-09 | — | — |
| AC-10 | — | — |
| AC-11 | — | — |
| AC-12 | — | — |
| AC-13 | — | — |
| AC-14 | — | — |
| AC-15 | — | — |
| AC-16 | — | — |
| AC-17 | — | — |
| AC-18 | — | — |
| AC-19 | — | — |
| AC-20 | — | — |
| AC-21 | — | — |
| AC-22 | — | — |
| AC-23 | — | — |
| AC-24 | — | — |

AC-01–AC-23 mandatory. AC-24 conditional on separate local delivery; G5 not authorized and actual no-commit evidence → N/A; authorized delivery failed/blocked → FAIL/BLOCKED; unauthorized commit → FAIL. FAIL observed failure/violation; BLOCKED required evidence/access absent; PASS supported by actual evidence. READY FOR HUMAN ACCEPTANCE only when AC-01–AC-22 adequately verified. AC-23 human G4/G5 decisions and AC-24 actual delivery state recorded separately. Pending human decision is not completed acceptance.

## 13. Final Report & Common Misconceptions

| Report item | Actual record |
|---|---|
| Application authorization/ref and M04 handoff | — |
| Baseline quality and test identifier inventory | — |
| P01 reviewed requirements / P02 source evidence | — |
| G2 exact allowlist, migration and command approvals | — |
| P04 actual changes / protected scope | — |
| P05 TARGETED and FULL actual results | — |
| T01–T22 and MGT-01–MGT-08 evidence | — |
| Regression identifier mapping / static gates | — |
| P06 findings and separate corrections/retests | — |
| Tracked/protected manifests and AC outcomes | — |
| Remaining risks | — |
| Engineering status | READY FOR HUMAN ACCEPTANCE / INCOMPLETE / BLOCKED |
| G4 human acceptance | — |
| G5 delivery state / actual commit or no-commit evidence | — |
| M06 handoff decision | — |

| Yanlış çıkarım | Doğru yorum |
|---|---|
| Agent implemented, test passed. | P04 file changes ve P05 actual execution ayrı. |
| Valid API response proves persistence. | Reload ve actual stored minor units ayrıca doğrulanır. |
| Same total means no mutation. | Percentage değişebilir; change tracking bunu yakalamalı. |
| 0.005 round-to-even yeterli. | Approved discount policy ROUND_HALF_UP. |
| Migration empty DB'de başarılı, existing data safe. | Populated rows, schema/FK ve downgrade guard gerekir. |
| Test count arttı, regression korunmuş. | Actual IDs ve assertion coverage karşılaştırılır. |
| Code review finding automatic fix authorization. | Separate G2/G3 and re-verification. |
| G4 acceptance means commit approval. | G5 ayrı insan kararı. |
| M05 docs complete, M06 baseline ready. | Actual rehearsal, G4/G5 ve verified commit gerekir. |

Kaynaklar: [M04 LAB](../module-04/LAB.md), [TRAINING-STANDARDS.md](../../TRAINING-STANDARDS.md), [Claude Code Permissions](https://code.claude.com/docs/en/permissions).

**Durum:** Source-backed reference, exact BR/AC, monetary values, API contract, 30 scenario definitions, approval/review ve actual evidence templates hazırdır. Actual feature implementation, migration safety, tests, concurrency, M04 handoff, G4/G5 acceptance ve M06 committed baseline henüz doğrulanmamıştır.
