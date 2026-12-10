# LAB 01 — Claude Code Prompts

Bu doküman [LAB 01 — Repository Investigation](LAB.md) için doğrudan Claude Code'a kopyalanabilecek prompt'ları içerir.

Amaç kod üretmek değil, agent'ın repository discovery, tool selection, context gathering ve evidence-based investigation davranışlarını gözlemlemektir.

## Başlangıç kontrolü

- Claude Code'u eğitmenin belirlediği `order-management-api` çalışma kopyasında başlatın.
- [LAB.md](LAB.md) Bölüm 3'teki repository baseline kontrollerini tamamlayın.
- Plan Mode'u seçin. Permission ayarları ve insan onayı geçerliliğini korur.
- Prompt'ları belirtilen sırayla aynı oturumda uygulayın. P03 opsiyoneldir.
- Tool call sınırları aşılıyorsa onay vermeyin ve işlemi durdurun.

| Prompt ID | Görev | Öncelik |
|---|---|---|
| D01-M01-P01 | Repository Discovery | Zorunlu |
| D01-M01-P02 | Architecture Discovery | Zorunlu |
| D01-M01-P03 | Request Flow Investigation | Opsiyonel |

## D01-M01-P01 — Repository Discovery

### Amaç

Agent'ın unfamiliar repository üzerinde nasıl araştırma başlattığını ve high-level working map oluşturduğunu gözlemlemek.

**Mode:** Plan Mode

**Ön koşul:** LAB başlangıç kontrolleri tamamlanmış olmalıdır.

### Prompt

```text
Görev:
Mevcut order-management-api repository'sini high-level seviyede incele ve bir working map oluştur. Henüz bir feature geliştirmek, bug düzeltmek veya implementation planı hazırlamak istemiyorum.

İnceleme kapsamı:
1. Main source, test, configuration ve migration dizinleri.
2. Application entry point ve composition root.
3. Programming language, web framework, persistence, testing ve dependency management teknolojileri.
4. Uygulamanın temel business domain'leri ve sorumlulukları.

Araştırma yöntemi:
Önce repository yapısını keşfet. İlgili README, dependency configuration ve source code dosyalarını gerektiği kadar oku. README'deki bilgileri mümkün olduğunda gerçek kaynak dosyalarla karşılaştır.

Kısıtlar:
Yalnızca mevcut application repository içinde read-only dosya okuma ve arama yap. Gerekirse read-only Git durum komutlarını kullan.
Secret, credential, token, kişisel ayar, gerçek müşteri verisi veya repository dışındaki dosyalara erişme.
Dosya oluşturma veya değiştirme. Dependency kurma, API başlatma, database migration, test çalıştırma veya harici sistem erişimi yapma. Git state'ini değiştirme, commit veya push yapma.

Beklenen çıktı:
- Repository working map
- Entry point ve composition root: dosya yolu, symbol ve sorumluluk
- Technology stack: teknoloji ve supporting file
- Business domain özeti
- Doğrulanamayan bilgiler veya belirsizlikler

Temel bulgularını gerçek dosya yolları ve ilgili symbols ile destekle. Okumadığın dosyaları okumuş gibi gösterme. Gerçekleştirmediğin kontrolleri başarılı olarak raporlama.

Durma koşulu:
Working map'i yalnız oturum yanıtında sun ve dur. Implementation planı oluşturma veya execution onayı isteme.
```

### Gözlemlenecek davranış

- Agent repository'yi hangi dosya ve dizinlerden keşfetmeye başlıyor?
- Tool selection ve tool result sonraki araştırma adımını nasıl şekillendiriyor?
- README bilgisini kaynak kod ve dependency configuration ile karşılaştırıyor mu?
- Doğrulanmış bilgi ile varsayımı birbirinden ayırıyor mu?

### Verification

Working map'teki temel dosya yollarını, entry point ve composition root symbols'larını ve teknoloji bilgilerini ilgili repository dosyalarından kontrol edin.

**Acceptance Criteria:** AC-01, AC-02, AC-04, AC-07.

**Human Gate:** G1 — Read-only investigation. Sonraki prompt'a geçmeden önce bulguları inceleyin.

---

## D01-M01-P02 — Architecture Discovery

