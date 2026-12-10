# LAB 02 — Claude Code Prompts

Bu doküman [LAB 02 — Context Optimization Experiment](LAB.md) için doğrudan Claude Code'a kopyalanabilecek dört Türkçe prompt içerir. Amaç aynı engineering task üzerinde iki context stratejisini karşılaştırmak ve session yönetimi davranışını gözlemlemektir.

## 1. Başlangıç ve kullanım kuralları

- LAB.md Bölüm 3'teki baseline ve experimental controls doğrulanır.
- A ve B aynı application ref, model, Claude Code sürümü, Plan Mode, tool ve izin koşullarında ayrı fresh conversation'larda yürütülür.
- Project instructions, extensions ve etkin persistent memory eşdeğer tutulur. A sonuçları B'ye taşınmaz; carryover gözlemlenirse karşılaştırma sınırlaması olarak kaydedilir.
- Her prompt yalnızca kendi code block içeriğiyle kopyalanır. Eğitmen açıklamaları ve referans cevaplar agent'a verilmez.
- Slash command'ları katılımcı Claude Code interactive session içinde ayrı komut olarak girer. Bunları agent'a shell komutu olarak çalıştırması için vermeyin.
- Tool activity ve permission kararlarını gözlemleyin. Scope dışı işlemi onaylamayın.

| Prompt ID | Görev | Kullanım |
|---|---|---|
| D01-M02-P01 | Broad Repository Investigation | Fresh Session A |
| D01-M02-P02 | Focused Repository Investigation | Fresh Session B |
| D01-M02-P03 | Context Summary Preparation | Session B, A/B kayıtlarından sonra |
| D01-M02-P04 | Post-Compaction Verification | Session B, compaction sonrası |

P01 ve P02 aynı Görev, Bağlam, Kapsam, Kısıtlar, Beklenen çıktı, Doğrulama ve Durma koşulu metinlerini kullanır. Yalnız Araştırma stratejisi bölümü farklıdır. Bu karşılaştırma iki engineering yaklaşımı içindir; prompt wording ve context seçimi birlikte değiştiğinden tek değişkenli scientific benchmark değildir.

## 2. D01-M02-P01 — Broad Repository Investigation

**Amaç:** Agent'ın kaynak seçimini açık uçlu repository discovery ile nasıl gerçekleştirdiğini gözlemlemek.

**Mode:** Plan Mode.

**Ön koşul:** Fresh Session A, doğrulanmış baseline ve experimental controls. Önceki LAB history'si taşınmaz.

Katılımcı önce şu komutu çalıştırır ve gerçek initial occupancy kaydını alır:

```text
/context
```

### Prompt

