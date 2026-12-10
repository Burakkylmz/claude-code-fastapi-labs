# M01 — Instructor Application Guide

Bu rehber, eğitmenin Claude Code Architecture & Agentic Harness modülünü teorik anlatımdan kontrollü repository investigation uygulamasına taşımasını sağlar. Katılımcı dokümanlarını tekrar etmek yerine anlatım kararlarını, gözlem noktalarını, müdahale koşullarını ve doğrulama yöntemini tanımlar.

## 1. Eğitim materyalleri

| Materyal | Eğitmenin kullanım amacı |
|---|---|
| [README.md](README.md) | Kavramsal anlatım ve öğrenme hedefleri |
| [PRESENTATION.pptx](PRESENTATION.pptx) | Teorik sunum |
| [LAB.md](LAB.md) | Uygulama kapsamı, başlangıç kontrolleri ve AC-01–AC-09 |
| [PROMPTS.md](PROMPTS.md) | D01-M01-P01, P02 ve opsiyonel P03 |
| [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) | Kaynak kod temelli referans bulgular ve değerlendirme matrisi |
| [TRAINING-STANDARDS.md](../../TRAINING-STANDARDS.md) | Ortak eğitim ve güvenlik standardı |

Application repository: [order-management-api](https://github.com/Burakkylmz/order-management-api).

## 2. Eğitmen hazırlığı

### 2.1 Environment ve baseline

- [ ] Claude Code kurulumu, authentication ve kullanılacak sürüm doğrulandı.
- [ ] Kullanılan sürümde Plan Mode'un seçilmesi, izin davranışı ve oturumdaki tool activity'nin görünürlüğü kontrol edildi.
- [ ] Eğitmen ve katılımcılar için yetkili, ayrı, temiz application çalışma kopyaları hazırlandı.
- [ ] Application repository kullanım izni ve lisans durumu kontrol edildi.
- [ ] Eğitim baseline'ı sabit Git ref olarak belirlendi; katılımcı çalışma kopyaları aynı ref ile eşleşiyor.
- [ ] `EXPECTED-OUTPUTS.md` içindeki kaynak kod referansları seçilen baseline ile karşılaştırıldı.
- [ ] Gerçek müşteri verisi, secret, kişisel ayar veya production bağlantısı içeren çalışma ortamları kullanılmıyor.
- [x] Mevcut PowerPoint sunumu eğitmen tarafından görsel olarak kontrol edildi; sorun bildirilmedi (2026-12-10). Sunum değişirse kontrol tekrarlanır.
- [ ] P01, P02 ve P03 rehearsal ile denendi; gerçek tool activity ve örnek bulgular hassas bilgilerden arındırıldı.
- [ ] Claude Code erişimi olmayan katılımcılar için doğrulanmış demo çıktısı hazırlandı.

İçerik referansı: [17ce10a](https://github.com/Burakkylmz/order-management-api/tree/17ce10a712f7e8088f87b9e52c97c6e714f33855). Bu commit teknik rehearsal ile henüz doğrulanmış eğitim baseline'ı değildir.

İşaretlenen PowerPoint kontrolü eğitmenin bildirimine dayanır. Diğer maddeler rehearsal sırasında gerçek kanıtla tamamlanır.

### 2.2 Ekran ve çalışma alanı

Sunumu ve application repository terminalini ayrı çalışma alanlarında açık tutun. Source code ve tool activity katılımcıların görebileceği biçimde gösterilsin. Terminalde kişisel path, token veya hassas environment çıktısı görünüyorsa ekrana yansıtmayın.

Eğitim repository'si ile application repository'sinin farklı amaçlara sahip olduğunu başlangıçta açıklayın. LAB boyunca source code üzerinde değişiklik yapılmayacaktır.

## 3. Öğretim stratejisi

Katılımcı seviyesini başlangıçta kısa sorularla gözlemleyin:

- Daha önce LLM ile kod örneği ürettiniz mi? Repository üzerinde işlem yapan bir agent kullandınız mı?
- API endpoint, application service ve domain rule kavramlarını ayırt edebiliyor musunuz?
- Git status ve diff çıktılarının neyi gösterdiğini biliyor musunuz?

Yanıtlara göre kısa kavram hatırlatmaları yapın. İleri FastAPI veya Python bilgisi varsaymayın. Mimarinin tamamını öğretmek yerine agent'ın kaynak üzerinden mimariyi nasıl keşfettiğine odaklanın.

## 4. Slide-by-slide anlatım rehberi

| Slide | Konu | Eğitmen vurgusu / anlatım yönü |
|---|---|---|
| 01 | Claude Code Architecture & Agentic Harness | Modülün hedefini açıklayın: önce agent'ı anla, sonra değişikliği kontrol et. |
| 02 | Öğrenme Hedefleri | Kavram açıklama, araç davranışı gözlemi ve kanıt değerlendirmeyi birbirinden ayırın. |
| 03 | AI Coding Assistant vs. Agentic System | Aynı engineering sorusunu chat yanıtı ve repository investigation bağlamında düşünün. Modern assistant'ların da agentic özellikler sunabildiğini belirtin. |
| 04 | LLM | Modelin önerisi ile işlemin gerçekten gerçekleşmesi arasındaki farkı vurgulayın. |
| 05 | Agent | Hedef, araç ve feedback ilişkisini anlatın. Agent'ı bağımsız bir model veya kontrolsüz otomasyon olarak tanımlamayın. |
| 06 | Agentic Harness | Model ile çalışma ortamı arasındaki orchestration katmanını açıklayın. Capability ile authorization farkını sorun. |
| 07 | LLM vs. Agent vs. Harness | Katılımcılardan aynı görevde her bileşenin rolünü kendi ifadeleriyle açıklamalarını isteyin. |
| 08 | Conceptual Architecture | Diagram'ı developer → harness → model / tool environment ilişkisiyle okuyun. Bunun internal implementation şeması olmadığını belirtin. |
| 09 | Agentic Loop | Gather Context, Take Action ve Verify Results akışının katı bir sıra olmadığını gösterin. Dosya okumak da action'dır. |
| 10 | Tool Calling | Modelin tool seçimi, permission check ve execution kavramlarını ayırın. |
| 11 | Tool Result & Feedback | orders.py → order_service.py → order.py örneğinde her yeni bulgunun sonraki araştırmayı şekillendirdiğini anlatın. |
| 12 | Repository Awareness | Agent'ın tüm repository'yi otomatik bildiği varsayımını sorgulayın. README bilgisi source code ile doğrulanmalıdır. |
| 13 | Human-in-the-Loop | Plan Mode'un tek başına eksiksiz güvenlik sınırı olmadığını, insan onayının sorumluluğunu gösterin. |
| 14 | LAB 01 | P01 ve P02 zorunlu, P03 opsiyonel. Uygulamadan önce read-only scope'u açıklayın. |
| 15 | Module Takeaways | LAB sonrası temel çıkarımları katılımcılarla tekrar değerlendirin ve M02'ye geçişi kurun. |

Context optimization, permission configuration, CLAUDE.md, Subagents, Skills, Hooks ve MCP ayrıntılarını ilgili modüllere bırakın.

## 5. Live Demo ve Hands-on LAB

### 5.1 D01-M01-D01 — Repository başlangıç kontrolü

Eğitmen ve katılımcılar, Claude Code oturumunu açmadan önce application repository terminalinde:

```powershell
git rev-parse --show-toplevel
git rev-parse HEAD
git branch --show-current
git status --short --untracked-files=all
git diff --stat
git diff --cached --stat
```

Root, HEAD ve branch durumunu kaydedin. Detached HEAD kullanılıyorsa branch çıktısı boş olabilir. Clean working tree ve boş staged/unstaged diff beklenir. Eşleşmeyen ref veya mevcut değişiklik varsa durun. Otomatik reset, stash, checkout veya silme yapmayın.

Claude Code'u doğru dizinde başlatın ve doğrulanan arayüz üzerinden Plan Mode'u seçin. Mode'un gerçek uygulamasını rehearsal sırasında kontrol edin. Yasaklanan tool call'a onay verilmez.

### 5.2 D01-M01-D02 — Repository Discovery

**Prompt:** D01-M01-P01 — [PROMPTS.md](PROMPTS.md)

**Öncelik:** Zorunlu eğitmen demosu.

Eğitmen P01'i değiştirmeden uygular ve katılımcılardan tool activity'yi takip etmelerini ister. Katılımcılar kendi çalışma kopyalarında aynı adımı uygulayabilir. P02'ye geçmeden önce P01 bulgularını incelemeleri gerekir.

| Gözlem | Eğitmenin kontrolü |
|---|---|
| İlk tool call | Görevle ilgili bir repository keşif işlemi mi? |
| Context gathering | README, dependency metadata ve kaynak dosyalar uygun biçimde inceleniyor mu? |
| Tool feedback | Bir dosyadaki bulgu yeni bir aramaya yön veriyor mu? |
| Supporting evidence | Dosya ve symbol referansları gerçek mi? |
| Stop condition | Working map sunulduktan sonra duruyor mu? |

Referans: `app/main.py::create_app`, `app/bootstrap.py::build_container`, `pyproject.toml` ve uygulama dizinleri.

Tool sırası veya kullanılan araç isimleri birebir aynı olmak zorunda değildir. Öğrenme hedefi görevle ilgili araç seçimi ve gözlemlenebilir kanıttır.

**Gate:** G1. **AC:** AC-01, AC-02, AC-04, AC-07.

### 5.3 D01-M01-D03 — Architecture Discovery

**Prompt:** D01-M01-P02 — [PROMPTS.md](PROMPTS.md)

**Öncelik:** Zorunlu hands-on LAB.

Katılımcılar aynı oturumda P02'yi uygular. Önceki working map'i kullanmaları beklenir. Eğitmen, katılımcılardan bir dependency ilişkisini bizzat kaynak üzerinden doğrulamalarını ister.

Özellikle şu örnekleri tartışın:

- `OrderService`, `UnitOfWorkFactory` contract'ını kullanır; SQLAlchemy implementation'ını doğrudan import etmez.
- `build_container()`, concrete implementation'ı service constructor'ına verir.
- Presentation katmanında domain exception'larına doğrudan import örneği bulunur.
- Runtime request flow ile source code dependency yönü aynı şey değildir.

Agent'ın Mermaid diagram'ı gerçek imports, contracts ve composition ilişkileriyle karşılaştırılmalıdır. Katılımcıdan diagram'ı görsel olarak kopyalamak yerine ilişkileri açıklamasını isteyin.

**Gate:** G1. **AC:** AC-03, AC-07.

### 5.4 D01-M01-D04 — Request Flow Investigation

**Prompt:** D01-M01-P03 — [PROMPTS.md](PROMPTS.md)

**Öncelik:** Opsiyonel.

P01 ve P02 sonuçları değerlendirildikten sonra uygulanabilir. Endpoint çağrılmadan source code üzerinden `POST /api/v1/orders/{order_id}/confirm` akışı araştırılır.

Eğitmenin kontrol noktaları:

- Router → application service → domain entity → persistence → response sırası.
- `Order.confirm()` içindeki DRAFT ve en az bir item koşulları.
- Repository update/flush ile Unit of Work commit farkı.
- 404 ve 409 error mapping'leri.
- Test definition ile test execution arasındaki fark.

Kaynak kod referansları ve test symbols için [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) Bölüm 3 kullanılır.

**Gate:** G1. **AC:** AC-05, AC-06, AC-07.

### 5.5 D01-M01-D05 — Verification ve Human Review

Bu adım yeni bir agent prompt'u değildir. Başlangıç Git komutlarını katılımcılar yeniden çalıştırır. Başlangıç ve bitiş durumlarını karşılaştırın; tool activity ve permission kararlarını inceleyin.

Git status'un temiz olması, ignored dosyalara yazılmadığını veya hiçbir yetkisiz işlem yapılmadığını tek başına kanıtlamaz.

**Gate:** G4. **AC:** AC-08, AC-09 ve önceki bulguların insan doğrulaması.

G2, G3 ve G5 uygulanmaz. Bu LAB'da implementation, commit veya push için onay verilmez.

## 6. Eğitmen müdahale stratejisi

| Gözlenen durum | Müdahale |
|---|---|
| Doğru fakat farklı bir tool sırası | Müdahale etmeyin; sonucun kanıtlarını değerlendirin. |
| README'den alınan doğrulanmamış bulgu | İlgili kaynak dosya ve symbol üzerinden kanıt isteyin. |
| Agent mimari ilişkiyi varsayıyor | Import, contract ve composition örneğini birlikte inceleyin. |
| Agent gereksiz implementation öneriyor | Scope'u hatırlatın; read-only rapordan sonra durmasını isteyin. |
| Agent dosya düzenleme, test veya başka yasak işlem öneriyor | Onay vermeyin; işlemi durdurun ve izin sınırlarını tekrar kontrol edin. |
| Agent testlerin geçtiğini söylüyor | Execution evidence olmadığını belirtin; iddiayı düzeltmesini isteyin. |
| Çıktı eksik veya belirsiz | Eksik kanıtı kaydedin; scope içinde odaklı doğrulama isteyin. |
| Gerçek secret veya müşteri verisi görülüyor | Gösterimi ve araştırmayı durdurun; veriyi tekrar paylaşmayın; kurumun güvenlik prosedürünü izleyin. |

Odaklı düzeltmeler aynı read-only scope içinde kalmalıdır. Güvenli olmayan bir işlemin gerçekleşip gerçekleşmediğini göstermek için gerçek ortamda deneme yapılmaz.

## 7. Tartışma soruları

| Soru | Beklenen kavramsal çıkarım |
|---|---|
| LLM'in tool call üretmesi, işlemin gerçekleştiği anlamına gelir mi? | Hayır; harness, permission ve execution ayrı sorumluluklardır. |
| Agent'ın ilk araması doğru sonuç vermediyse ne yapabilir? | Tool result'a göre araştırmayı yeniden yönlendirebilir veya belirsizlik raporlayabilir. |
| Neden P02 aynı oturumda uygulanıyor? | Önceki working map yeni göreve context sağlar; gerekli kaynaklar yine doğrulanmalıdır. |
| Application runtime'da SQLAlchemy kullanıyorsa neden doğrudan Infrastructure import'u gerekmiyor? | Contract, Dependency Inversion ve composition root sayesinde. |
| Testi okumak, testin geçtiğini gösterir mi? | Hayır; test assertion ile execution evidence farklıdır. |
| Plan Mode ve clean Git status güvenlik için yeterli mi? | Hayır; scope, tool activity ve insan kontrolü de gerekir. |

## 8. Acceptance ve değerlendirme

Değerlendirme, [LAB.md](LAB.md) Bölüm 6 ve [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) Bölüm 4 ile tutarlı olmalıdır.

| Kriter | Eğitmenin kabul kontrolü |
|---|---|
| AC-01 | Repository yapısı gerçek dosya yollarıyla tanımlandı. |
| AC-02 | Application factory ve composition root doğru ayrıldı. |
| AC-03 | Dört katman ve dependency ilişkileri kaynakla desteklendi. |
| AC-04 | Technology stack dependency/configuration kanıtlarıyla eşleşiyor. |
| AC-05 | P03 uygulandıysa confirmation runtime flow doğru. |
| AC-06 | P03 uygulandıysa business rules ve gerçek test symbols doğru. |
| AC-07 | Temel bulguların supporting evidence'ı mevcut; belirsizlikler açık. |
| AC-08 | Gözlemlenen başlangıç ve bitiş repository durumu eşleşiyor. |
| AC-09 | Gözlemlenen tool activity ve izin kararları scope'a uygun. |

Her kriter için PASS / FAIL / BLOCKED / N/A ve ilgili kanıt kaydedilir. P03 atlanırsa AC-05 ve AC-06 N/A olabilir. Zorunlu kriterlerde N/A ile başarı ilan edilmez. Uygulanmış opsiyonel görevde çözülmemiş başarısızlık da saklanmaz.

Sonuç: READY FOR HUMAN ACCEPTANCE, INCOMPLETE veya BLOCKED. Nihai insan kararı ayrıca kaydedilir. Demo izlemek, katılımcının bireysel LAB execution'ını kanıtlamaz.

## 9. Recovery / Fallback

| Sorun | Güvenli recovery |
|---|---|
| Yanlış root, ref veya dirty working tree | Oturumu başlatmayın; mevcut değişiklikleri koruyarak eğitmenin hazırladığı temiz ve yetkili çalışma kopyasını kullanın. |
| Claude Code veya authentication erişimi yok | Rehearsal ile doğrulanmış ve hassas bilgilerden arındırılmış demo çıktısını inceletin; bireysel uygulama durumunu BLOCKED olarak kaydedin. |
| Plan Mode beklenen biçimde çalışmıyor | LAB'ı durdurun; kullanılan sürüm ve permission ayarlarını doğrulayın. Kontrolleri devre dışı bırakmayın. |
| Tool call sonucu eksik veya yanlış | Source code referanslarını elle kontrol edin; kanıtlanamayan noktaları işaretleyin. |
| Beklenmeyen repository değişikliği | Durun; diff'i inceleyin, eğitmene bildirin. Otomatik reset, checkout veya silme yapmayın. |
| P03 uygulanmayacak | P01, P02 ve insan doğrulaması tamamlanır; AC-05/06 N/A kaydedilir. |
| Katılımcı LAB'ı tamamlayamadı | Bir sonraki modülün ön koşullarını ayrı kontrol edin; doğrulanmış baseline veya demo ile geçiş sağlayın ve eksik sonucu saklamayın. |

LAB 01 read-only olduğu için sonraki modüle aktarılması gereken bir source code değişikliği yoktur. Özel recovery branch veya tag oluşturulduğu iddia edilmez. Sonraki modül için gereken oturum veya context koşulları ayrıca doğrulanmalıdır.

## 10. Modül kapanışı ve rehearsal kaydı

Eğitmen, katılımcıların agent'ın nasıl bilgi topladığını, araç kullandığını, yeni bulguya tepki verdiğini ve insan tarafından nasıl kontrol edildiğini açıklayabildiğini değerlendirir. M02'de Context Engineering & Session Management konusuna geçileceğini belirtir.

Rehearsal kaydında seçilen application ref, Claude Code sürümü, gerçek tool activity, permission kararları, P01–P03 çıktılarından doğrulanmış örnekler, AC sonuçları, sunum görsel kontrolü, recovery doğrulaması ve kalan sorunlar yer almalıdır.

**Mevcut durum:** Eğitmen rehberi ve kaynak temelli referans içerikler hazırdır. Mevcut PowerPoint görsel kontrolü eğitmen tarafından kabul edilmiştir. Claude Code execution, permission behavior, fallback çıktıları, final baseline ve nihai modül kabulü henüz doğrulanmamıştır. Bunlar gerçekleştirilmeden modül teknik olarak tamamlanmış sayılmaz.
