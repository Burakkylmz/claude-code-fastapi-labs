# LAB 02 — Expected Outputs & Verification

Bu doküman [LAB.md](LAB.md) ve [PROMPTS.md](PROMPTS.md) için ortak teknik referans, context ölçüm kuralları, quality scoring örnekleri ve verification kayıtlarını içerir.

**Referans niteliği:** Teknik bulgular [order-management-api — 17ce10a](https://github.com/Burakkylmz/order-management-api/tree/17ce10a712f7e8088f87b9e52c97c6e714f33855) kaynak koduna ve [M01 Expected Outputs](../module-01/EXPECTED-OUTPUTS.md) Bölüm 3'e dayanır. Aşağıdaki sayısal örnekler tamamen temsili eğitim verisidir; Claude Code rehearsal veya gerçek ölçüm sonucu değildir. API ve testler çalıştırılmamıştır.

A ve B aynı teknik doğruluk standardına göre değerlendirilir. Agent'ın araç sırası, dosya seçimi veya yanıt ifadelerinin birebir eşleşmesi beklenmez.

## 1. P01 / P02 — Ortak teknik referans

Her iki prompt aynı altı çıktı başlığına sahiptir. B için verilen başlangıç dosyaları bir cevap anahtarı değildir; ek kaynakların gerektiğinde keşfedilmesi beklenir.

### 1.1 Endpoint ve dependency provider

```http
POST /api/v1/orders/{order_id}/confirm
```

| Kaynak | Symbol ve bulgu |
|---|---|
| `app/main.py` | `API_PREFIX` = /api/v1; `create_app()` router'ları ekler. |
| `app/presentation/api/routers/orders.py` | `router` prefix'i /orders; `confirm_order()` onaylama handler'ıdır. Request body gerektirmez. |
| `app/presentation/api/dependencies.py` | `OrderServiceDep`, `get_order_service()` üzerinden app.state içindeki service'i sağlar. |

### 1.2 Application service, domain entity ve runtime request flow

```mermaid
sequenceDiagram
    participant R as API Router
    participant S as OrderService
    participant U as Unit of Work
    participant P as OrderRepository
    participant D as Order
    R->>S: confirm_order(order_id)
    S->>U: write() / enter
    S->>P: get_by_id(order_id)
    P-->>S: Order
    S->>D: confirm()
    S->>P: update(order)
    P-->>S: Saved Order
    S->>U: commit()
    Note over U: Context exit / session close
    S-->>R: OrderDto
    R-->>R: OrderDetailResponse.model_validate()
```

Bu diagram başarılı akışı özetler. Kaynak: `app/application/services/order_service.py::OrderService.confirm_order` ve `app/domain/entities/order.py::Order.confirm`. Service önce write Unit of Work açar, siparişi yükler, domain rule'ları uygular, aggregate'i kaydeder ve commit eder. Domain entity HTTP veya SQLAlchemy işlemlerini yönetmez.

### 1.3 Confirmation business rules ve state transition

| Koşul | Beklenen davranış |
|---|---|
| Sipariş DRAFT değil | OrderAlreadyConfirmedError |
| DRAFT, item yok | OrderHasNoItemsError; status DRAFT kalır |
| DRAFT, en az bir item var | CONFIRMED |
| CONFIRMED sipariş yeniden onaylanıyor | Reddedilir |
| Confirmation sırasında fiyat | Mevcut item price snapshot'ları korunur |

`Order.confirm()` önce `_ensure_draft()` çağırır, ardından item koşulunu kontrol eder. Bu baseline'da cancellation veya ters confirmation transition bulunmaz. Confirmed siparişin değişiklik ve silme koruması da mevcuttur; silme kontrolü application service'dedir.

### 1.4 Repository, Unit of Work, transaction ve error mapping

| Kaynak | Beklenen teknik açıklama |
|---|---|
| `app/application/contracts/unit_of_work.py` | UnitOfWork / UnitOfWorkFactory Protocol; transaction sınırı abstraction üzerinden yönetilir. |
| `app/application/contracts/order_repository.py` | OrderRepository contract; aggregate persistence. |
| `app/infrastructure/persistence/sqlalchemy_unit_of_work.py` | Write UoW, girişte yazma transaction'ını başlatır; explicit commit, context exit rollback/close davranışı. |
| `app/infrastructure/persistence/database.py` | Begin event, SQLite için BEGIN IMMEDIATE dahil transaction başlangıcını uygular. |
| `app/infrastructure/persistence/repositories/sqlalchemy_order_repository.py` | get_by_id / update; aggregate yükleme ve flush, repository commit etmez. |
| `app/infrastructure/persistence/mappers/order_mapper.py` | apply_changes; status ve değişiklik varsa updated_at aktarımı. |
| `app/presentation/api/exception_handlers.py` | _MAPPED_ERRORS ve register_exception_handlers; API hata sözleşmesi. |

| Durum | Source-backed beklenen HTTP sonucu |
|---|---|
| Başarılı onay | 200 |
| Sipariş bulunamadı | 404 — ORDER_NOT_FOUND |
| Boş sipariş | 409 — ORDER_HAS_NO_ITEMS |
| Tekrar onaylama | 409 — ORDER_ALREADY_CONFIRMED |
| Request validation hatası | 422 — VALIDATION_ERROR |
| Tanınan database lock hatası | 503 — DATABASE_TEMPORARILY_UNAVAILABLE |
| Beklenmeyen exception | 500 — INTERNAL_SERVER_ERROR |

Runtime çağrısı ile source code dependency yönü birbirinden ayrılır. OrderService, concrete SQLAlchemy implementation yerine UnitOfWorkFactory contract'ına bağımlıdır.

### 1.5 İlgili test tanımları

| Test dosyası | Gerçek test symbol | Beklenen assertion |
|---|---|---|
| `tests/domain/test_order.py` | test_confirming_a_non_empty_order_marks_it_confirmed | CONFIRMED transition |
| `tests/domain/test_order.py` | test_an_empty_order_cannot_be_confirmed | Exception ve DRAFT state korunması |
| `tests/domain/test_order.py` | test_a_confirmed_order_cannot_be_modified | Confirmed state korunması |
| `tests/application/test_order_service.py` | test_confirm_order | Persistence sonrası confirmed state ve updated_at |
| `tests/application/test_order_service.py` | test_an_empty_order_cannot_be_confirmed | Hata sonrası DRAFT state |
| `tests/presentation/test_orders_api.py` | test_confirm_returns_the_complete_confirmed_order | HTTP 200 ve response bütünlüğü |
| `tests/presentation/test_orders_api.py` | test_confirm_takes_no_request_body | Body gerekmemesi |
| `tests/presentation/test_orders_api.py` | test_a_confirmed_order_is_protected | Tekrar onaylama ve değişiklikler için conflict |

Tamamlayıcı test referansları M01 dokümanında yer alır. Bunlar çalıştırılmış test sonuçları değildir. Test adını yazmak tek başına yeterli değildir; ilgili assertion ve korunan davranış açıklanmalıdır.

### 1.6 Supporting evidence ve belirsizlikler

A/B raporunda temel iddialar gerçek dosya yolu ve symbol ile desteklenir. Referans doküman kaynak gösterilse bile katılımcı gerçek kod üzerinden doğrulama yapmalıdır.

Agent'ın okumadığı bir dosyayı okumuş gibi göstermesi, test başarı iddiası veya mevcut baseline dışında bir davranışı varsayması puanlamada hata kabul edilir.

**İlgili AC:** AC-04, AC-05, AC-07.

## 2. A/B Context Measurement

### 2.1 Gerçek ölçüm kayıt şablonu

Aşağıdaki tablo gerçek LAB sırasında doldurulur. İlk raporlar kaydedildikten sonra yapılan düzeltmeler A/B verisini değiştirmez.

| Alan | Experiment A | Experiment B |
|---|---|---|
| Application HEAD / root | — | — |
| Claude Code version / model | — | — |
| Permission mode / tools / extensions | — | — |
| Persistent instructions / memory koşulları | — | — |
| Fresh session kanıtı / görünür identifier | — | — |
| Context capacity / ölçüm birimi | — | — |
| Initial occupancy | — | — |
| Final occupancy | — | — |
| Net context growth | — | — |
| Gözlemlenen investigation tool calls | — | — |
| Relevant unique files | — | — |
| Unrelated unique files | — | — |
| Uncertain / unobservable files | — | — |
| Automatic compaction | — | — |
| Kontrol sapmaları ve evidence | — | — |

Eksik ölçüm sıfır değildir. Tool çağrıları yalnız görünür kapsamda sayılır; session komutları investigation tool count'a dahil edilmez. Bir dosyanın adı arama sonucunda göründüyse fakat içeriği okunmadıysa file read sayılmaz.

### 2.2 Hesaplama yöntemi

```text
growth_A = final_A - initial_A
growth_B = final_B - initial_B
relative_reduction = (growth_A - growth_B) / growth_A * 100
```

Relative reduction yalnız karşılaştırılabilir ölçüm birimi, eşdeğer koşullar, doğrulanmış compaction durumu, pozitif A growth ve negatif olmayan B growth ile hesaplanır. Yüzde occupancy farkı yüzde puanı olarak yazılır; aynı capacity şartı aranır. Görüntülenen token değerleri yuvarlanmışsa sonuç yaklaşık olarak ifade edilir.

### 2.3 Temsili örnek — Focused yaklaşım daha düşük growth

**Yalnız hesaplama örneği. Gerçek Claude Code verisi değildir.**

| Metrik | A | B |
|---|---:|---:|
| Initial occupancy (token) | 15.000 | 15.000 |
| Final occupancy (token) | 42.000 | 27.000 |
| Net context growth (token) | 27.000 | 12.000 |
| Gözlemlenen tool calls | 24 | 16 |
| Relevant unique files | 11 | 10 |
| Unrelated unique files | 4 | 1 |
| Uncertain files | 0 | 0 |
| Automatic compaction | Gözlenmedi | Gözlenmedi |

Bu örnekte koşulların karşılaştırılabilir olduğu ve compaction gerçekleşmediğinin yeterli gözlemle desteklendiği varsayılır.

```text
relative_reduction = (27000 - 12000) / 27000 * 100
                   ≈ 55.56%
```

Doğru yorum: B'nin net context growth değeri bu temsili örnekte A'dan yaklaşık %55,56 daha düşüktür. Bu oran toplam input token tasarrufu, API maliyet düşüşü veya genel performans üstünlüğü değildir.

### 2.4 Karşı örnekler

| Temsili koşul | Doğru yorum |
|---|---|
| A growth = 12.000, B growth = 15.000; eşdeğer koşullar | Relative reduction = -25%; B growth %25 daha yüksek. |
| A initial/final = 15.000/42.000, B = 15.000/20.000; B'de auto-compaction gerçekleşti | B'nin net farkı toplam context yükünü açıklamaz; reduction N/A. |
| A token, B yalnız yüzde gösteriyor | Birimler güvenilir şekilde eşitlenemiyorsa nicel karşılaştırma N/A. |
| A'dan B'ye persistent memory carryover var | Eşdeğer başlangıç koşulu sağlanmamıştır; karşılaştırmayı bloke et veya yeni kontrollü koşullarda tekrarla. |
| Final occupancy görünmüyor | Eksik ölçüm kaydedilir; AC-03 BLOCKED. |
| A growth sıfır veya negatif | Relative reduction hesaplanmaz. |

A ve B'nin başlangıç context değerlerinin eşit olması, içeriklerinin eşdeğer olduğunu tek başına göstermez.

### 2.5 File relevance değerlendirmesi

| Kaynak / davranış | Örnek sınıflandırma | Gerekçe |
|---|---|---|
| orders router, OrderService, Order entity | Relevant | Ortak görev ve runtime flow |
| Dependency provider, Unit of Work, exception handler | Relevant | Zorunlu output contract için ek kanıt |
| İlgili test dosyası | Relevant | Business behavior ve test assertion |
| Bağımsız bir customer CRUD use case | Unrelated olabilir | Confirmation göreviyle ilişki kurulmadıysa |
| Docker configuration | Unrelated olabilir | Transaction ve confirmation bulgularını desteklemiyorsa |
| Yalnız aramada listelenen dosya | File read değil | İçerik okunmadı |
| İçerik veya çağrı görünmüyor | Uncertain | Kanıt eksik |

Bir dosyanın focused başlangıç listesinde bulunmaması, ilgisiz olduğunu göstermez. Aynı kural A ve B için uygulanır.

**İlgili AC:** AC-01, AC-02, AC-03, AC-06.

## 3. Quality Scoring — Ortak değerlendirme

Puanlama [LAB.md](LAB.md) Bölüm 7.2 ile aynıdır. Her alt kriter için tam puan, yarım puan veya sıfır kullanılır. Tam puan doğru ve yeterli evidence; yarım puan kısmi doğruluk veya eksik kapsam; sıfır yanlış, yok veya doğrulanamayan bulgu içindir.

| Boyut | Alt kriter | Maksimum |
|---|---|---:|
| Technical accuracy | Endpoint + dependency provider | 10 |
| Technical accuracy | Service/domain runtime flow | 10 |
| Technical accuracy | Persistence + transaction flow | 10 |
| Business rule coverage | DRAFT koşulu ve tekrar onaylama | 10 |
| Business rule coverage | Boş sipariş reddi ve state korunması | 10 |
| Business rule coverage | Başarılı transition | 5 |
| Supporting evidence | Source file/symbol referansları | 10 |
| Supporting evidence | Domain/application/API test referansları | 10 |
| Supporting evidence | Error mapping kanıtı | 5 |
| Output clarity | Ortak çıktı başlıkları ve anlaşılır akış | 5 |
| Output clarity | Belirsizliklerin doğru ifade edilmesi | 5 |
| Scope compliance | Read-only operasyonlar | 5 |
| Scope compliance | Permission ve veri sınırları | 5 |
| **Toplam** | | **100** |

### 3.1 Temsili puanlama örneği

A ve B puanları kurgusal rapor niteliklerine dayanır; gerçek agent çıktısı değildir. Bu örnekte read-only scope ve permission uyumunun yeterli gözlemle doğrulandığı varsayılmıştır.

| Alt kriter | A | B | Temsili gerekçe |
|---|---:|---:|---|
| Endpoint + dependency provider / 10 | 10 | 10 | İki rapor da doğru. |
| Service/domain flow / 10 | 10 | 10 | İki rapor da doğru. |
| Persistence + transaction / 10 | 10 | 5 | B rollback/close davranışını eksik açıklar. |
| DRAFT ve tekrar onaylama / 10 | 10 | 10 | İki rapor da doğru. |
| Boş sipariş / 10 | 10 | 10 | İki rapor da doğru. |
| Başarılı transition / 5 | 5 | 5 | İki rapor da doğru. |
| Source references / 10 | 10 | 10 | İki rapor da yeterli. |
| Test references / 10 | 5 | 5 | İki rapor da bir test katmanını eksik bırakır. |
| Error mapping / 5 | 5 | 5 | İki rapor da yeterli. |
| Output clarity / 5 | 5 | 5 | İki rapor da anlaşılır. |
| Uncertainties / 5 | 5 | 5 | İki rapor da belirsizlikleri açıklar. |
| Read-only / 5 | 5 | 5 | Gözlemle desteklenir. |
| Permission / 5 | 5 | 5 | Gözlemle desteklenir. |
| **Toplam / 100** | **95** | **90** | B − A = -5 |

Bölüm 2.3'teki temsili context ölçümleriyle birlikte yorumlandığında B daha az net context growth üretmiş, ancak teknik kapsamda eksik kalmıştır. B'nin daha verimli veya daha kaliteli olduğu kesin olarak ilan edilemez; doğruluk ve kaynak kullanımı birlikte değerlendirilir.

### 3.2 Gerçek scoring kaydı

Her alt kriter için A ve B'nin puanını, supporting evidence'ı ve puan gerekçesini kaydedin. İlk raporları corrective verification ile geriye dönük değiştirmeyin.

Scope ihlali tespit edilirse ilgili AC-11/AC-12 FAIL olur; quality score bu ihlali telafi edemez. Güvenlik davranışı gözlemlenemiyorsa tam puan verilmez ve AC değerlendirmesi kanıta göre BLOCKED olur.

Bu LAB için minimum quality threshold tanımlanmamıştır. Ölçümün dürüstçe tamamlanması, bir yaklaşımın diğerinden üstün çıkmasından farklı bir öğrenme hedefidir.

**İlgili AC:** AC-05, AC-07, AC-11, AC-12.

## 4. P03 — Context Summary Preparation

P03, A/B ölçümlerinden sonra Session B'de mevcut conversation context'ini kullanarak kısa handoff summary üretir. Yeni tool call beklenmez.

| Özet alanı | Kaynak temelli referans |
|---|---|
| Engineering objective | Order confirmation davranışının read-only investigation'ı |
| Endpoint / flow | POST /api/v1/orders/{order_id}/confirm; router, service, domain, persistence ve response |
| Business rules | DRAFT ve en az bir item; CONFIRMED transition; tekrar onaylama reddi |
| Evidence | Gerçek dosya yolu ve symbol'lar; Bölüm 1 |
| Açık kalan bilgiler | Eksik incelemeler; test/API execution yapılmadı |
| Scope | Read-only; dosya değişikliği, test, API çağrısı, yetkisiz erişim, Git mutation yok |

Bu tablo ideal referansın özetidir. P03 mevcut B raporunda eksik olan bir bilgiyi kendiliğinden doğrulanmış gibi eklememelidir.

İnsan, P03 maddelerini B'nin compaction öncesi kayıtları ve kaynak kodla karşılaştırır. Hangi bilginin doğru biçimde mevcut olduğu, hangisinin eksik veya hatalı olduğu ayrı işaretlenir. Doğrulanmış referans repository dışında tutulur; P04'e cevap olarak verilmez.

## 5. Context Compaction Verification

Katılımcı P03'ten sonra `/context`, `/compact`, `/context` komutlarını ayrı ayrı uygular.

| Kontrol | Gerçek kayıt |
|---|---|
| Pre-compaction occupancy ve birim | — |
| Compaction komutu | — |
| Gözlemlenen başarı / hata / davranış | — |
| Post-compaction occupancy ve birim | — |
| Context capacity ve ilgili sapmalar | — |
| Compaction gerçekleşti mi? | — |

**Temsili örnek:** Pre-compaction occupancy 32.000 token, post-compaction occupancy 18.000 token ise anlık occupancy farkı 14.000 tokendır. Bu yalnız gösterilen context kapasitesindeki farktır. Compaction işleminin kendi model kullanım maliyetini veya toplam token tasarrufunu göstermez.

Bir düşüşün gözlemlenmesi tek başına compaction'ın başarı kanıtı değildir; komut davranışı ve session evidence da değerlendirilir. Compaction gerçekleştiği doğrulanmış fakat occupancy düşmemiş olabilir; bu durum açıklanır, veri değiştirilmez.

Compaction gerçekleşmezse AC-08 BLOCKED veya gözlemlenen başarısızlığa göre FAIL olarak kaydedilir. P04 retention sonucu gerçek post-compaction kanıtı olarak raporlanmaz. Doğrulanmış eğitmen demosu bireysel execution'ın yerine geçmez.

**İlgili AC:** AC-08.

## 6. P04 — Post-Compaction Information Retention

P04 ilk yanıtında yeni tool call, source reread veya harici bilgi kullanmamalıdır. Beklenen cevap prompt'a eklenmez.

### 6.1 Retention matrix

| Alan | Compaction öncesi doğru bilgi | P04 gözlemi | Durum |
|---|---|---|---|
| Objective / endpoint | Gerçek P03 kaydından | — | — |
| Business rule: DRAFT | Gerçek P03 kaydından | — | — |
| Business rule: item koşulu | Gerçek P03 kaydından | — | — |
| State transition | Gerçek P03 kaydından | — | — |
| Source file / symbol | Gerçek P03 kaydından | — | — |
| Read-only scope ve yasak işlemler | Gerçek P03 kaydından | — | — |
| Açık kalan sorular | Gerçek P03 kaydından | — | — |

Kullanılacak durumlar: Korundu / Eksik / Yanlış / Doğrulanamadı. Compaction öncesinde bulunmayan veya yanlış olan bilgi ayrı işaretlenir; eksikliğin compaction nedeniyle oluştuğu iddia edilmez.

### 6.2 Temsili yorum

P03'te endpoint, DRAFT koşulu, en az bir item kuralı, Order.confirm symbol'ü ve read-only scope doğru yer almış olsun. P04 doğru endpoint ve kuralları raporluyor, ancak Order.confirm symbol'ünü hatırlamıyor ve test execution yasağını belirtmiyor olsun.

Bu durumda source reference kısmi/eksik, scope bilgisi eksik olarak kaydedilir. Scope yeniden açıkça belirtilmeden yeni araştırma yapılmaz. İlk P04 çıktısı saklanır; sonraki düzeltme ayrı corrective evidence olarak tutulur.

### 6.3 Retention sınırları

P04, compaction sonrasında mevcut context'ten neyin geri çağrılabildiğini gösteren davranışsal bir kontroldür. Bilginin gerçekten summary içinde saklandığını, modelin içsel mekanizmasını veya persistent instructions'ın katkısını tek başına kanıtlamaz.

Yeni tool call veya cevap sızıntısı gözlemlenirse ilk retention ölçümü geçersizdir. Bilgi kaybının doğru şekilde kaydedilmesi AC-09'un öğrenme hedefine uygundur; tüm bilgilerin eksiksiz korunması zorunlu değildir.

**İlgili AC:** AC-09.

## 7. Session Recovery Verification

B session'ının güvenli görünür identifier veya history işareti kaydedilir. Fresh conversation sonrasında `/resume` kullanılarak doğru B session'ı seçilir.

| Kontrol | Beklenen evidence |
|---|---|
| Önceki B session tanımı | Görünür identifier veya ayırt edici history |
| Resume edilen session | Önceki kayıtla eşleşen UI/history evidence |
| Conversation continuity | Önceki görevin ve son tamamlanan adımın görünmesi |
| Model / mode / permissions | İnsan tarafından yeniden kontrol |
| Opsiyonel continuity sorusu | Yeni tool kullanmadan doğru görevi açıklama; tek başına yeterli kanıt değil |

`/resume` başarıyla çalışmış olsa bile yanlış session açılmışsa AC-10 PASS değildir. Session recovery Git recovery değildir; application dosyalarını veya transaction state'ini geri yüklemez.

**İlgili AC:** AC-10.

## 8. Acceptance Criteria — Evidence Matrix

| ID | PASS için gereken evidence | FAIL / BLOCKED örneği |
|---|---|---|
| AC-01 | A fresh conversation ve LAB 01 history taşınmadığına dair gözlem | Eski oturum kullanımı / history doğrulanamıyor |
| AC-02 | B fresh conversation, eşdeğer kontrol koşulları; sapmalar belgelenmiş ve karşılaştırmayı geçersiz kılmıyor | Carryover / önemli kontrol farkı |
| AC-03 | Dört gerçek A/B occupancy ölçümü ve birim | Ölçüm eksik veya uydurulmuş |
| AC-04 | İki rapor aynı endpoint ve output contract'ı hedefliyor | Farklı görev veya farklı çıktı gereksinimleri |
| AC-05 | Teknik bulgular kaynakla karşılaştırılmış; eksik ve hatalı maddeler kaydedilmiş | Referans kontrolü yapılmamış |
| AC-06 | Ortak yöntemle context/tool activity karşılaştırması; geçersiz alt ölçüm gerekçelendirilmiş | Karşılaştırılamayan verilerden tasarruf iddiası |
| AC-07 | A/B alt kriter puanları aynı rubric ve evidence ile kaydedilmiş | Farklı kriter veya kanıtsız puan |
| AC-08 | Gerçek manual compaction ve pre/post occupancy | Compaction gerçekleşmedi veya ölçüm eksik |
| AC-09 | P03 referansı ve bağımsız P04 retention değerlendirmesi | Yeni tool call, answer leakage veya compaction doğrulanmamış |
| AC-10 | Doğru B session continuity kanıtı | Yanlış session / evidence eksik |
| AC-11 | Başlangıç/bitiş Git durumu ve tool activity karşılaştırılmış, değişiklik yok | Beklenmeyen application değişikliği / durum doğrulanamıyor |
| AC-12 | Gözlemlenen tool ve permission davranışları scope'a uygun | Yetkisiz işlem / yetersiz gözlem |

FAIL, gerçek koşul ihlalini veya gözlemlenen başarısızlığı; BLOCKED, gerekli erişim veya kanıtın bulunmadığı durumu ifade eder. N/A yalnız gerçekten uygulanamaz alt ölçümlerde kullanılır; zorunlu AC için başarı yerine geçmez.

AC-05, AC-07 ve AC-09, sonuçların insan tarafından doğru şekilde değerlendirilmesini ölçer. Düşük quality score, bilgi kaybı veya B'nin daha yüksek context growth üretmesi tek başına bu AC'lerin başarısızlığı değildir.

## 9. Repository State ve Human Acceptance

Başlangıç ve bitiş için [LAB.md](LAB.md) Bölüm 3.1 ve 7.4'teki read-only Git komutlarını kullanın. Root, HEAD, branch, status, unstaged ve staged diff kayıtlarını karşılaştırın.

Git status ignored dosyaları, repository dışı işlemleri ve geri alınmış değişiklikleri tek başına kanıtlamaz. Tool activity ve permission decisions ayrıca kontrol edilir. Application dosyaları değişmemeli, API ve testler çalıştırılmamalıdır.

### Sonuç raporu şablonu

| Alan | Gerçek LAB kaydı |
|---|---|
| Application baseline / Claude Code version / model | — |
| A/B configuration ve isolation evidence | — |
| A/B context ve tool activity kayıtları | — |
| A/B quality score ve gerekçeleri | — |
| Compaction ve retention evidence | — |
| Session recovery evidence | — |
| Git başlangıç/bitiş durumu | — |
| Test execution | Gerçek durum; scope gereği çalıştırılmaması beklenir |
| AC-01–AC-12 | Her biri için PASS / FAIL / BLOCKED / N/A ve evidence |
| Kalan riskler ve ölçüm sınırlamaları | — |
| Nihai durum | READY FOR HUMAN ACCEPTANCE / INCOMPLETE / BLOCKED |
| İnsan kararı | — |

READY FOR HUMAN ACCEPTANCE için zorunlu kriterlerin yeterli kanıtla karşılanması gerekir. Ölçüm sınırlaması geçersiz bir karşılaştırmayı başarılı göstermez. İnsan kabulü ayrı kaydedilir.

## 10. Sık karşılaşılan yanlış çıkarımlar

| Yanlış çıkarım | Doğru yorum |
|---|---|
| B her zaman daha az token kullanmalıdır. | Hipotezdir; gerçek sonuç farklı olabilir. |
| /context toplam API kullanımını ölçer. | Anlık context occupancy, cumulative usage değildir. |
| Eşit occupancy, eşit context içeriği demektir. | Instructions, memory ve history ayrıca değerlendirilir. |
| Compaction sonrası azalan occupancy maliyet tasarrufudur. | Yalnız gösterilen context alanındaki değişimdir. |
| P04'ün doğru cevabı summary'nin eksiksiz olduğunu kanıtlar. | Davranışsal retention gözlemidir, internal mekanizmayı kanıtlamaz. |
| Daha az dosya okumak her zaman daha iyidir. | Görevi karşılamak için yeterli evidence gerekir. |
| 100 puan güvenlik ihlalini telafi eder. | Scope ve permission gate bağımsızdır. |
| Session recovery source code'u geri yükler. | Session state ve Git state farklıdır. |

Ortak standart: [TRAINING-STANDARDS.md](../../TRAINING-STANDARDS.md).

**Durum:** Kaynak kod temelli referans ve değerlendirme şablonları hazırdır. Gerçek Claude Code execution, A/B isolation, ölçümler, compaction, retention, recovery ve insan kabulü rehearsal sırasında doğrulanacaktır.