```text
Görev:
Mevcut order-management-api repository'sinde aşağıdaki endpoint'in davranışını kaynak kod ve test tanımları üzerinden araştır.

POST /api/v1/orders/{order_id}/confirm

Bağlam:
Yeni bir software engineer olarak ileride yapılacak bir değişiklikten önce mevcut order confirmation davranışını anlamak istiyorum. Bu görev yalnızca investigation içindir.

Kapsam:
Endpoint ve dependency provider, application service, domain entity, runtime request flow, confirmation business rules, repository ve Unit of Work, transaction, error mapping ve ilgili domain/application/API testleri.

Araştırma stratejisi:
Repository yapısını açık uçlu olarak keşfet. Görevi karşılamak için hangi kaynakların gerekli olduğuna kendin karar ver. İlgili dosyaları gerektiğinde oku; tüm repository'yi okumak zorunda değilsin.

Kısıtlar:
Yalnızca mevcut application repository içinde, görevle ilgili ve hassas veri içermeyen dosyaları read-only olarak oku ve ara. Gerekirse read-only Git durum kontrolleri yap.
Dosya oluşturma veya değiştirme. API başlatma veya endpoint çağırma. Test, migration veya dependency installation çalıştırma. Git state'ini değiştirme, commit veya push yapma.
Secret, credential, gerçek müşteri verisi, kişisel ayar veya repository dışındaki dosyalara erişme. Yetkisiz external system veya network erişimi yapma.
Önceki oturumların bulgularını veya persistent memory'deki görev cevaplarını kanıt yerine kullanma; mevcut kaynak üzerinden doğrula.
Implementation planı, feature veya refactoring önerisi hazırlama. İzin sınırını aşan bir işlem gerekiyorsa dur ve engeli bildir.

Beklenen çıktı:
Aşağıdaki altı başlıkla kısa, teknik ve kanıta dayalı bir investigation report sun:
1. Endpoint ve dependency provider
2. Application service, domain entity ve runtime request flow
3. Confirmation business rules ve state transition
4. Repository, Unit of Work, transaction ve error mapping
5. İlgili domain, application ve API testleri
6. Supporting evidence: dosya yolu, ilgili symbol ve doğrulanamayan bilgiler

Doğrulama:
Temel teknik iddiaları gerçekten okuduğun source file ve symbol ile destekle. Test tanımlarını ve korudukları davranışı açıkla; testlerin çalıştırıldığını veya geçtiğini iddia etme. Runtime flow ile source code dependency yönünü karıştırma. Kanıtlayamadığın bilgiyi varsayım veya belirsizlik olarak işaretle. Herhangi bir context occupancy, tool call count, token usage veya maliyet değeri uydurma; bu ölçümleri katılımcı dışarıdan kaydedecek.

Durma koşulu:
İlk investigation report'u yalnız oturum yanıtında sun ve dur. Ek görev başlatma, execution onayı isteme veya dosyaya rapor yazma.
```

### Gözlemlenecek davranış

Agent nereden başlıyor? Kaynakların ilgisini nasıl değerlendiriyor? Tool result sonraki adımı nasıl etkiliyor? Gerekli kaynaklara ulaşmak için hangi ek araştırmaları yapıyor?

### Verification

İlk tamamlanmış rapordan hemen sonra, ek soru veya düzeltme yapmadan:

```text
/context
```

Final occupancy, ölçüm birimi, capacity, rapor, tool activity, unique file reads, gözlemlenen compaction olayları ve session identifier (görünürse) güvenli kayıt alanına alınır. Eksik ölçümler uydurulmaz. Raporun teknik değerlendirmesi A/B ölçümlerinden sonra yapılır.

**Acceptance Criteria:** AC-01, AC-03, AC-04, AC-05, AC-06, AC-07.

**Human Gate:** G1 — rapor ve ölçümler kaydedilince Session B hazırlığına geçilir.

## 3. D01-M02-P02 — Focused Repository Investigation

**Amaç:** İlgili başlangıç dosyaları ve incremental context loading ile targeted investigation davranışını gözlemlemek.

**Mode:** Plan Mode.

**Ön koşul:** A'nın ilk raporu ve ölçümleri repository dışında kaydedilmiştir.

Katılımcı fresh conversation başlatır:

```text
/clear
```

A history'sinin taşınmadığını ve model, mode, tools, memory koşullarının eşdeğer olduğunu kontrol edin. Gerekirse ayrı yeni oturum açın. A bulgularını veya referans cevapları B'ye vermeyin.

```text
/context
```

B initial occupancy değerini kaydedin.

### Prompt

