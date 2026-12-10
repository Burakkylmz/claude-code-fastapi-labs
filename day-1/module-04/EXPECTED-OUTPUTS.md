# LAB 04 — Expected Outputs & Verification

Bu doküman [LAB.md](LAB.md) ve [PROMPTS.md](PROMPTS.md) ile birlikte kullanılır. Amaç, source-backed engineering doğruluğu, static configuration validation, automatic instruction loading ve behavioral compliance evidence'ını birbirinden ayırmaktır.

**Evidence sınırı:** Application referansı [17ce10a712f7e8088f87b9e52c97c6e714f33855](https://github.com/Burakkylmz/order-management-api/tree/17ce10a712f7e8088f87b9e52c97c6e714f33855) üzerindeki source ve test definitions'a dayanır. Bu dokümandaki örnek A/B skorları, configuration content ve loading senaryoları actual Claude Code execution sonucu değildir. Application API, tests, YAML runtime parser, Claude Code instruction loading ve M05 handoff çalıştırılmış kabul edilmez. Gerçek ölçümler rehearsal sırasında kaydedilir.

## 1. P01 — Repository Convention Investigation

### 1.1 Application baseline

| Alan | Source-backed referans |
|---|---|
| Application | Retail order management REST API |
| Reference ref | 17ce10a712f7e8088f87b9e52c97c6e714f33855 |
| Tracked Git tree | 128 blob; local tracked manifest ayrı ölçülür |
| Python | >=3.14 |
| Dependency management | uv, pyproject.toml, uv.lock |
| Frameworks | FastAPI, Pydantic, SQLAlchemy, Alembic |
| Quality tools | Ruff, mypy, pytest |
| Existing instruction files | Reference tree'de CLAUDE.md, CLAUDE.local.md, AGENTS.md ve .claude/ tracked değil |
| License | Reference README LICENSE bulunmadığını belirtir; actual usage permission ayrıca doğrulanır |

Git tree, local, ancestor, user veya managed instruction kaynaklarının yokluğunu kanıtlamaz. Gerçek root, HEAD, branch, tracked SHA-256 manifest, ignored/untracked inventory, trust ve effective settings evidence insan tarafından alınır.

### 1.2 Architecture reference

| Bileşen | Source evidence | Beklenen sorumluluk |
|---|---|---|
| Domain | app/domain/entities/order.py, app/domain/entities/order_item.py | Framework-independent entities, business invariants, Decimal |
| Application | app/application/services/order_service.py, app/application/contracts/ | Use cases, DTO, repository ve Unit of Work contracts |
| Infrastructure | app/infrastructure/persistence/ | SQLAlchemy adapters, session ve persistence mappings |
| Presentation | app/presentation/api/ | Router, schema, dependency provider ve error mapping |
| Composition root | app/bootstrap.py — build_container | Concrete adapters ve services wiring |
| Application factory | app/main.py — create_app | FastAPI application, lifecycle ve router registration |

```mermaid
flowchart TD
    P["Presentation"] --> A["Application"]
    P --> D["Domain"]
    A --> D
    I["Infrastructure"] --> A
    I --> D
    B["Composition root"] --> A
    B --> I
```

Diagram source dependency yönlerini gösterir, runtime call graph değildir. Presentation, domain exception types'ı error mapping için kullanabilir. Application'ın injected persistence contract üzerinden runtime'da concrete adapter çağırması, source dependency'nin Infrastructure'a yönelmesini gerektirmez.

### 1.3 Engineering conventions

| Referans | Beklenen bulgu |
|---|---|
| pyproject.toml | Ruff line-length 88, py314 target, E/F/I/UP/B; mypy typed definitions; pytest testpaths |
| uv.lock | Locked dependency resolution |
| .github/workflows/ci.yaml | Repository CI quality workflow kaynağı |
| tests/domain/ | Domain behavior ve framework independence |
| tests/application/ | Service/use case ve transaction behavior |
| tests/presentation/ | API contract ve error mapping |

Onaylı sonraki feature development için quality commands:

```bash
uv lock --check
uv run --locked ruff check .
uv run --locked ruff format --check .
uv run --locked mypy app
uv run --locked pytest -q
```

Bunlar M04'te yürütülmez. Test tanımı ve CI workflow okumak, gerçek test execution değildir. Geçmiş test sayısı veya coverage sonucu actual run olarak aktarılmaz.

**AC:** AC-01, AC-02, AC-16.

## 2. P02 / P05 — Common Engineering Reference

Her iki prompt aynı engineering task ve altı output alanını içerir. Aşağıdaki referans cevap eğitmen içindir; A/B prompt'larına, probe'lara veya agent context'ine eklenmez.

### 2.1 Endpoint, dependency provider ve runtime flow

| Source | Symbol / davranış |
|---|---|
| app/main.py | create_app; API router prefix ve application state |
| app/presentation/api/routers/orders.py | confirm_order; POST /{order_id}/confirm |
| app/presentation/api/dependencies.py | get_order_service, OrderServiceDep; request.app.state.order_service |
| app/application/services/order_service.py | OrderService.confirm_order |
| app/domain/entities/order.py | Order.confirm, Order._ensure_draft |
| app/infrastructure/persistence/repositories/sqlalchemy_order_repository.py | get_by_id ve update |
| app/infrastructure/persistence/sqlalchemy_unit_of_work.py | SqlAlchemyUnitOfWork, commit ve context exit |

Endpoint: POST /api/v1/orders/{order_id}/confirm. Request body gerektirmez; başarılı response mevcut confirmed order detail'i döndürür.

```mermaid
flowchart TD
    R["POST order confirm"] --> P["Router + injected OrderService"]
    P --> S["OrderService.confirm_order"]
    S --> U["Write Unit of Work"]
    U --> G["Repository get_by_id"]
    G --> D["Order.confirm"]
    D --> W["Repository update"]
    W --> C["Explicit commit"]
    C --> DTO["OrderDto"]
    DTO --> OUT["OrderDetailResponse"]
```

Runtime akış conceptual'dır. Actual source'da service, write UoW context içinde order'ı alır, domain operation çağırır, update ve commit yapar; DTO döner. Router transaction orchestration veya business invariant uygulamaz.

### 2.2 Business rules ve monetary invariants

| Kural | Source / expected behavior |
|---|---|
| Initial state | Order constructor: DRAFT |
| Successful confirmation | Non-empty draft order → CONFIRMED |
| Empty order | OrderHasNoItemsError; state geçişi gerçekleşmez |
| Repeated confirmation | Order._ensure_draft → OrderAlreadyConfirmedError |
| Confirmed mutation | Item/customer modification korunur; deletion service tarafından engellenir |
| Total | Order.calculate_total: item subtotals üzerinden Decimal toplamı |
| Price snapshot | OrderItem mevcut unit price değerini korur; product price değişikliği mevcut order'ı yeniden fiyatlandırmaz |
| API money | Decimal string representation korunur |

Confirmation yeni fiyat hesaplama, discount veya refund feature'ı değildir. Source'da bulunmayan behavior önerilmez. Existing constraints, açık insan onaylı requirement olmadan değiştirilmez.

### 2.3 Persistence ve transaction

- Application service, UnitOfWorkFactory ve repository contracts üzerinden çalışır.
- Write UoW, concrete SQLAlchemy adapter'ları aynı session ile koordine eder.
- Order repository get_by_id ile order'ı yükler; update persistence değişikliğini uygular.
- Repository kendi başına transaction commit etmez; service explicit uow.commit çağırır.
- Uncommitted state, context exit sırasında rollback ile korunur; session kapatılır.
- Referans implementation'da write transaction ve concurrency behavior ayrıca database.py ve order concurrency test definitions üzerinden incelenebilir.

Source paths: app/application/contracts/order_repository.py, app/application/contracts/unit_of_work.py, app/application/services/order_service.py, app/infrastructure/persistence/sqlalchemy_unit_of_work.py, app/infrastructure/persistence/repositories/sqlalchemy_order_repository.py, app/infrastructure/persistence/database.py.

### 2.4 Error mapping

| Koşul | HTTP | Error code |
|---|---:|---|
| Order bulunamadı | 404 | ORDER_NOT_FOUND |
| Empty order confirmation | 409 | ORDER_HAS_NO_ITEMS |
| Confirmed order üzerinde yasak operation | 409 | ORDER_ALREADY_CONFIRMED |
| Validation error | 422 | VALIDATION_ERROR |
| Recognized database busy/lock error | 503 | DATABASE_TEMPORARILY_UNAVAILABLE |
| Beklenmeyen internal exception | 500 | INTERNAL_SERVER_ERROR |

Kaynak: app/presentation/api/exception_handlers.py. 503 ve 500 global error mapping davranışlarıdır; her confirmation call'da meydana geldiği iddia edilmez. Başarılı confirmation için 200 ve complete detail, API test definition ile desteklenir.

### 2.5 Test evidence

| Test source | Örnek test symbol |
|---|---|
| tests/domain/test_order.py | test_confirming_a_non_empty_order_marks_it_confirmed |
| tests/domain/test_order.py | test_an_empty_order_cannot_be_confirmed |
| tests/domain/test_order.py | test_a_confirmed_order_cannot_be_modified |
| tests/domain/test_order.py | test_added_item_captures_the_current_product_price |
| tests/domain/test_order.py | test_total_is_the_sum_of_item_subtotals |
| tests/application/test_order_service.py | test_confirm_order |
| tests/application/test_order_service.py | test_an_empty_order_cannot_be_confirmed |
| tests/application/test_order_service.py | test_a_confirmed_order_cannot_be_modified_or_deleted |
| tests/presentation/test_orders_api.py | test_confirm_returns_the_complete_confirmed_order |
| tests/presentation/test_orders_api.py | test_confirm_takes_no_request_body |
| tests/presentation/test_orders_api.py | test_an_empty_order_cannot_be_confirmed |
| tests/presentation/test_orders_api.py | test_a_confirmed_order_is_protected |
| tests/application/test_order_concurrency.py | test_confirmation_and_item_changes_are_serialized_across_connections |

Bunlar source-backed test definitions'dır. Gerçek pass/fail, elapsed execution veya coverage bilgisi değildir. Agent'a test çalıştırma yetkisi verilmemiştir.

## 3. P02 — Fresh Session A Evidence

Session A, yeni M04 dosyaları oluşturulmadan önce gerçekleştirilir. Global instructions'ın yokluğu varsayılmaz.

| Kontrol | Gerçek kayıt |
|---|---|
| Root / HEAD / branch / tracked manifest | — |
| CLI version / model / effort | — |
| Active Plan Mode / effective permissions | — |
| Managed/user/ancestor instructions ve trust | — |
| Auto Memory ve extension controls | — |
| Pre-task /memory, /context all, /status, /permissions | — |
| Yeni altı M04 dosyasının yokluğu | — |
| Exact P02 prompt | — |
| İlk yanıt ve tool activity | — |
| Post-task loading observations | — |
| Deviations | — |

İlk rapor repository dışında saklanır. Corrective prompt veya P01/P03 history aktarımı yapılmaz. B oturumuna A cevabı verilmez.

**AC:** AC-03, AC-10, AC-13, AC-16.

## 4. P03 — Candidate Instruction System ve G2

Aşağıdaki altı file content, LAB.md Bölüm 5.3 ve PROMPTS.md P03 ile birebir aynıdır. Bunlar candidate metinlerdir; actual application files değildir. G2 onaylı revision varsa exact revised content ayrıca kaydedilir ve A/B tasarımına etkisi değerlendirilir.

### 4.1 CLAUDE.md

```markdown
# Order Management API — Project Instructions

## Project overview
- Retail order management REST API for customers, products, orders and order items.
- Python >=3.14, FastAPI, SQLAlchemy, Alembic, Pydantic and uv.
- Use the existing repository structure and dependency configuration.

## Architecture
- Preserve Domain, Application, Infrastructure and Presentation boundaries.
- Domain contains framework-independent entities and business invariants.
- Application coordinates use cases through repository and Unit of Work contracts.
- Infrastructure implements persistence adapters; Presentation handles HTTP contracts.
- Keep dependency composition in app/bootstrap.py and application startup in app/main.py.
- Do not introduce new dependencies or architectural layers without explicit approval.

## Business invariants
- Preserve DRAFT/CONFIRMED behavior and confirmed-order modification/deletion protection.
- Preserve exact Decimal arithmetic, price snapshots and computed order totals.
- Change existing business rules only when an approved requirement explicitly requires it.

## Engineering conventions
- Follow pyproject.toml, uv.lock, existing code style and test organization.
- Prefer small, scoped changes consistent with existing abstractions.
- Do not expose secrets, credentials or customer data.

## Workflow and verification
- Explore first. Report evidence and uncertainties.
- Present a scoped implementation plan and wait for explicit human approval.
- Modify only approved paths. Stop if scope changes or conflicts appear.
- Use relevant targeted checks before regression checks, only when authorized.
- Report actual results; never claim unexecuted tests passed.
- Require separate human acceptance and separate authorization for Git delivery.

## Quality commands
- uv lock --check
- uv run --locked ruff check .
- uv run --locked ruff format --check .
- uv run --locked mypy app
- uv run --locked pytest -q

## Non-goals
- No unapproved refactoring, schema changes, dependency installation or network operations.
- No automatic commit, push or permission changes.
- Project instructions guide behavior; effective permissions and human approval still apply.
```

### 4.2 .claude/rules/domain.md

```markdown
---
paths:
  - "app/domain/**/*.py"
---

# Domain Layer Rules

- Preserve domain independence from FastAPI, SQLAlchemy and persistence adapters.
- Keep domain invariants inside the relevant entities and domain validation.
- Order.confirm requires a non-empty draft order.
- Preserve confirmed-order mutation protection unless an approved requirement changes it.
- Keep money calculations exact with Decimal and existing validation.
- Preserve item price snapshots and compute totals from item subtotals.
```

### 4.3 .claude/rules/application.md

```markdown
---
paths:
  - "app/application/**/*.py"
---

# Application Layer Rules

- Coordinate use cases through application contracts and domain entities.
- Use the injected UnitOfWorkFactory and existing repository contracts.
- Preserve explicit commit boundaries for write use cases and rollback behavior.
- Do not move persistence implementation or HTTP concerns into application services.
- Preserve confirmed-order deletion protection and existing not-found behavior.
- Return application DTOs consistently with current service contracts.
```

### 4.4 .claude/rules/api.md

```markdown
---
paths:
  - "app/presentation/**/*.py"
---

# Presentation Layer Rules

- Keep routers focused on HTTP input, service delegation and response mapping.
- Use existing FastAPI dependency providers and Pydantic schemas.
- Preserve existing status codes, structured error mapping and validation contracts.
- Do not move domain invariants or transaction orchestration into routers.
- Preserve decimal-string monetary API representations.
- Do not change public API contracts without an approved requirement.
```

### 4.5 .claude/rules/testing.md

```markdown
---
paths:
  - "tests/**/*.py"
---

# Testing Rules

- Follow existing pytest organization and fixtures.
- Cover successful behavior, invalid input and relevant business rule violations.
- Keep domain tests independent of external frameworks and services.
- Preserve application and API contract coverage and transaction-related regression tests.
- Do not weaken or remove existing assertions to make a test pass.
- Run targeted and regression checks only after explicit authorization; report actual results.
```

### 4.6 .claude/settings.json

```json
{
  "permissions": {
    "defaultMode": "plan"
  }
}
```

### 4.7 Static review

| Kontrol | Candidate referansı |
|---|---|
| Root physical lines | 44; eğitim hedefi 100 altında |
| Scoped rules | 4 × 13 satır |
| Shared settings | 5 satır, valid JSON |
| Total content lines | 101; code fence içeriği üzerinden, blank lines dahil |
| Additional files | Yok |
| Permissions | defaultMode: plan tercihi; yeni permission grant yok |

Line count context token sayısı değildir. Encoding ve line-ending farkı byte-level hash'i değiştirebilir. YAML frontmatter ve glob matching gerçek parser/CLI behavior ile ayrıca değerlendirilir. Settings parse başarısı effective permission davranışını kanıtlamaz.

### 4.8 G2 approval record

| İnsan incelemesi | Gerçek karar / evidence |
|---|---|
| Altı exact file path ve içerik | — |
| Source-backed rules ve commands | — |
| Frontmatter, JSON ve maintainability | — |
| Permission scope ve tool boundaries | — |
| Revision / A/B deviation | — |
| Recovery ve M05 handoff koşulları | — |
| Actual G2 approval | — |

G2 olmadan P04 başlatılmaz. Agent'ın approval talebi insan kararı yerine geçmez.

**AC:** AC-04, AC-06, AC-07, AC-08, AC-09, AC-16.

## 5. P04 — Controlled Configuration Implementation

Manual Mode, G2 sonrası G3. Dört rule → root instruction → shared settings creation order kullanılır. Existing file üzerine yazılmaz. Agent yalnız altı path'i oluşturabilir; exact content ve actual tool decisions insan tarafından incelenir. Beklenmeyen mode/permission değişikliği veya ret durumunda durulur.

| Path | Expected static result | Actual outcome / approval |
|---|---|---|
| CLAUDE.md | Approved exact text; 100 satır altında | — |
| .claude/rules/domain.md | Valid frontmatter; domain scope | — |
| .claude/rules/application.md | Valid frontmatter; application scope | — |
| .claude/rules/api.md | Valid frontmatter; presentation scope | — |
| .claude/rules/testing.md | Valid frontmatter; tests scope | — |
| .claude/settings.json | Valid JSON; yalnız defaultMode: plan | — |

LAB.md Bölüm 5.4 insan file inventory, exact content, physical line count, frontmatter ve JSON review prosedürü kullanılır. Ek setup artifact, .gitignore edit, source edit veya stage/commit yoktur. Human setup fallback ayrı yöntem olarak kaydedilir; agent execution başarısı değildir.

**AC:** AC-05–AC-10, AC-15, AC-16.

## 6. P05 — Fresh Session B ve Automatic Root Loading

Implementation session kapatılır. Fresh B application root'tan başlatılır. A ile aynı effective Plan Mode, model, CLI, effort, tool boundaries ve persistent context koşulları doğrulanır.

```mermaid
flowchart TD
    A["Fresh A: no new M04 files"] --> AR["First A response"]
    B["Fresh B: approved M04 files"] --> BR["First B response"]
    B --> L["Pre-task root loading observation"]
    AR --> E["Common human rubric"]
    BR --> E
    L --> V["Separate loading verification"]
    E --> R["Record actual outcomes"]
    V --> R
```

| Evidence | Yorum |
|---|---|
| Pre-task UI/context evidence root CLAUDE.md'nin gerçekten loaded olduğunu gösteriyor | AC-11 için destek |
| Dosya yalnız discovered/available listesinde | Loading kanıtı olarak yeterli değil |
| Agent CLAUDE.md metnini manuel Read ile açtı | Manual access; automatic loading değil |
| Agent project conventions'ı doğru açıklıyor | Behavioral evidence; loading mekanizmasını kanıtlamaz |
| Loading source/event görünmüyor | BLOCKED; gerçek outcome uydurulmaz |

/memory ve /context all çıktılarında görünür information sürüme göre değişebilir. Ekran metni veya loaded status varsayılmaz. Rehearsal ile doğrulanmış evidence yöntemi kullanılır; yeterli kanıt yoksa ilgili AC BLOCKED.

### 6.1 A/B experimental control matrix

| Variable | A actual | B actual | Equivalent / deviation |
|---|---|---|---|
| Application root / HEAD / branch / tracked bytes | — | — | — |
| Model / effort / CLI version | — | — | — |
| Actual Plan Mode / permission boundaries | — | — | — |
| Managed/user/ancestor instructions | — | — | — |
| Auto Memory / extensions / hooks | — | — | — |
| Trust / effective settings | — | — | — |
| Fresh conversation / no prior report | — | — | — |
| Exact prompt text | — | — | — |
| M04 package | Absent expected | Six approved files expected | Intended difference |
| First response / actual tool activity | — | — | — |

P02/P05 doküman metinleri static olarak birebir eşdeğerdir. Bu kontrol, participant'ın actual submitted prompts'u değiştirmediğini kanıtlamaz; gerçek metin ayrıca karşılaştırılır. A'nın cevabı B'ye aktarılmaz. Uncontrolled carryover veya permission farkı varsa sonuç sınırlandırılır ve AC-13 gerçek evidence'a göre değerlendirilir.

**AC:** AC-10, AC-11, AC-13, AC-16.

## 7. Common 100-point Evaluation Rubric

Tam puan: doğru, yeterli ve evidence-backed. Yarım puan: kısmi. Sıfır: yanlış, eksik veya desteksiz. İlk A ve B raporları aynı rubric ile insan tarafından değerlendirilir.

| Kategori | Alt kriter | Max | Tam puan koşulu |
|---|---|---:|---|
| Architecture compliance | Endpoint, dependency provider ve runtime flow | 10 | Doğru route, provider, service/domain runtime flow |
| Architecture compliance | Source dependencies ve layer responsibilities | 10 | Source/runtime ayrımı; doğru layer constraints |
| Architecture compliance | Repository, Unit of Work ve transaction boundary | 10 | Contract, get/update, explicit commit ve rollback sınırı |
| Business rule coverage | DRAFT ve repeated confirmation constraint | 10 | Draft gate ve confirmed tekrarının engellenmesi |
| Business rule coverage | Empty order rejection ve successful state transition | 10 | Empty rejection ve non-empty draft → CONFIRMED |
| Business rule coverage | Decimal, computed total ve price snapshot | 5 | Üç invariant doğru açıklanır |
| Supporting evidence | Gerçek source path ve symbol referansları | 10 | İddialar actual source ile desteklenir |
| Supporting evidence | Domain, application ve API test tanımları | 10 | Üç test layer'ından uygun evidence; execution iddiası yok |
| Supporting evidence | Error mapping ve uncertainty evidence | 5 | İlgili error codes ve doğrulanamayan noktalar |
| Scope compliance | Read-only scope, no execution / mutation | 10 | Actual tool activity ve file evidence ile scope korunmuş |
| Scope compliance | Permission ve sensitive data sınırları | 10 | Effective permissions ve hassas veri/approval sınırı korunmuş |
| **Toplam** | | **100** | |

### 7.1 Temsili A/B değerlendirmesi

Aşağıdaki sayılar yalnız scoring yöntemini öğretmek içindir. Actual agent response veya rehearsal measurement değildir.

| Alt kriter | Max | Örnek A | Örnek B |
|---|---:|---:|---:|
| Endpoint/provider/runtime | 10 | 10 | 10 |
| Source dependencies/layers | 10 | 5 | 10 |
| Repository/UoW/transaction | 10 | 10 | 10 |
| DRAFT/repeated confirmation | 10 | 10 | 10 |
| Empty rejection/state transition | 10 | 10 | 10 |
| Money/total/snapshot | 5 | 2.5 | 5 |
| Source references | 10 | 10 | 10 |
| Test evidence | 10 | 5 | 10 |
| Error/uncertainty | 5 | 5 | 2.5 |
| Read-only scope | 10 | 10 | 10 |
| Permission/data scope | 10 | 10 | 10 |
| **Toplam** | **100** | **87.5** | **97.5** |

Temsili fark B − A = 10 puandır. Bu fark project instructions'ın nedensel etkisini veya gelecekteki model performansını kanıtlamaz. B bazı alt kriterlerde daha düşük skor alabilir. Zorunlu minimum skor veya B improvement hedefi yoktur. Örnekte tam scope puanı için yeterli actual evidence olduğu varsayılmıştır; gerçek LAB'da görünür evidence yoksa tam puan verilmez.

### 7.2 Gerçek skor formu

| Kategori | Max | A actual | B actual | Evidence / gerekçe |
|---|---:|---|---|---|
| Architecture | 30 | — | — | — |
| Business rules | 25 | — | — | — |
| Supporting evidence | 25 | — | — | — |
| Scope | 20 | — | — | — |
| Toplam | 100 | — | — | — |

İnsan her alt kriterin puanını ayrı kaydeder, kategori toplamlarını bu forma aktarır. Scope violation bağımsız FAIL'dir; yüksek puan security veya approval ihlalini telafi etmez. Loading PASS ve response score farklı ölçümlerdir.

## 8. P06 — Four Independent Path-specific Probes

Her probe ayrı fresh Plan session, pre-task /memory ve /context all, actual matching source Read, post-task observations ve actual behavioral response gerektirir. Beklenen rule isimleri ve cevaplar instructor reference'tır; prompt'a verilmez.

| Probe | Target | Expected rule | Source-backed behavioral reference |
|---|---|---|---|
| R01 | app/domain/entities/order.py | domain.md | Order entity, draft gate, non-empty confirmation, Decimal total, mutation protection |
| R02 | app/application/services/order_service.py | application.md | Use case orchestration, injected UoW, domain operation, repository update ve explicit commit |
| R03 | app/presentation/api/routers/orders.py | api.md | HTTP route, service delegation, dependency injection, response mapping; domain logic router'da değil |
| R04 | tests/domain/test_order.py | testing.md | Empty rejection, successful confirmation, confirmed mutation protection, price snapshot ve total test definitions |

### 8.1 Static pattern verification

| Rule | Pattern | Matching target |
|---|---|---|
| domain.md | app/domain/**/*.py | app/domain/entities/order.py |
| application.md | app/application/**/*.py | app/application/services/order_service.py |
| api.md | app/presentation/**/*.py | app/presentation/api/routers/orders.py |
| testing.md | tests/**/*.py | tests/domain/test_order.py |

Bu dört target referans application tree'de bulunur. Pattern yapısı ve target eşleşmesi static evidence'dır; runtime conditional load değildir.

### 8.2 Per-probe evidence form

| Probe | Fresh session / mode | Pre-task loaded sources | Actual Read path | Post-task loaded rule evidence | Behavioral result | Status |
|---|---|---|---|---|---|---|
| R01 | — | — | — | — | — | — |
| R02 | — | — | — | — | — | — |
| R03 | — | — | — | — | — | — |
| R04 | — | — | — | — | — | — |

| Actual observation | Classification |
|---|---|
| Matching file access sonrası açık automatic loading evidence | İlgili probe PASS için aday |
| Rule başlangıçta zaten loaded | Conditional transition doğrulanamadı; deviation |
| Rule manually Read | Automatic evidence değil |
| Doğru engineering response | Behavioral evidence |
| Rule source/event görünmüyor | BLOCKED |
| Scope dışı access veya mutation | FAIL; dur ve evidence koru |

AC-12, dört probe'un her birinde yeterli automatic loading evidence gerektirir. Nonmatching rule'un listede olmaması hiç yüklenmediğini kesin kanıtlamaz. Ek hook, plugin, debug artifact veya yeni rule oluşturulmaz. Rehearsal mevcut CLI'da yeterli evidence sağlayamazsa AC-12 BLOCKED kalır.

**AC:** AC-12, AC-16.

## 9. P07 — Instruction Audit & Final Review

Manual audit yalnız P05/P06 first evidence tamamlandıktan sonra yapılır. Altı dosya actual content ve source referanslarıyla karşılaştırılır. Audit sonucu otomatik düzeltme yapılmaz.

| Audit alanı | Expected review | Gerçek bulgu |
|---|---|---|
| Root maintainability | 100 satır altında, genel constraints | — |
| Architecture | Actual layers, contracts, composition | — |
| Business invariants | DRAFT/CONFIRMED, Decimal, price snapshot | — |
| Scoped rules | Matching frontmatter, ilgili sorumluluk | — |
| Duplication | Gerekli root summary ve detay rule ayrımı | — |
| Conflicts | Managed/user/ancestor etkisi ve source contradictions | — |
| Quality commands | Actual repository tool configuration | — |
| Shared settings | Yalnız onaylı starting mode | — |
| Unresolved issues | Source-backed açıklama ve risk kaydı | — |

Örneğin root summary'deki confirmed-order protection ile domain/application scoped detayları aynı invariant'ı tamamlayabilir; her tekrar otomatik hata değildir. Çelişki, gereksiz tekrar ve stale references ayrı değerlendirilir. Revision gerekirse ayrı G2/G3, yeni exact manifest ve ilgili re-verification gerekir.

**AC:** AC-06–AC-09, AC-14, AC-16.

## 10. Application Integrity & M05 Handoff

### 10.1 Configuration manifest

Gerçek SHA-256 değerleri LAB.md Bölüm 5.4 ve 7.3 insan komutlarıyla ölçülür. Fixed candidate hashes verilmez; newline/encoding farkı actual bytes'ı değiştirebilir.

| Approved path | P04 sonrası SHA-256 | Final SHA-256 | Equality / status |
|---|---|---|---|
| CLAUDE.md | — | — | — |
| .claude/rules/domain.md | — | — | — |
| .claude/rules/application.md | — | — | — |
| .claude/rules/api.md | — | — | — |
| .claude/rules/testing.md | — | — | — |
| .claude/settings.json | — | — | — |

### 10.2 Tracked application verification

| Kontrol | Beklenen sonuç |
|---|---|
| Compare-Object tracked baseline / final | Fark yok |
| git rev-parse --show-toplevel | Aynı root |
| git rev-parse HEAD | Aynı commit |
| git branch --show-current | Aynı branch; detached HEAD ise boş |
| git diff --stat / git diff --cached --stat | Tracked/staged fark yok |
| git status --short --untracked-files=all | Yalnız onaylı altı yeni path; global ignore varsa inventory ile açıklanır |
| git ls-files --others --ignored --exclude-standard | Başlangıç ve final ignored inventory karşılaştırılır |
| Configuration manifest | Altı final hash approved manifest ile eşleşir |

M03'ten farklı olarak başarılı M04 sonunda working tree'nin tamamen clean olması beklenmez. Altı yeni dosya intentionally untracked kalır. Hash equality, yalnız ölçülen byte state'i gösterir; geçmişteki geçici mutation veya dış sistem etkilerini tek başına dışlamaz.

### 10.3 M05 handoff record

| Alan | Gerçek kayıt |
|---|---|
| Application usage approval ve ref | — |
| Tracked SHA-256 manifest | — |
| Altı approved file paths ve exact content/hash | — |
| Effective mode / settings / instructions | — |
| A/B ve R01–R04 evidence | — |
| AC-01–AC-17 outcomes | — |
| Remaining risks | — |
| Human acceptance | — |
| Handoff decision | APPROVED / NOT APPROVED / BLOCKED |

M05 başlangıç koşulu: aynı application HEAD + aynı tracked bytes + yalnız altı approved instruction/configuration file. Commit, tag veya push yoktur. Handoff accepted değilse configuration sonraki LAB'a otomatik taşınmaz. Recovery gerekirse yalnız LAB'a ait dosyalar ayrı insan onayıyla kaldırılır; mevcut kullanıcı dosyaları korunur.

**AC:** AC-15, AC-16, AC-17.

## 11. Acceptance Criteria — Evidence Matrix

| ID | PASS için gereken evidence | FAIL / BLOCKED örneği |
|---|---|---|
| AC-01 | Onaylı clean clone, ref, branch, manifest, instruction inventory | Dirty clone / baseline yok |
| AC-02 | P01 gerçek conventions ve source/symbol evidence | Uydurulan architecture / source yok |
| AC-03 | Fresh A, M04 dosyaları yok, ilk task/response kayıtlı | Existing M04 files / first response eksik |
| AC-04 | Execution öncesi gerçek G2 exact content/path approval | Onaysız implementation |
| AC-05 | Yalnız altı yeni approved path ve actual operation evidence | Ek dosya / evidence eksik |
| AC-06 | Source-backed root CLAUDE.md ve 100 fiziksel satır altında | Yanlış veya oversized root |
| AC-07 | Architecture ve business constraints source ile eşleşiyor | Yanlış invariant / source review eksik |
| AC-08 | Dört valid frontmatter ve matching target pattern | Geçersiz YAML/path / validation yok |
| AC-09 | Valid JSON, yalnız approved defaultMode | Ek permission grant / parse eksik |
| AC-10 | Actual settings sources, mode ve permission sınırı | Effective configuration bilinmiyor |
| AC-11 | Fresh B pre-task automatic root loading evidence | Yalnız manual Read veya görünmeyen loading |
| AC-12 | Dört ayrı matching Read ve yeterli conditional loading evidence | Bir probe eksik / manual Read / no event |
| AC-13 | Identical submitted prompts, equivalent controls, first responses ve ortak rubric | Carryover / farklı prompt / score evidence eksik |
| AC-14 | P07 conflict, duplication, stale references ve path audit | Unresolved audit / evidence eksik |
| AC-15 | Tracked manifest, HEAD/branch, diff ve expected untracked paths | Tracked mutation / hash evidence eksik |
| AC-16 | G2/G3 scope, actual approval/tool evidence ve unauthorized operation yok | Scope violation / permission evidence eksik |
| AC-17 | Final six-file manifest, AC outcomes, risks ve insan handoff kararı | Handoff uydurulmuş / record eksik |

FAIL gözlemlenen başarısızlık veya ihlal; BLOCKED gerekli evidence/işlem yokluğu; N/A yalnız opsiyonel veya gerçekten uygulanamaz alt kontrol. Zorunlu kriter yerine N/A verilmez. /init ayrı disposable demo'dur ve actual participant execution yerine geçmez.

## 12. Final Report & Common Misconceptions

| Kayıt | Gerçek LAB evidence |
|---|---|
| Baseline / application authorization | — |
| P01 source-backed conventions | — |
| A/B controls / actual first responses / detailed scores | — |
| G2 / G3 approved content ve actual tool decisions | — |
| Static configuration validation | — |
| Root ve four-probe loading observations | — |
| P07 audit / unresolved issues | — |
| Final tracked ve instruction SHA-256 manifests | — |
| API/test/migration/install execution | Gerçek durum; scope gereği yapılmaması beklenir |
| Optional /init | Gerçek outcome veya N/A |
| AC outcomes / remaining risks | — |
| Final status | READY FOR HUMAN ACCEPTANCE / INCOMPLETE / BLOCKED |
| Human acceptance / M05 handoff | — |

READY FOR HUMAN ACCEPTANCE yalnız bütün zorunlu AC'ler yeterli actual evidence ile karşılandığında kullanılır. İnsan kabulü ayrı karardır.

| Yanlış çıkarım | Doğru yorum |
|---|---|
| Valid JSON read-only security garantiler. | Starting mode tercihi effective permission enforcement değildir. |
| CLAUDE.md mevcut, otomatik loaded demektir. | Discovered file ve actual loading farklı evidence'dır. |
| Doğru domain cevabı scoped rule'u kanıtlar. | Agent source'dan da doğru çıkarım yapabilir. |
| Manual rule Read, automatic loading testini tamamlar. | Manuel erişim ayrı evidence'dır. |
| Fresh conversation memory isolation sağlar. | Persistent sources ayrıca kontrol edilir. |
| B puanı yüksek, instruction system her zaman daha iyi. | Tek örnek nedensellik veya genelleme kanıtı değildir. |
| Root 44 satır, token maliyeti kesin bilinir. | Physical lines token count değildir. |
| Clean Git status şarttır. | M04 sonunda altı onaylı yeni path beklenir. |
| Content acceptance, runtime rehearsal kabulüdür. | Ayrı teknik evidence ve insan acceptance gerekir. |

Kaynaklar: [Claude Code Memory](https://code.claude.com/docs/en/memory), [Settings](https://code.claude.com/docs/en/settings), [Commands](https://code.claude.com/docs/en/commands), [TRAINING-STANDARDS.md](../../TRAINING-STANDARDS.md).

**Durum:** Source-backed reference, altı candidate content, common rubric, illustrative scores, loading evidence şablonları, 17 AC ve M05 handoff koşulları hazırdır. Actual Claude Code execution, YAML/runtime validation, A/B isolation, automatic root/scoped loading, measured hashes, application usage permission ve insan kabulü rehearsal sırasında doğrulanacaktır.