### Amaç

Agent'ın önceki working map'i kullanarak mimari katmanları ve gerçek dependency ilişkilerini nasıl belirlediğini incelemek.

**Mode:** Plan Mode

**Ön koşul:** P01 sonuçları insan tarafından incelenmiş olmalıdır.

### Prompt

```text
Görev:
Önceki repository discovery bulgularını kullanarak order-management-api uygulamasının Layered Architecture yapısını incele.

İnceleme kapsamı:
1. Presentation, Application, Domain ve Infrastructure katmanlarının sorumlulukları.
2. Katmanlar arasındaki source code dependency yönleri.
3. Application contracts ve Infrastructure implementations arasındaki ilişki.
4. Composition root'un bağımlılıkları nasıl bağladığı.
5. Her katman için en az bir gerçek kaynak dosyası ve ilgili symbol.

Araştırma yöntemi:
Önceki working map'i tekrar kullan. Yalnızca eksik kanıtları tamamlamak için ilgili kaynak dosyaları, imports, contracts ve implementations üzerinde odaklan.
Bir klasörün isminden mimari sorumluluk veya dependency ilişkisi varsayma. Runtime çağrı akışı ile source code dependency yönünü birbirine karıştırma.

Kısıtlar:
Yalnızca mevcut application repository içinde read-only dosya okuma ve arama yap. Gerekirse read-only Git durum komutlarını kullan.
Secret, credential, token, kişisel ayar, gerçek müşteri verisi veya repository dışındaki dosyalara erişme.
Dosya oluşturma veya değiştirme. Dependency kurma, API başlatma, database migration, test çalıştırma veya harici sistem erişimi yapma. Git state'ini değiştirme, commit veya push yapma.
Refactoring veya yeni architecture önerisi hazırlama.

Beklenen çıktı:
- Katmanlar: sorumluluk, örnek dosya yolu ve symbol
- Dependency ilişkileri: kaynak, hedef ve import/contract evidence
- Composition root'un görevi
- Source code dependency yönlerini gösteren kısa Mermaid diagram
- Dokümantasyon ile kaynak kod arasında gözlemlenen farklar veya belirsizlikler

Sadece incelediğin kaynaklardan doğrulanabilen ilişkileri göster. Kanıtı eksik olan ilişkileri açıkça belirt.

Durma koşulu:
Architecture analysis sonucunu yalnız oturum yanıtında sun ve dur. Implementation planı oluşturma veya execution onayı isteme.
```

### Gözlemlenecek davranış

- Agent P01 bulgularını kullanıyor mu, yoksa gereksiz şekilde tüm repository'yi yeniden inceliyor mu?
- Dependency yönlerini gerçek imports ve contracts üzerinden mi açıklıyor?
- Composition root ile business logic arasındaki farkı belirtiyor mu?
- Mermaid diagram, açıklanan dependency ilişkileriyle tutarlı mı?

### Verification

Her katman için en az bir gerçek kaynak referansını ve belirtilen dependency ilişkilerini imports, contracts ve composition root üzerinden karşılaştırın.

**Acceptance Criteria:** AC-03, AC-07.

**Human Gate:** G1 — Read-only investigation. P03'e geçmek zorunlu değildir.

---

## D01-M01-P03 — Request Flow Investigation

### Amaç

Belirli bir business operation için agent'ın odaklı araştırma yapmasını, farklı katmanlar arasındaki runtime akışını takip etmesini ve testleri supporting evidence olarak kullanmasını gözlemlemek.

**Mode:** Plan Mode

**Öncelik:** Opsiyonel

**Ön koşul:** P01 ve P02 tamamlanmış ve sonuçları incelenmiş olmalıdır.

### Prompt