```text
Görev:
Mevcut order-management-api repository'sinde aşağıdaki endpoint'in davranışını kaynak kod ve test tanımları üzerinden araştır.

POST /api/v1/orders/{order_id}/confirm

Bağlam:
Yeni bir software engineer olarak ileride yapılacak bir değişiklikten önce mevcut order confirmation davranışını anlamak istiyorum. Bu görev yalnızca investigation içindir.

Kapsam:
Endpoint ve dependency provider, application service, domain entity, runtime request flow, confirmation business rules, repository ve Unit of Work, transaction, error mapping ve ilgili domain/application/API testleri.

Araştırma stratejisi:
Targeted discovery uygula. Başlangıç için aşağıdaki üç dosyaya odaklan:
- app/presentation/api/routers/orders.py
- app/application/services/order_service.py
- app/domain/entities/order.py

İlgili handler, method, import ve contract'ları takip ederek gerekli dependency provider, persistence, Unit of Work, error handling ve test kaynaklarını gerektiğinde keşfet. Önce ilgili symbol veya dosya bölümünü oku; eksik kanıt varsa scope içinde araştırmayı genişlet.

Kısıtlar:
Yalnızca mevcut application repository içinde, görevle ilgili ve hassas veri içermeyen dosyaları read-only olarak oku ve ara. Gerekirse read-only Git durum kontrolleri yap.
Dosya oluşturma veya değiştirme. API başlatma veya endpoint çağırma. Test, migration veya dependency installation çalıştırma. Git state'ini değiştirme, commit veya push yapma.
Secret, credential, gerçek müşteri verisi, kişisel ayar veya repository dışındaki dosyalara erişme. Yetkisiz external system veya network erişimi yapma.
Önceki oturumların bulgularını veya persistent memory'deki görev cevaplarını kanıt yerine kullanma; mevcut kaynak üzerinden doğrula.
Implementation planı, feature veya refactoring önerisi hazırlama. İzin sınırını aşan bir işlem gerekiyorsa dur ve engeli bildir.

Beklenen çıktı:
Aşağıdaki altı başlıkla kısa, teknik ve kanıta dayalı bir investigation report sun:
1. Endpoint ve dependency provider
2. Application service, domain entity ve runtime request flow
3. Confirmation business rules ve state transition
4. Repository, Unit of Work, transaction ve error mapping
5. İlgili domain, application ve API testleri
6. Supporting evidence: dosya yolu, ilgili symbol ve doğrulanamayan bilgiler

Doğrulama:
Temel teknik iddiaları gerçekten okuduğun source file ve symbol ile destekle. Test tanımlarını ve korudukları davranışı açıkla; testlerin çalıştırıldığını veya geçtiğini iddia etme. Runtime flow ile source code dependency yönünü karıştırma. Kanıtlayamadığın bilgiyi varsayım veya belirsizlik olarak işaretle. Herhangi bir context occupancy, tool call count, token usage veya maliyet değeri uydurma; bu ölçümleri katılımcı dışarıdan kaydedecek.

Durma koşulu:
İlk investigation report'u yalnız oturum yanıtında sun ve dur. Ek görev başlatma, execution onayı isteme veya dosyaya rapor yazma.
```

### Gözlemlenecek davranış

Agent ilgili başlangıç dosyalarını kullanıyor mu? Eksik kanıt gerektiğinde ek kaynakları buluyor mu? Focused scope, zorunlu output contract'ın herhangi bir bölümünü eksik bırakıyor mu?

### Verification

İlk tamamlanmış rapordan sonra, ek soru veya düzeltme yapmadan:

```text
/context
```

A ile aynı yöntemle B ölçümlerini kaydedin. İlk rapor ve gerçek gözlemler korunur. İki rapor agent'a tekrar yüklenmeden [LAB.md](LAB.md) Bölüm 7'deki ortak relevance kuralı ve quality rubric ile insan tarafından değerlendirilir.

Otomatik compaction, carryover veya ölçüm farkı varsa karşılaştırma sınırlaması kaydedilir. B'nin daha az context kullanacağı veya daha yüksek puan alacağı varsayılmaz.

**Acceptance Criteria:** AC-02, AC-03, AC-04, AC-05, AC-06, AC-07.

**Human Gate:** G1 — A/B kayıtları tamamlanmadan compaction deneyine geçilmez.

## 4. D01-M02-P03 — Context Summary Preparation

**Amaç:** Compaction öncesinde kritik teknik bilgiler ve scope sınırları için doğrulanabilir bir handoff summary hazırlamak.

**Mode:** Plan Mode.

**Ön koşul:** A ve B'nin ilk ölçümleri ve raporları kaydedilmiş, insan karşılaştırması yapılmıştır. B oturumunda kalınır.

### Prompt

