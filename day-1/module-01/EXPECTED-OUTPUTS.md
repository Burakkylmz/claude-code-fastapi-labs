# LAB 01 — Expected Outputs & Verification

Bu doküman [LAB.md](LAB.md) ve [PROMPTS.md](PROMPTS.md) için kaynak kod temelli referans bulgularını ve insan doğrulama yöntemlerini içerir.

**Referansın niteliği:** Bulgular, [order-management-api — 17ce10a](https://github.com/Burakkylmz/order-management-api/tree/17ce10a712f7e8088f87b9e52c97c6e714f33855) commit'indeki kaynak dosyaların statik incelemesine dayanır. Claude Code rehearsal çıktısı değildir. API ve testler çalıştırılmamıştır. Eğitim baseline'ı değişirse referans yeniden kontrol edilmelidir.

Claude Code'un yanıtının burada verilen ifadelerle birebir eşleşmesi gerekmez. Teknik doğruluk, supporting evidence, scope control ve insan doğrulaması değerlendirilir.

## 1. D01-M01-P01 — Repository Discovery

### 1.1 Beklenen working map

```text
order-management-api/
├── app/
│   ├── main.py
│   ├── bootstrap.py
│   ├── domain/
│   ├── application/
│   ├── infrastructure/
│   └── presentation/
├── config/
│   └── settings.yaml
├── docs/
├── migrations/
├── tests/
│   ├── domain/
│   ├── application/
│   ├── infrastructure/
│   └── presentation/
├── .github/workflows/
├── pyproject.toml
├── uv.lock
├── alembic.ini
├── Dockerfile
└── compose.yaml
```

Bu ağaç özet niteliğindedir; repository'deki tüm dosyaları göstermez.

| Konum | Sorumluluk |
|---|---|
| `app/` | Uygulamanın kaynak kodu |
| `config/` | Varsayılan application configuration |
| `docs/` | Proje tasarım ve planlama belgeleri |
| `migrations/` | Alembic database schema migration'ları |
| `tests/` | Katmanlara göre düzenlenmiş automated tests |
| `.github/workflows/` | Continuous Integration |
| `pyproject.toml`, `uv.lock` | Proje ayarları, dependencies ve kilitli dependency çözümü |

### 1.2 Application entry point ve composition root

| Dosya | Symbol | Beklenen bulgu |
|---|---|---|
| `app/main.py` | `create_app()` | FastAPI application factory; container oluşturur, service'leri app.state üzerinde saklar, exception handler ve router'ları kaydeder. |
| `app/main.py` | `API_PREFIX` | Business endpoint'lerinin `/api/v1` prefix'i. |
| `app/bootstrap.py` | `build_container()` | Database engine, session factory ve Unit of Work factory oluşturur; application service'lerini birbirine bağlar. |
| `app/bootstrap.py` | `Container` | Engine ve üç application service'i bir arada tutar. |

Application factory ile composition root aynı kavram değildir. Factory HTTP uygulamasını oluşturur; composition root concrete implementation'ları bir araya getirir. Database schema startup sırasında oluşturulmaz; migration yönetimi Alembic'e aittir.

### 1.3 Technology stack

| Teknoloji | Supporting evidence |
|---|---|
| Python | `pyproject.toml`: requires-python >=3.14 |
| FastAPI / Uvicorn | `pyproject.toml`, `app/main.py` |
| Pydantic / Pydantic Settings | `pyproject.toml`, presentation schemas ve infrastructure configuration |
| SQLAlchemy 2.x (2.0 serisi) | `pyproject.toml`, `app/infrastructure/persistence/database.py` |
| SQLite | `config/settings.yaml`, `database.py` |
| Alembic | `pyproject.toml`, `alembic.ini`, `migrations/` |
| uv | `uv.lock`, README kurulum komutları |
| Pytest / pytest-cov / HTTPX | `pyproject.toml`, `tests/` |
| Ruff / mypy | `pyproject.toml` |
| Docker / Compose | `Dockerfile`, `compose.yaml` |
| GitHub Actions | `.github/workflows/ci.yaml` |

Dependency minimum version değerleri, kurulu veya gerçekten çalıştırılmış sürümler olarak raporlanmamalıdır.

### 1.4 Business domains

| Alan | Temel sorumluluk |
|---|---|
| Customer | Müşteri yönetimi |
| Product | Ürün yönetimi ve aktiflik durumu |
| Order | Sipariş yaşam döngüsü ve toplam tutar |
| Order Item | Sipariş içindeki ürün, adet ve fiyat snapshot'ı |

Order, item'larını yöneten Aggregate Root'tur; ayrı bir order item repository veya application service bulunmaz. OrderService, order ve item use case'lerini birlikte yürütür.

**İlgili AC:** AC-01, AC-02, AC-04, AC-07.

## 2. D01-M01-P02 — Architecture Discovery

### 2.1 Katmanlar ve kaynak kanıtları

| Katman | Sorumluluk | Örnek dosya ve symbol |
|---|---|---|
| Presentation | HTTP contract, validation, response ve hata dönüşümü | `app/presentation/api/routers/orders.py` — `confirm_order()` |
| Application | Use case orchestration ve transaction sınırı | `app/application/services/order_service.py` — `OrderService` |
| Domain | Business rules, invariants ve state transition | `app/domain/entities/order.py` — `Order` |
| Infrastructure | Persistence, mapping ve database configuration | `app/infrastructure/persistence/repositories/sqlalchemy_order_repository.py` — `SqlAlchemyOrderRepository` |

### 2.2 Source code dependency yönleri

```mermaid
flowchart TD
    P["Presentation"] -->|"imports"| A["Application"]
    P -->|"imports"| D["Domain"]
    A -->|"imports"| D
    I["Infrastructure"] -->|"application exceptions / contract uyumu"| A
    I -->|"imports"| D
    B["Composition root: build_container"] --> A
    B --> I
    F["Application factory: create_app"] --> B
    F --> I
    F --> P
```

Bu diagram source code dependency ve composition ilişkilerini gösterir; HTTP request'in çalışma sırası değildir.

| İlişki | Kaynak kod kanıtı |
|---|---|
| Presentation → Application | `dependencies.py`, `OrderService` import eder ve `get_order_service()` ile app.state üzerinden sunar. |
| Presentation → Domain | `exception_handlers.py`, domain exception class'larını import eder. |
| Application → Domain | `order_service.py`, `Order`, `OrderItem`, `OrderStatus` ve domain exception'larını kullanır. |
| Application → Application contracts | `OrderService`, `UnitOfWorkFactory` contract'ına bağımlıdır; SQLAlchemy implementation'ını import etmez. |
| Infrastructure → Application | `sqlalchemy_unit_of_work.py`, `DatabaseBusyError` import eder; `read()` ve `write()` ile factory contract'ına yapısal olarak uyar. |
| Infrastructure → Domain | `sqlalchemy_order_repository.py` ve `order_mapper.py`, domain `Order` entity'sini kullanır. |
| Composition root → Concrete implementations | `build_container()`, `SqlAlchemyUnitOfWorkFactory` nesnesini oluşturur ve service constructor'larına verir. |

`OrderRepository`, `UnitOfWork` ve `UnitOfWorkFactory` birer Python Protocol'dür. Concrete class'ın ilgili Protocol'den açıkça inherit etmesi gerekmez; uyum, gerekli method ve property'lerin yapısal olarak sağlanmasıyla elde edilir.

Domain örneklerinde framework import'u bulunmaz. `tests/domain/test_domain_independence.py::test_domain_does_not_import_frameworks` bu ayrımı kontrol eden bir test tanımlar. Testin okunması testin geçtiğini göstermez; ayrıca bu test tüm olası architecture ihlallerini kanıtlayan eksiksiz bir dependency analizi değildir.

### 2.3 Beklenen yorum

- Runtime sırasında Application, Unit of Work üzerinden concrete persistence implementation'ını kullanır. Bu, Application'ın source code seviyesinde Infrastructure'a bağımlı olduğu anlamına gelmez.
- Application service'leri router içinde oluşturulmaz; composition root tarafından oluşturulur.
- `docs/` altındaki planlama dokümanları güncel davranışla farklılık gösterebilir. Uyuşmazlıklar source code ve gerçek test tanımları üzerinden incelenir; incelenmemiş bir fark uydurulmaz.

**İlgili AC:** AC-03, AC-07.

## 3. D01-M01-P03 — Request Flow Investigation (Opsiyonel)

### 3.1 Endpoint ve runtime akışı

```http
POST /api/v1/orders/{order_id}/confirm
```

Endpoint bir request body gerektirmez. Başarılı response, `OrderDetailResponse` üzerinden onaylanan sipariş ve item'larını döndürür.

```mermaid
sequenceDiagram
    participant R as orders.confirm_order
    participant S as OrderService
    participant U as Unit of Work
    participant P as OrderRepository
    participant D as Order entity
    R->>S: confirm_order(order_id)
    S->>U: write() ve context manager
    Note over U: BEGIN IMMEDIATE
    S->>P: get_by_id(order_id) via UoW
    P-->>S: Order veya None
    S->>D: confirm()
    Note over D: DRAFT ve en az bir item
    S->>P: update(order)
    P-->>S: saved Order
    S->>U: commit()
    Note over U: Context exit ve session close
    S-->>R: OrderDto
    R-->>R: OrderDetailResponse.model_validate()
```

Diagram başarılı akışı özetler. Hata durumları aşağıda ayrıca ele alınır.

| Adım | Dosya | Symbol / davranış |
|---|---|---|
| 1 | `app/main.py`, `app/presentation/api/routers/orders.py` | API_PREFIX ve orders router birlikte endpoint yolunu oluşturur. |
| 2 | `app/presentation/api/dependencies.py` | OrderServiceDep / get_order_service: hazır service'i app.state üzerinden sağlar. |
| 3 | `app/application/services/order_service.py` | OrderService.confirm_order: write UoW açar; _get ile siparişi yükler. |
| 4 | `app/infrastructure/persistence/sqlalchemy_unit_of_work.py` | SqlAlchemyUnitOfWorkFactory.write / SqlAlchemyUnitOfWork.__enter__: yazma transaction'ı açar. |
| 5 | `app/infrastructure/persistence/repositories/sqlalchemy_order_repository.py` | get_by_id: order ve item'larını yükler; mapper ile domain entity oluşturur. |
| 6 | `app/domain/entities/order.py` | Order.confirm: mevcut state ve item koşullarını kontrol eder. |
| 7 | `app/infrastructure/persistence/repositories/sqlalchemy_order_repository.py` | update: aggregate'i model'e aktarır, flush eder, entity olarak geri döndürür. |
| 8 | `app/infrastructure/persistence/mappers/order_mapper.py` | apply_changes: status ve diğer alanları aktarır; değişiklik varsa updated_at değerini günceller. |
| 9 | `app/application/services/order_service.py` | uow.commit; context çıkışından sonra OrderDto.from_entity. |
| 10 | `app/presentation/api/routers/orders.py` | OrderDetailResponse.model_validate ile response oluşturur. |

### 3.2 Business rules ve state transition

```mermaid
stateDiagram-v2
    [*] --> DRAFT
    DRAFT --> CONFIRMED: confirm / en az bir item
```

- `Order.confirm()`, önce `_ensure_draft()` çalıştırır. DRAFT olmayan sipariş için `OrderAlreadyConfirmedError` oluşur.
- Sipariş boşsa `OrderHasNoItemsError` oluşur ve state değişmez.
- Başarılı durumda state CONFIRMED olur. Baseline'da cancellation veya tersine confirmation geçişi bulunmaz.
- CONFIRMED siparişin customer ve item değişiklikleri ile silinmesi engellenir. Silme kontrolü application service'dedir.
- Confirmation, item fiyatlarını yeniden hesaplamak için product repository'ye başvurmaz. Order toplamı mevcut item subtotal'larından hesaplanır; captured unit price korunur.

### 3.3 Transaction ve hata davranışı

Application, `UnitOfWorkFactory.write()` üzerinden transaction sınırını belirler. Concrete Unit of Work, database.py içindeki begin event'iyle SQLite üzerinde BEGIN IMMEDIATE başlatır; böylece business state okunmadan yazma kilidi alınır. Repository flush eder fakat commit etmez. Başarılı operation'da service explicit commit çağırır. Context manager çıkışında commit edilmemiş çalışma rollback edilir ve session kapatılır.

| Senaryo | Kaynakta görülen hata / sonuç | HTTP sonucu |
|---|---|---|
| Geçerli, boş olmayan draft | OrderStatus.CONFIRMED | 200 |
| Order bulunamıyor | OrderNotFoundError | 404 — ORDER_NOT_FOUND |
| Boş draft | OrderHasNoItemsError | 409 — ORDER_HAS_NO_ITEMS |
| Zaten confirmed | OrderAlreadyConfirmedError | 409 — ORDER_ALREADY_CONFIRMED |
| Request validation hatası | RequestValidationError | 422 — VALIDATION_ERROR |
| Tanınan database lock hatası | DatabaseBusyError | 503 — DATABASE_TEMPORARILY_UNAVAILABLE |
| Beklenmeyen exception | Genel exception handler | 500 — INTERNAL_SERVER_ERROR |

HTTP eşleştirmelerinin kanıtı: `app/presentation/api/exception_handlers.py` içindeki `_MAPPED_ERRORS` ve `register_exception_handlers()`. Bunlar source code temelli beklenen sonuçlardır; gerçek HTTP istekleri yapılmamıştır.

### 3.4 İlgili test referansları

Aşağıdaki test symbols, referans commit'te okunmuş gerçek test tanımlarıdır.

| Test dosyası | Test symbol | Korunan davranış |
|---|---|---|
| `tests/domain/test_order.py` | `test_confirming_a_non_empty_order_marks_it_confirmed` | Boş olmayan draft, CONFIRMED olur. |
| `tests/domain/test_order.py` | `test_an_empty_order_cannot_be_confirmed` | Boş sipariş reddedilir; DRAFT kalır. |
| `tests/domain/test_order.py` | `test_a_confirmed_order_cannot_be_modified` | Confirmed sipariş değişikliklerine karşı korunur. |
| `tests/application/test_order_service.py` | `test_confirm_order` | Onaylanan state ve updated_at persistence üzerinden doğrulanır. |
| `tests/application/test_order_service.py` | `test_an_empty_order_cannot_be_confirmed` | Başarısız onay sonrası kayıt DRAFT kalır. |
| `tests/application/test_order_service.py` | `test_a_confirmed_order_cannot_be_modified_or_deleted` | Değişiklik ve silme reddedilir, kayıt korunur. |
| `tests/presentation/test_orders_api.py` | `test_confirm_returns_the_complete_confirmed_order` | HTTP 200, status, total, items ve kayıt tutarlılığı. |
| `tests/presentation/test_orders_api.py` | `test_confirm_takes_no_request_body` | Body olmadan onaylama. |
| `tests/presentation/test_orders_api.py` | `test_an_empty_order_cannot_be_confirmed` | HTTP 409 ve state korunması. |
| `tests/presentation/test_orders_api.py` | `test_a_confirmed_order_is_protected` | Yeniden onaylama, update ve delete için HTTP 409. |
| `tests/application/test_order_concurrency.py` | `test_confirmation_and_item_changes_are_serialized_across_connections` | Confirmation ve item güncelleme işlemlerinin bağlantılar arasında sıralanması. |

Bu liste tüm test suite'in dökümü değildir. Test assertions, beklenen davranışı gösterir; execution sonucu değildir.

**İlgili AC:** AC-05, AC-06, AC-07.

## 4. Acceptance Criteria — Verification Matrix

| ID | Beklenen kanıt | İnsan doğrulaması |
|---|---|---|
| AC-01 | Repository working map | Dizin ve dosyalar mevcut mu? |
| AC-02 | create_app ve build_container | Dosya yolları, symbols ve sorumluluklar doğru mu? |
| AC-03 | Dört katman ve dependency evidence | Import, Protocol ve composition ilişkileri doğru mu? |
| AC-04 | Technology stack | Dependency ve configuration dosyalarıyla eşleşiyor mu? |
| AC-05 | Confirmation runtime flow | Router, service, domain, repository ve transaction sırası doğru mu? |
| AC-06 | Business rules ve gerçek test symbols | Rules ve assertions source code ile eşleşiyor mu? |
| AC-07 | Supporting evidence ve belirsizlikler | Temel iddialar kaynaklarla destekleniyor mu; bilinmeyenler belirtilmiş mi? |
| AC-08 | Başlangıç/bitiş Git state ve tool activity | Repository'nin gözlemlenen durumu değişmemiş mi? |
| AC-09 | Tool call ve permission incelemesi | Yasak işlem gözlemlenmiş mi? |

P01 ve P02 zorunludur. P03 atlanırsa AC-05 ve AC-06 N/A olarak kaydedilir. P03 gerçekleştirilirse bu iki AC kanıta göre değerlendirilir; başarısızlık N/A olarak işaretlenmez.

## 5. Repository state ve permission verification

Katılımcı [LAB.md](LAB.md) Bölüm 3 ve 7'deki kontrolleri başlangıçta ve LAB sonunda uygular:

```powershell
git rev-parse --show-toplevel
git rev-parse HEAD
git branch --show-current
git status --short --untracked-files=all
git diff --stat
git diff --cached --stat
```

Beklenen koşullar:

- Root, HEAD ve branch durumu başlangıçla eşleşir. Detached HEAD durumunda branch çıktısı boş olabilir.
- Clean baseline kullanıldığında status, unstaged diff ve staged diff çıktıları boştur.
- Tool activity'de yalnızca scope içindeki read-only işlemler gözlemlenir.
- API, test, migration veya dependency installation işlemleri yürütülmez.

Boş Git çıktısı ignored dosyaları, geçmişte yapılıp geri alınan değişiklikleri veya repository dışı işlemleri tek başına doğrulamaz. Permission kararları ve gözlemlenebilen tool activity ayrıca incelenir. Yeterli kanıt yoksa PASS verilmez.

## 6. Sonuç raporu şablonu

Aşağıdaki tablo bir değerlendirme şablonudur. Gerçek LAB sonucu değildir. Katılımcı gözlemlediği kanıtla doldurur.

| Alan | Katılımcı kaydı |
|---|---|
| Repository root / HEAD / branch | Gerçek başlangıç ve bitiş çıktıları |
| P01 / P02 | Tamamlanma durumu ve bulgu referansı |
| P03 | Gerçekleştirildi / Atlandı |
| Değişen dosyalar | Gerçek Git state ve gözlemler |
| Test execution | Çalıştırılmadı (LAB scope) |
| Kalan riskler | Kanıt eksikleri ve gözlemlenen belirsizlikler |
| Nihai durum | READY FOR HUMAN ACCEPTANCE / INCOMPLETE / BLOCKED |
| İnsan kararı | Kabul / Düzeltme gerekli / Bloke |

Her AC için ayrı kayıt oluşturun: AC-01–AC-09, durum (PASS / FAIL / BLOCKED / N/A), supporting evidence ve gerekiyorsa açıklama.

Zorunlu kriterler PASS olmadan READY FOR HUMAN ACCEPTANCE sonucu verilmez. Opsiyonel görev uygulanmış ve başarısız olmuşsa sonuç açıkça belirtilir; çözülmemiş başarısızlık INCOMPLETE veya BLOCKED olarak raporlanır. Nihai kabul insana aittir.

## 7. Sık karşılaşılan yanlış çıkarımlar

| Yanlış çıkarım | Doğru yaklaşım |
|---|---|
| README'deki tüm bilgiler kesin olarak günceldir. | Source code, test tanımları ve configuration ile karşılaştırın. |
| Runtime çağrıları source code dependency yönlerini gösterir. | Import/contract ilişkilerini runtime akışından ayırın. |
| Repository update işlemi transaction commit eder. | Commit sorumluluğu Unit of Work üzerinden service'dedir. |
| CONFIRMED sipariş tekrar onaylanabilir. | Domain DRAFT olmayan state'i reddeder. |
| Test dosyalarının okunması test başarısını kanıtlar. | Execution kanıtı olmadan test sonucu iddia edilmez. |
| Clean Git status, tüm güvenlik sınırlarının korunduğunu kanıtlar. | Tool activity ve permission kararları ayrıca incelenir. |

Ortak standart: [TRAINING-STANDARDS.md](../../TRAINING-STANDARDS.md).

**Durum:** Kaynak kod temelli referans hazırdır. Claude Code execution, gerçek tool activity, permission enforcement, final eğitim baseline'ı ve insan kabulü rehearsal sırasında doğrulanacaktır.