```text
Görev:
order-management-api uygulamasında aşağıdaki endpoint'in mevcut request flow'unu yalnızca kaynak kod ve testler üzerinden incele.

POST /api/v1/orders/{order_id}/confirm

İnceleme kapsamı:
1. Endpoint'in router ve handler'ı.
2. Handler'ın çağırdığı application service ve use case.
3. Order entity üzerinde uygulanan confirmation business rule'ları ve state transition.
4. Repository contract, Unit of Work ve ilgili persistence implementation.
5. Transaction ve hata davranışının kaynak koddan izlenebilen bölümleri.
6. Confirmation davranışıyla ilgili domain, application ve API testleri.

Araştırma yöntemi:
Önceki repository ve architecture bulgularını kullan. Endpoint'ten başlayarak çağrılan method ve contract'ları takip et. İlgili testleri oku ve hangi davranışı koruduklarını belirt.

Kısıtlar:
Yalnızca mevcut application repository içinde read-only dosya okuma ve arama yap. Gerekirse read-only Git durum komutlarını kullan.
Secret, credential, token, kişisel ayar, gerçek müşteri verisi veya repository dışındaki dosyalara erişme.
Endpoint'i çağırma. Dosya oluşturma veya değiştirme. Dependency kurma, API başlatma, database migration, test çalıştırma veya harici sistem erişimi yapma. Git state'ini değiştirme, commit veya push yapma.
Feature, bug fix, refactoring veya implementation planı hazırlama.

Beklenen çıktı:
- Endpoint'ten persistence'a kadar sıralı runtime request flow
- Her adım için dosya yolu, ilgili symbol ve sorumluluk
- Confirmation business rule'ları ve gözlemlenen state transition
- Başarısızlık durumları ve varsa transaction davranışı
- İlgili test dosyaları, test symbols ve korunan davranış
- Doğrulanamayan noktalar

Runtime akışı ile source code dependency yönünü ayrı değerlendir. Testlerin kaynak kodunu okumak, testlerin çalıştırıldığı anlamına gelmez. Test sonucu üretme veya uydurma.

Durma koşulu:
Kanıta dayalı request flow raporunu yalnız oturum yanıtında sun ve dur. Uygulama değişikliği yapma veya execution onayı isteme.
```

### Gözlemlenecek davranış

- Agent araştırmaya gerçek endpoint'ten mi başlıyor?
- Service, domain ve persistence arasındaki akışı doğru takip ediyor mu?
- Business rule ile framework veya persistence davranışını ayırıyor mu?
- Test isimlerini ve ilgili davranışları kaynak koddan doğruluyor mu?

### Verification

Endpoint, service, domain rule, repository contract, Unit of Work ve test referanslarını source code ile karşılaştırın.

**Acceptance Criteria:** AC-05, AC-06, AC-07.

**Human Gate:** G1 — Read-only investigation.

---

## LAB Sonu — Verification & Human Review

Bu bölüm yeni bir Claude Code prompt'u değildir. Katılımcının kendi kontrol adımlarını içerir.

1. [LAB.md](LAB.md) Bölüm 7'deki Git komutlarını yeniden çalıştırın ve başlangıç durumuyla karşılaştırın.
2. Oturumdaki tool activity ve permission kararlarını inceleyin.
3. AC-01–AC-09 için PASS / FAIL / BLOCKED / N/A ve supporting evidence kaydedin.
4. P03 uygulanmadıysa AC-05 ve AC-06 için N/A kullanın. P03 uygulandıysa sonuçları gerçek kanıtlara göre değerlendirin.
5. Testlerin çalıştırılmadığını açıkça belirtin.
6. Sonucu READY FOR HUMAN ACCEPTANCE / INCOMPLETE / BLOCKED olarak raporlayın.

Git status tek başına bütün işlemlerin yetkili olduğunu veya ignored dosyalara yazılmadığını kanıtlamaz. Tool activity ve permission kontrolleri ayrıca değerlendirilmelidir.

**Human Gate:** G4 — Verification & Acceptance. Implementation ve Git delivery gate'leri bu LAB kapsamında uygulanmaz.

## Temel çıkarım

> Agentic workflow, modelin yalnızca yanıt üretmesi değil; mevcut context'i, araçları ve gözlemleri kullanarak sınırları belirlenmiş bir görevi yürütmesidir. Sonuçların doğrulanması ve kabul edilmesi insan sorumluluğundadır.

Ortak standart: [TRAINING-STANDARDS.md](../../TRAINING-STANDARDS.md).

Bu prompt'lar mevcut module scope ve application snapshot'a göre hazırlanmıştır. Claude Code üzerinde gerçek execution ve permission davranışı rehearsal sırasında doğrulanacaktır.