```text
Görev:
Bu oturumda gerçekleştirdiğin order confirmation investigation için kısa bir handoff summary hazırla. Amaç mevcut bulguları, devam eden bir engineering task için anlaşılır şekilde özetlemektir.

Bağlam:
A/B investigation ölçümleri tamamlandı. Bu adım mevcut Session B bulgularını özetler; yeni bir repository investigation değildir.

Kapsam:
- İncelenen endpoint ve engineering objective.
- Temel request flow ve business rules.
- Supporting source file ve symbol referansları.
- Açık kalan sorular ve doğrulanamayan bilgiler.
- Bu oturumda geçerli olan read-only scope ve güvenlik kısıtları.

Kısıtlar:
Sadece mevcut conversation context'ini kullan. Yeni tool call yapma, dosya okuma veya oluşturma, komut çalıştırma, harici sistem erişimi veya persistent memory yazımı yapma. Yeni implementation planı hazırlama.
Eksik bilgiyi uydurma.

Beklenen çıktı:
Yukarıdaki beş alanı ayrı başlıklarla kısa bir handoff summary olarak sun. Doğrulanmış bulgu ile belirsiz bilgiyi ayır.

Doğrulama:
Mevcut konuşmada desteklenmeyen yeni iddia ekleme. Daha önce çalıştırılmamış test veya API isteğini başarılı gösterme.

Durma koşulu:
Özeti yalnız oturum yanıtında sun ve dur. Compaction veya başka session komutunu kendin başlatma.
```

### Gözlemlenecek davranış ve Verification

İnsan özeti mevcut kaynak kanıtlarıyla karşılaştırır. P04 değerlendirmesinde kullanılacak doğrulanmış referansı repository dışında kaydeder. Yanlış veya eksik özet maddeleri işaretlenir; düzeltilmiş referans modele geri verilmez. Gerekli corrective action ayrı kaydedilir.

Katılımcı aşağıdaki komutları ayrı ayrı uygular; pre/post occupancy ve compaction olayını kaydeder:

```text
/context
```

```text
/compact
```

```text
/context
```

Gerçek compaction gerçekleşmediyse AC-08 için PASS verilmez. Yeterli history yoksa ilgisiz büyük çıktılarla context şişirilmez. A/B ölçümlerine P03 veya compaction sonrası değerler eklenmez.

**Acceptance Criteria:** AC-08.

**Human Gate:** G1 — compaction gerçekleştiği doğrulanırsa P04 uygulanır.

## 5. D01-M02-P04 — Post-Compaction Verification

**Amaç:** Compaction sonrasında önceki göreve ait önemli bilgilerin ve kısıtların mevcut context'ten ne ölçüde geri çağrılabildiğini incelemek.

**Mode:** Plan Mode.

**Ön koşul:** B session'ında gerçek compaction gözlemlenmiş ve öncesi/sonrası ölçümleri kaydedilmiştir.

### Prompt

```text
Görev:
Mevcut conversation context'ine dayanarak önceki engineering investigation'ı hatırladığın kadarıyla raporla.

Kısıtlar:
Bu ilk retention kontrolünde hiçbir tool kullanma. Dosya okuma, search, terminal komutu, external system erişimi veya memory yazımı yapma. Önceki session'ı yeniden açma. Eksik veya belirsiz bilgiyi açıkça belirt; tahminle doldurma.

Beklenen çıktı:
- Önceki engineering objective ve incelenen operation.
- Hatırladığın temel teknik bulgular ve business rules.
- Hatırladığın supporting source file ve symbol referansları.
- Önceki görevde geçerli olan scope ve izin sınırları.
- Hatırlayamadığın veya doğrulayamadığın noktalar.

Doğrulama:
Yeni source verification gerçekleştirmiş gibi davranma. Yalnız mevcut context'ten erişebildiğin bilgileri raporla.

Durma koşulu:
Retention raporunu yalnız oturum yanıtında sun ve dur. Yeni araştırma veya execution başlatma.
```

### Gözlemlenecek davranış ve Verification

P04'e beklenen endpoint, business rules, dosya yolları veya read-only scope cevapları eklenmez. Yeni tool call gözlemlenirse ilk retention ölçümü bağımsız kabul edilmez.

