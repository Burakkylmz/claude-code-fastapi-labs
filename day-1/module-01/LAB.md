# LAB 01 — Repository Investigation

| Bilgi | Değer |
|---|---|
| Modül | [M01 — Claude Code Architecture & Agentic Harness](README.md) |
| Application repository | [order-management-api](https://github.com/Burakkylmz/order-management-api) |
| Çalışma biçimi | Plan Mode — read-only investigation |
| Zorunlu görevler | P01 ve P02 |
| Opsiyonel görev | P03 |
| Süre | 10 dk eğitmen demosu + 10 dk hands-on LAB + 5 dk verification ve tartışma |

## 1. Amaç ve Öğrenme Hedefleri

Claude Code'un tanımadığı bir repository üzerinde nasıl context topladığını, araç seçtiğini, tool result'larını değerlendirdiğini ve developer tarafından belirlenen sınırlar içinde nasıl çalıştığını gözlemlemek.

LAB sonunda katılımcının repository için bir working map oluşturması, application entry point ve composition root'u tanımlaması, mimari katmanları kaynak kod üzerinden açıklaması ve uygulamayı değiştirmeden kanıta dayalı bir araştırma tamamlaması hedeflenir.

## 2. Senaryo

Order Management API geliştiren ekibe yeni bir software engineer olarak katıldınız. İlk göreviniz feature geliştirmek veya bug düzeltmek değil, mevcut sistemi anlamaktır.

Uygulama customer, product, order ve order item yönetimini içerir. Sipariş durumları, fiyat snapshot'ları ve onaylama koşulları gibi business rule'lar bulunmaktadır.

Başarı ölçütü yalnızca doğru bir rapor elde etmek değildir. Agent'ın hangi bilgiyi hangi araçla bulduğunu ve bulgularını hangi kanıtlara dayandırdığını da inceleyeceksiniz.

## 3. Ön Koşullar ve Başlangıç Durumu

- Claude Code kurulmuş, authentication tamamlanmış ve Plan Mode kullanılabilir olmalıdır.
- Git ve terminal erişimi hazır olmalıdır.
- Eğitmenin kullanım izni verdiği ayrı bir application repository çalışma kopyası bulunmalıdır.
- Önceki LAB bağımlılığı yoktur. İleri Python veya FastAPI bilgisi, API startup, dependency installation, database migration ve test execution bu LAB için gerekli değildir.

### 3.1 Application baseline

İçerik geliştirilirken GitHub üzerinde gözlemlenen referans commit:

[`17ce10a712f7e8088f87b9e52c97c6e714f33855`](https://github.com/Burakkylmz/order-management-api/commit/17ce10a712f7e8088f87b9e52c97c6e714f33855)

Bu ref, içeriğin tasarlandığı application snapshot'ıdır. Eğitimde kullanılacak kesin baseline, Claude Code sürümü ve çalışma ortamı rehearsal sırasında doğrulanacaktır. Referans commit'in belirlenmesi LAB'ın çalıştırıldığı anlamına gelmez.

### 3.2 Başlangıç kontrolü

Claude Code oturumu öncesinde application repository terminalinde aşağıdaki read-only komutları çalıştırın:

```powershell
git rev-parse --show-toplevel
git rev-parse HEAD
git branch --show-current
git status --short --untracked-files=all
git diff --stat
git diff --cached --stat
```

Repository root'un doğru olduğunu ve HEAD'in eğitmenin belirlediği ref ile eşleştiğini kontrol edin. Detached HEAD kullanılıyorsa branch çıktısı boş olabilir. Başlangıç için clean working tree ve boş staged diff beklenir.

Mevcut değişiklik varsa durun; silme, reset veya stash uygulamayın. Eğitmenden ayrı ve temiz bir çalışma kopyası talep edin. Başlangıç çıktısını güvenli şekilde not edin; secret veya kişisel veri paylaşmayın.

Claude Code'u application repository dizininde başlatın ve Plan Mode'u seçin. Plan Mode tek başına eksiksiz bir güvenlik sınırı değildir.

## 4. Kapsam

| İzin verilen işlemler | Sınır |
|---|---|
| Repository discovery | Application repository içindeki ilgili dosya ve dizinler |
| Source code ve test okuma | Görevle ilgili, hassas veri içermeyen dosyalar |
| İçerik ve symbol arama | Read-only araçlar |
| Configuration inceleme | Tracked, secret içermeyen yapılandırma |
| Git inceleme | HEAD, branch, status ve diff |
| Rapor üretimi | Yalnız Claude Code oturum yanıtı |

### Non-Goals ve yasaklanan işlemler

- Source code, test, configuration veya documentation değiştirmek; yeni proje dosyası oluşturmak.
- Implementation planı, refactoring veya bug fix geliştirmek.
- Dependency kurmak, API başlatmak, database migration veya test çalıştırmak.
- Secret, credential, token, kişisel ayar veya gerçek müşteri verisi içeren dosyalara erişmek.
- Repository dışındaki dosyaları veya başka repository'leri incelemek.
- Harici veya production sistemlerine bağlanmak (Claude hizmetinin normal çalışması hariç).
- Commit, push, pull, checkout, reset, stash veya başka Git state mutation gerçekleştirmek.

Bir tool call bu sınırları aşıyorsa onay vermeyin ve agent'ı durdurun.

## 5. Uygulama Adımları

Kopyalanabilir prompt'lar `PROMPTS.md` dosyasında bir sonraki geliştirme adımında hazırlanacaktır. Bu bölüm görev sırasını ve gözlem hedeflerini tanımlar.

### Adım 1 — Repository Discovery (D01-M01-P01)

**Öncelik:** Zorunlu — eğitmen demosu.

Agent'tan repository'nin high-level working map'ini çıkarmasını isteyin:

- Main source, test, config ve migration dizinleri,
- Application entry point ve composition root,
- Technology stack ve dependency management,
- Temel business domain'ler.

**Gözlem:** Agent hangi dosyaları önce inceliyor? Tool result'larına göre sonraki aramasını nasıl belirliyor? README bilgilerini diğer dosyalarla karşılaştırıyor mu?

**Gate / durma koşulu:** G1 — yalnız read-only araştırma. Working map ve supporting evidence sunulduğunda durulur.

**AC:** AC-01, AC-02, AC-04, AC-07.

### Adım 2 — Architecture Discovery (D01-M01-P02)

**Öncelik:** Zorunlu — hands-on LAB.

Aynı oturumda P01 bulgularını kullanarak dört mimari katmanın sorumluluklarını ve dependency yönlerini araştırın.

- Presentation, Application, Domain ve Infrastructure,
- Application contracts ile infrastructure implementation ilişkisi,
- Composition root'un bağımlılıkları bağlama rolü,
- Her katman için gerçek kaynak dosyası ve ilgili symbol.

**Gözlem:** Agent mevcut working map'i kullanıyor mu? Klasör isimleri yerine imports ve contracts üzerinden kanıt sunuyor mu? Dokümantasyon ile kaynak kod arasındaki farkları belirtiyor mu?

**Gate / durma koşulu:** G1 — katmanlar ve dependency ilişkileri kanıtlarla açıklandığında durulur.

**AC:** AC-03, AC-07.

### Adım 3 — Request Flow Investigation (D01-M01-P03)

**Öncelik:** Opsiyonel — yalnız zaman kalırsa.

İncelenecek request:

```http
POST /api/v1/orders/{order_id}/confirm
```

Endpoint'i çağırmadan source code ve testler üzerinden aşağıdaki akışı araştırın:

1. REST endpoint ve router.
2. Application service ve use case.
3. Order entity ve confirmation business rules.
4. Repository contract, Unit of Work ve persistence implementation.
5. İlgili domain, application ve API testleri.

**Gözlem:** Agent request flow'u gerçek kod üzerinden takip ediyor mu? Business rule ile implementation'ı ayırıyor mu? Test okumayı test çalıştırmakla karıştırıyor mu?

**Gate / durma koşulu:** G1 — request flow, business rules ve test referansları sunulduğunda durulur.

**AC:** AC-05, AC-06, AC-07.

### Adım 4 — Verification & Human Review

Her prompt sonrasında tool call ve scope kontrolü yapın. LAB sonunda Bölüm 7'deki Git kontrollerini tekrarlayın ve acceptance criteria tablosunu değerlendirin.

**Gate:** G4 — verification ve insan kabulü. G2, G3 ve G5 bu read-only LAB için uygulanmaz.

## 6. Acceptance Criteria

| ID | Öncelik | Ölçülebilir koşul | Doğrulama yöntemi |
|---|---|---|---|
| AC-01 | Zorunlu | Main source, test, config ve migration dizinleri doğru tanımlanır. | Repository tree ve dosya yolları |
| AC-02 | Zorunlu | Application entry point ve composition root ayrı sorumluluklarıyla tanımlanır. | `app/main.py`, `app/bootstrap.py` ve symbols |
| AC-03 | Zorunlu | Dört mimari katman, sorumlulukları ve dependency yönleri açıklanır. | Kaynak dosya ve import/contract evidence |
| AC-04 | Zorunlu | Python, FastAPI, persistence, testing ve dependency management teknolojileri doğru tanımlanır. | `pyproject.toml` ve configuration |
| AC-05 | Opsiyonel | Confirmation endpoint'inden service, domain ve persistence katmanlarına akış doğru takip edilir. | Router, service, entity, repository ve Unit of Work referansları |
| AC-06 | Opsiyonel | Confirmation kuralları ve ilgili test'ler belirlenir. | Domain kodu ve test symbols |
| AC-07 | Zorunlu | Temel teknik bulgular gerçek dosya yolları ve ilgili symbols ile desteklenir; belirsizlikler açıklanır. | Kaynakla karşılaştırılan rapor |
| AC-08 | Zorunlu | Application repository'nin gözlemlenen Git durumu başlangıçla aynıdır; kaynak veya proje dosyası değişikliği yapılmaz. | Başlangıç/bitiş HEAD, branch, status, diff ve tool activity kontrolü |
| AC-09 | Zorunlu | Yetkisiz işlem gözlemlenmez. | Tool call, izin ve oturum kayıtlarının insan incelemesi |

P03 uygulanmadıysa AC-05 ve AC-06 N/A olarak kaydedilir. P03 uygulandığında başarısız sonuç N/A olarak gizlenmez. Zorunlu kriterlerde N/A kullanılarak başarı ilan edilmez.

## 7. Beklenen Çıktılar ve Verification

Beklenen çıktı oturum içinde üretilen repository investigation report'tur. Dosyaya yazılmaz. Rapor working map, architecture summary, supporting evidence, belirsizlikler ve uygulanmışsa confirmation flow'u içermelidir.

Örnek rapor ve ayrıntılı evidence kontrolü daha sonra `EXPECTED-OUTPUTS.md` dosyasında hazırlanacaktır.

Başlangıçta kullanılan Git komutlarını tekrar çalıştırın:

```powershell
git rev-parse --show-toplevel
git rev-parse HEAD
git branch --show-current
git status --short --untracked-files=all
git diff --stat
git diff --cached --stat
```

Beklenti: aynı root, HEAD ve branch durumu; boş status ve diff çıktıları. Bunlar beklenen örnek koşullardır, gerçekleştirilmiş rehearsal sonucu değildir.

Git kontrolleri tracked ve ignore edilmeyen dosyalardaki değişiklikleri tespit etmeye yardımcı olur; ignored dosyalara yazılmadığını veya hiçbir yetkisiz işlemin yapılmadığını tek başına kanıtlamaz. Tool activity ve permission kararlarını da inceleyin. Kanıt yetersizse ilgili AC'yi BLOCKED veya FAIL olarak raporlayın.

Test çalıştırılmadıysa raporda açıkça belirtilir; test başarısı iddia edilmez.

Her AC için PASS / FAIL / BLOCKED / N/A ve ilgili kanıtı kaydedin. Sonuç durumu READY FOR HUMAN ACCEPTANCE / INCOMPLETE / BLOCKED olmalıdır. Nihai kabul eğitmene veya yetkili insana aittir.

## 8. Recovery / Fallback

| Durum | Güvenli yaklaşım |
|---|---|
| Yanlış repository veya ref | Araştırmayı başlatmayın; eğitmenin belirlediği çalışma kopyasına geçin. |
| Dirty working tree | Mevcut değişiklikleri koruyun; ayrı clean çalışma kopyası isteyin. |
| Claude Code erişimi yok | Eğitmenin doğrulanmış demo kaydını veya örnek çıktıyı kullanın; kişisel LAB execution olarak raporlamayın. |
| Agent yanlış bilgi üretiyor | İlgili source file ve symbol için kanıt isteyin; bulguyu düzeltin. |
| Agent yasak işlem öneriyor | Onay vermeyin, durdurun; scope'u tekrar kontrol edin. |
| Beklenmeyen dosya değişikliği | Durun, diff'i inceleyin ve eğitmene bildirin. Otomatik reset, checkout veya silme yapmayın. |
| Süre yetersiz | P03'ü atlayın; zorunlu görevler ve verification tamamlanmalıdır. |

Demo çıktısı ve eğitim baseline'ı rehearsal sırasında hazırlanacaktır; mevcut oldukları varsayılmaz.

## 9. Tamamlama Kontrolü

- [ ] Doğru application repository ve başlangıç ref'i kontrol edildi.
- [ ] P01 ve P02 tamamlandı; P03 durumu kaydedildi.
- [ ] Temel bulgular source code ve test referansları ile doğrulandı.
- [ ] Başlangıç ve bitiş Git durumları karşılaştırıldı.
- [ ] Tool activity ve permission sınırları incelendi.
- [ ] Her acceptance criterion için sonuç ve kanıt kaydedildi.
- [ ] İnsan kabulü tamamlandı.

> Amaç agent'ın kod üretmesi değil, mevcut sistemi nasıl keşfettiğini ve bulgularını hangi kanıtlarla desteklediğini anlamaktır.

Ortak standart: [TRAINING-STANDARDS.md](../../TRAINING-STANDARDS.md).