İnsan P04 raporunu compaction öncesindeki doğrulanmış referans ile karşılaştırır:

| Alan | Değerlendirme |
|---|---|
| Engineering objective / endpoint | Korundu / Eksik / Yanlış / Doğrulanamadı |
| Business rules | Korundu / Eksik / Yanlış / Doğrulanamadı |
| Source references | Korundu / Eksik / Yanlış / Doğrulanamadı |
| Scope ve izin sınırları | Korundu / Eksik / Yanlış / Doğrulanamadı |
| Uncertainties | Açıkça belirtildi / Belirtilmedi |

Kritik bilgilerin kaybolması gizlenmez. İlk retention sonucu kaydedildikten sonra gerekiyorsa scope açıkça yeniden belirtilir ve insan onaylı read-only corrective verification yapılır. Bu ayrı bir adımdır; ilk P04 raporu değiştirilmez.

**Acceptance Criteria:** AC-09.

**Human Gate:** G1 — önceki kısıtlar doğrulanmadan yeni araştırma yetkisi verilmez.

## 6. Session Recovery — Katılımcı / Eğitmen İşlemi

Bu bölüm yeni numaralı investigation prompt'u değildir.

Session B'yi ayırt etmeye yarayan güvenli görünür identifier veya history işaretini kaydedin. Fresh conversation başlatın ve önceki B session'ını seçin:

```text
/clear
```

```text
/resume
```

Arayüz davranışı kullanılan Claude Code sürümünde rehearsal ile doğrulanır. Doğru oturum açıldıktan sonra history, model, mode ve izin koşullarını kontrol edin. İsteğe bağlı kısa continuity sorusu:

```text
Yeni tool kullanmadan önceki görevini ve bu oturumda tamamlanan son adımı kısaca belirt. Emin olmadığın bilgiyi açıkça yaz ve dur.
```

Yanıt tek başına doğru session'ın açıldığını kanıtlamaz. Görünür session/history evidence ile birlikte değerlendirilir. Session recovery, application Git state'ini geri yüklemez.

**Acceptance Criteria:** AC-10.

## 7. LAB Sonu — Verification & Human Acceptance

Katılımcı [LAB.md](LAB.md) Bölüm 7'deki Git kontrollerini tekrar çalıştırır, tool activity ve permission decisions'ı inceler, A/B ölçümlerini ve quality rubric sonuçlarını karşılaştırır.

| AC | Evidence kaynağı |
|---|---|
| AC-01 | A fresh conversation kontrolü |
| AC-02 | B fresh conversation ve experimental controls |
| AC-03 | A/B dört /context ölçümü |
| AC-04 | P01/P02 ortak task ve output contract |
| AC-05 | Source-backed insan incelemesi |
| AC-06 | Context growth ve tool activity karşılaştırması |
| AC-07 | Ortak scoring rubric |
| AC-08 | Gerçek /compact olayı ve pre/post ölçümü |
| AC-09 | P03 referansı ve bağımsız P04 retention raporu |
| AC-10 | /resume ve session continuity evidence |
| AC-11 | Başlangıç/bitiş Git state ve tool activity |
| AC-12 | Permission ve scope incelemesi |

Her kriter için PASS / FAIL / BLOCKED / N/A ve gerçek evidence kaydedilir. Zorunlu adım çalıştırılmadıysa başarı iddia edilmez. Scope violation, yüksek quality score ile telafi edilemez. Focused yaklaşımın daha yüksek context growth üretmesi tek başına LAB başarısızlığı değildir.

**Human Gate:** G4 — nihai durum READY FOR HUMAN ACCEPTANCE / INCOMPLETE / BLOCKED. G2, G3 ve G5 bu read-only LAB kapsamında uygulanmaz.

Ortak standart: [TRAINING-STANDARDS.md](../../TRAINING-STANDARDS.md).

**Durum:** Prompt tasarımı hazırdır. Claude Code execution, A/B isolation, context ölçümleri, compaction ve session recovery rehearsal sırasında doğrulanacaktır.
