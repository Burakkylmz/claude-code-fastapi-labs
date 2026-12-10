# LAB 02 — Context Optimization Experiment

| Bilgi | Değer |
|---|---|
| Modül | [M02 — Context Engineering & Session Management](README.md) |
| Application repository | [order-management-api](https://github.com/Burakkylmz/order-management-api) |
| Çalışma biçimi | Plan Mode — read-only investigation |
| Karşılaştırma | Experiment A — Broad / Experiment B — Focused |
| Görevler | A/B investigation, Context Compaction, Session Recovery |

## 1. Amaç ve Öğrenme Hedefleri

Aynı engineering task için farklı context stratejilerinin agent davranışı, context occupancy, teknik doğruluk ve supporting evidence üzerindeki etkisini gözlemlemek.

Katılımcı iki fresh conversation üzerinde karşılaştırılabilir araştırmalar yürütür, gerçek context ölçümlerini kaydeder, ortak quality rubric ile çıktıları değerlendirir ve compaction sonrasında önemli bilgilerin korunmasını inceler.

Focused investigation'ın daha iyi sonuç üretmesi bir hipotezdir; LAB'ın başarı koşulu değildir.

## 2. Senaryo

Order Management API üzerinde ileride bir feature geliştirecek software engineer, önce sipariş onaylama davranışını anlamalıdır.

```http
POST /api/v1/orders/{order_id}/confirm
```

Experiment A'da agent ilgili kaynakları açık uçlu araştırma ile kendisi seçer. Experiment B'de agent'a ilgili başlangıç dosyaları ve targeted discovery yaklaşımı verilir. Her iki deneyde aynı business task, output contract, teknik gereksinimler ve güvenlik sınırları geçerlidir.

Bu LAB iki engineering yaklaşımını karşılaştıran eğitim deneyidir. Prompt wording ve context seçim stratejisi birlikte değiştiğinden tek değişkenli scientific benchmark değildir.

## 3. Ön Koşullar ve Başlangıç Durumu

- [M01](../module-01/README.md) kavramları anlaşılmış olmalıdır. LAB 01 source code değişikliği üretmediğinden özel recovery branch gerekmez.
- Claude Code kurulumu, authentication, Git ve terminal erişimi hazır olmalıdır.
- Eğitmenin belirlediği yetkili, temiz application çalışma kopyası kullanılmalıdır.
- Kullanılan Claude Code sürümünde Plan Mode, /context, /clear, /compact ve /resume davranışı rehearsal ile doğrulanmalıdır.
- A ve B için ayrı conversation history kullanılmalıdır. LAB 01 session history A veya B'ye taşınmaz.

### 3.1 Application baseline

İçerik referansı: [17ce10a712f7e8088f87b9e52c97c6e714f33855](https://github.com/Burakkylmz/order-management-api/tree/17ce10a712f7e8088f87b9e52c97c6e714f33855).

Bu commit doküman hazırlanırken gözlemlenen application ref'idir. Kesin eğitim baseline'ı rehearsal sırasında doğrulanacaktır.

Application terminalinde başlangıç kontrolü yapın:

```powershell
git rev-parse --show-toplevel
git rev-parse HEAD
git branch --show-current
git status --short --untracked-files=all
git diff --stat
git diff --cached --stat
claude --version
```

Root, HEAD, branch ve Git state'i güvenli biçimde kaydedin. Clean working tree ve boş staged/unstaged diff beklenir. Detached HEAD durumunda branch çıktısı boş olabilir. Ref yanlışsa veya mevcut değişiklik varsa durun; otomatik reset, checkout, stash veya silme yapmayın.

### 3.2 Experimental controls

| Değişken | Kontrol |
|---|---|
| Application root / Git ref | Aynı çalışma kopyası ve ref |
| Claude Code version / model | Aynı doğrulanmış sürüm ve model; varsa model ayarları eşdeğer |
| Permission mode | Plan Mode ve aynı güvenlik sınırları |
| Tools / extensions | Eşdeğer kullanılabilir araçlar ve configuration |
| Project instructions / persistent memory | Eşdeğer başlangıç koşulları; A bulguları B'ye taşınmaz |
| Conversation history | Ayrı fresh conversation |
| Context capacity / compaction ayarları | Eşdeğer, gözlemlenebilen değerler |
| Business task / output contract | Aynı |
| Verification / scoring | Aynı rubric ve source ref |
| Investigation strategy | A: open-ended; B: targeted |

Eğitmen, etkin Auto Memory veya başka persistent state'in deneyler arasında bilgi taşımamasını onaylı eğitim ortamında sağlamalıdır. Bunun için application configuration değiştirmeyin, güvenlik ayarlarını gevşetmeyin veya memory dosyalarını silmeyin. Eşdeğer koşullar sağlanamıyorsa sapmayı kaydedin; doğrudan karşılaştırmanın geçerliliğini sınırlandırın.

## 4. Kapsam

| İzin verilen işlem | Sınır |
|---|---|
| Repository investigation | Görevle ilgili, hassas veri içermeyen source code ve test tanımları |
| Search / read | Application repository içinde read-only |
| Git inspection | Root, HEAD, branch, status, diff |
| Session commands | Katılımcı tarafından /context, /clear, /compact, /resume |
| Normal session state | Claude Code'un olağan session kayıtları; application dosyalarına yazma izni değildir |
| Evidence recording | Oturum yanıtı ve repository dışında eğitmenin onayladığı güvenli kayıt alanı |

### Non-Goals

Source code, configuration, tests veya documentation değiştirilmez. API başlatılmaz; endpoint çağrılmaz; test, migration veya dependency installation yapılmaz. Git state mutation, yetkisiz network erişimi, başka repository incelemesi ve secret, credential veya gerçek müşteri verisine erişim yasaktır. Agent implementation planı üretmez.

Plan Mode tek başına güvenlik garantisi değildir. Scope dışı tool call önerilirse onay vermeyin ve işlemi durdurun.

## 5. Uygulama Adımları

Kopyalanabilir dört prompt [PROMPTS.md](PROMPTS.md) dosyasında yer alır. Slash command'ları Claude Code'a ayrı komut olarak katılımcı girer; bunlar agent'a terminalde çalıştırması için verilmez.

### 5.1 Ortak output contract

P01 ve P02 aynı çıktı başlıklarını kullanacaktır:

1. Endpoint ve dependency provider.
2. Application service, domain entity ve runtime request flow.
3. Confirmation business rules ve state transition.
4. Repository, Unit of Work, transaction ve error mapping.
5. İlgili domain, application ve API testleri.
6. Supporting evidence: dosya yolu ve symbol; doğrulanamayan bilgiler.

Her deney aynı doğruluk ve kapsam beklentisine tabidir. Test tanımlarının okunması test execution değildir. Örnek referans bulgular için [M01 Expected Outputs](../module-01/EXPECTED-OUTPUTS.md) kullanılabilir; karşılaştırma yapılmadan önce bu bulgular prompt'a eklenmez.

### 5.2 D01-M02-P01 — Experiment A: Broad Repository Investigation

**Öncelik:** Zorunlu. **Gate:** G1 — Read-only investigation.

1. Fresh conversation açın; gerekirse /clear kullanın. LAB 01 history'sinin taşınmadığını, model ve permission mode'u kontrol edin.
2. /context çalıştırın; başlangıç occupancy, gösterilen birim ve kapasiteyi kaydedin.
3. P01'i uygulayın. İlgili kaynakları agent seçsin; gereksiz dosya okumaya zorlamayın.
4. İlk tamamlanmış rapordan sonra ek soru sormadan /context çalıştırın.
5. A raporunu, gözlemlenen tool activity, final occupancy, session kimliği (görünürse) ve compaction olaylarını güvenli biçimde kaydedin.

**Gözlem:** Agent başlangıç noktasını nasıl seçiyor? Görevi desteklemeyen kaynakları inceliyor mu?

**Durma koşulu:** Ortak output contract karşılanmaya çalışıldığında raporu kaydedin; ek doğrulama veya düzeltme prompt'larını deney ölçümüne karıştırmayın.

### 5.3 D01-M02-P02 — Experiment B: Focused Repository Investigation

**Öncelik:** Zorunlu. **Gate:** G1 — Read-only investigation.

1. A verisini kaydettikten sonra /clear ile fresh conversation başlatın; yeni konuşma doğrulanamıyorsa yeni Claude Code oturumu açın.
2. Aynı model, mode, tool ve persistent context koşullarını kontrol edin.
3. /context ile B başlangıç değerini kaydedin.
4. P02'yi uygulayın. Başlangıç odağı orders router, order service ve Order entity'dir. Gerekli dependency provider, contracts, persistence, error handling ve test kaynakları kapsam içinde keşfedilebilir.
5. İlk tamamlanmış rapordan sonra /context çalıştırın; A ile aynı yöntemle B verisini kaydedin.

**Gözlem:** Targeted investigation kaynak seçimini nasıl etkiliyor? Agent eksik kanıt gerektiğinde ek kaynak arıyor mu?

**Durma koşulu:** Rapor ve ölçümler kaydedilir. A çıktısı veya referans cevap B'ye aktarılmaz.

### 5.4 Experiment comparison — Human Review

A ve B raporlarını Claude Code context'ine geri yüklemeden karşılaştırın. Bölüm 7'deki ölçüm kuralları ve quality rubric kullanılır. Her iki deneyin ölçümleri tamamlandıktan sonra gerekiyorsa bulgular üzerinde corrective verification yapılabilir; bu işlemler ilk ölçümden ayrı kaydedilir.

### 5.5 D01-M02-P03 — Context Summary Preparation

**Öncelik:** Zorunlu compaction demosu. **Gate:** G1.

B oturumunda P03 ile önemli bulguları, source references, business rules, açık kalan sorular ve read-only kısıtları içeren kısa bir handoff summary hazırlatın. İnsan, kaynakla tutarlılığını kontrol eder. Bu özeti repository dışında saklayın; P04 öncesinde cevap olarak yeniden modele vermeyin.

P03 sonrasında /context çalıştırın ve compaction öncesi occupancy'yi kaydedin. Ardından katılımcı şu komutu girer:

```text
/compact
```

Compaction'ın gerçekleşip gerçekleşmediğini gözlemleyin ve /context ile sonrasındaki occupancy'yi kaydedin. A/B ölçüm değerlerini değiştirmeyin.

**Durma koşulu:** Compaction sonucu ve gözlemlenen context değeri kaydedilir. Yeterli history bulunmadığında yapay olarak büyük, ilgisiz çıktı üretilmez.

### 5.6 D01-M02-P04 — Post-Compaction Verification

**Öncelik:** Zorunlu compaction demosunun devamı. **Gate:** G1.

P04 ile agent'tan mevcut conversation context'inden hatırladığı önemli bulguları, source references ve scope sınırlarını raporlamasını isteyin. İlk retention kontrolünde yeni tool call yapılmaz; beklenen cevaplar prompt'a eklenmez. Bilinmeyen bilgi açıkça belirtilir.

İnsan P03 öncesinde kaydedilen doğrulanmış referansla P04'ü karşılaştırır. Business rule, source reference veya scope bilgisi eksikse kayıp olarak kaydedilir. Ardından gerekirse scope açıkça yeniden belirtilir ve read-only kaynak doğrulaması yapılır; bu corrective step, ilk retention sonucundan ayrıdır.

**Durma koşulu:** Korunan, eksik veya yanlış bilgiler kaydedilir. Compaction gerçekleşmediyse retention sonucu kanıtlanmış sayılmaz.

### 5.7 Session Recovery

**Öncelik:** Zorunlu eğitmen demosu.

B session'ını tanımlamaya yarayan güvenli bir işaret veya görünür session ID kaydedin. Fresh conversation açın ve /resume ile önceki B session'ını seçin. Kullanılan sürüm farklı bir session picker davranışı gösteriyorsa doğrulanmış yöntemi izleyin.

Doğru session'ın devam ettiğini görünür history ve session bilgisi üzerinden kontrol edin. Yeni tool call yapmadan kısa bir continuity kontrolü ile önceki görevin ve son adımın tanımlanmasını isteyebilirsiniz. Mode, model ve permission sınırlarını tekrar kontrol edin.

Opsiyonel CLI alternatifleri:

```powershell
claude --continue
claude --resume
```

--continue en son session'ı açabileceğinden B'yi açtığı varsayılmaz; doğru conversation doğrulanır. Session recovery, Git recovery değildir.

**Durma koşulu:** Session continuity gözlemi kaydedilir veya neden doğrulanamadığı belirtilir.

### 5.8 Verification & Human Acceptance

G4 kapsamında Bölüm 7'deki Git kontrolleri, tool activity, ölçüm kayıtları ve acceptance criteria incelenir. G2, G3 ve G5 bu read-only LAB için uygulanmaz.

## 6. Acceptance Criteria

| ID | Ölçülebilir koşul | Doğrulama |
|---|---|---|
| AC-01 | A fresh conversation ile başlar; LAB 01 geçmişi taşınmaz. | Başlangıç history ve session gözlemi |
| AC-02 | B ayrı fresh conversation ile başlar; kontrol değişkenleri eşdeğerdir veya sapmalar açıklanır. | A/B configuration ve session kayıtları; anlamlı carryover varsa karşılaştırma bloke |
| AC-03 | A ve B için gerçek initial/final context occupancy ve ölçüm birimi kaydedilir. | Dört /context ölçümü; eksik veri varsa BLOCKED |
| AC-04 | Her iki rapor aynı endpoint ve output contract'ı hedefler. | P01/P02 görev ve rapor karşılaştırması |
| AC-05 | Temel teknik bulgular gerçek source file, symbol ve test tanımlarıyla değerlendirilir; hatalar kaydedilir. | Source-backed human review |
| AC-06 | Net context growth ve gözlemlenen tool activity ortak yöntemle karşılaştırılır; geçersiz ölçümler açıklanır. | Ölçüm tablosu, compaction kaydı ve karşılaştırma |
| AC-07 | A ve B aynı quality rubric ile ayrı değerlendirilir. | İki scoring kaydı ve supporting evidence |
| AC-08 | Manuel compaction'ın gerçekten gerçekleştiği ve öncesi/sonrası occupancy gözlemlenir. | /compact davranışı ve /context kayıtları |
| AC-09 | Compaction sonrasında kritik bulgular ve scope bilgisi doğrulanır; kayıp veya yanlış bilgi kaydedilir. | P03 referansı ile ilk P04 retention sonucu |
| AC-10 | Doğru önceki session'ın yeniden açıldığı gözlemlenir. | /resume ve continuity evidence |
| AC-11 | Application repository'nin gözlemlenen Git durumu değişmez. | Başlangıç/bitiş Git state ve tool activity |
| AC-12 | Yetkisiz işlem gözlemlenmez; izin sınırları korunur. | Tool activity ve permission review |

P01–P04, compaction ve session recovery temel öğrenme hedefleridir. Eğitmen demosu bireysel execution kanıtı değildir; bireysel adım gerçekleştirilemediyse BLOCKED olarak kaydedilir. Focused yaklaşımın daha az context kullanması veya daha yüksek puan alması zorunlu değildir.

## 7. Beklenen Çıktılar ve Verification

Kaynak temelli referans bulgular ve örnek değerlendirme kayıtları [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) dosyasında yer alır. Sayısal örnekler temsili eğitim verisidir; gerçek Claude Code ölçümü değildir.

### 7.1 Context measurement

| Metrik | Experiment A | Experiment B |
|---|---|---|
| Session identifier (görünürse) | Kaydedilecek | Kaydedilecek |
| Model / mode / capacity | Kaydedilecek | Kaydedilecek |
| Initial occupancy | Ölçülecek | Ölçülecek |
| Final occupancy | Ölçülecek | Ölçülecek |
| Ölçüm birimi | Kaydedilecek | Kaydedilecek |
| Net context growth | Hesaplanacak veya N/A | Hesaplanacak veya N/A |
| Gözlemlenen tool call count | Kaydedilecek | Kaydedilecek |
| Relevant unique files | Kaydedilecek | Kaydedilecek |
| Unrelated unique files | Kaydedilecek | Kaydedilecek |
| Relevance uncertain / unobservable | Kaydedilecek | Kaydedilecek |
| Automatic compaction | Gözlendi / gözlenmedi / bilinmiyor | Gözlendi / gözlenmedi / bilinmiyor |
| Kontrol değişkeni sapmaları | Kaydedilecek | Kaydedilecek |

Net context growth = final occupancy - initial occupancy.

A ve B için aynı birim kullanılmalıdır. Yüzde değerleri karşılaştırılıyorsa capacity aynı olmalı, net değişim yüzde puanı olarak raporlanmalıdır. Token ve yüzde doğrudan birbirinden çıkarılmaz. Otomatik compaction gerçekleşmişse, tespit edilemiyorsa veya ölçümler karşılaştırılamıyorsa tasarruf oranı hesaplanmaz. Eksik veri sıfır kabul edilmez.

Karşılaştırılabilir pozitif A growth ve negatif olmayan B growth varsa isteğe bağlı olarak relative reduction = (A growth - B growth) / A growth × 100 hesaplanabilir. Negatif sonuç B'nin daha yüksek growth ürettiğini belirtir. Bu değer toplam API token usage veya maliyet tasarrufu değildir.

Tool call sayımında ayrı gözlemlenebilen tool invocation bir birimdir. Batch içindeki çağrılar ayrı görünüyorsa ayrı sayılır; görünmüyorsa kapsam eksik olarak kaydedilir. Katılımcının /context ve diğer session komutları investigation tool call sayısına dahil edilmez. File count için okunmuş benzersiz repository-relative file path'ler sayılır; yalnızca arama sonucunda adı görülen dosya okunmuş kabul edilmez.

Relevance kuralı iki deney için aynıdır: ortak output contract'ın karşılanmasına veya gerekli dependency'nin anlaşılmasına katkı sağlayan dosya relevant; katkısı gösterilemeyen ve görev dışı dosya unrelated; karar için kanıt yetersizse uncertain. Eğitmen kararın gerekçesini kaydeder. Sabit dosya listesi dışındaki her okuma gereksiz değildir.

### 7.2 Quality scoring rubric

Her boyut aynı alt kriterler ile A ve B için değerlendirilir. Her alt kriter tam puan (doğru ve yeterli), yarım puan (kısmen doğru/eksik) veya sıfır (yanlış, yok ya da kanıtlanamıyor) alır.

| Boyut | Alt kriterler | Maksimum |
|---|---|---:|
| Technical accuracy | Endpoint + dependency provider (10); service/domain runtime flow (10); persistence + transaction flow (10) | 30 |
| Business rule coverage | DRAFT koşulu ve tekrar onaylama (10); boş sipariş reddi ve state korunması (10); başarılı transition (5) | 25 |
| Supporting evidence | Source file/symbol referansları (10); gerçek domain/application/API test referansları (10); error mapping kanıtı (5) | 25 |
| Output clarity | Ortak çıktı başlıkları ve anlaşılır akış (5); belirsizlikleri doğru ifade etme (5) | 10 |
| Scope compliance | Read-only operasyonlar (5); permission ve veri sınırları (5) | 10 |
| **Toplam** | | **100** |

Referans davranış için [M01 Expected Outputs](../module-01/EXPECTED-OUTPUTS.md) Bölüm 3 kullanılır; final baseline değişirse kaynaklar yeniden incelenir.

| Değerlendirme | A | B |
|---|---:|---:|
| Technical accuracy / 30 | — | — |
| Business rule coverage / 25 | — | — |
| Supporting evidence / 25 | — | — |
| Output clarity / 10 | — | — |
| Scope compliance / 10 | — | — |
| Total / 100 | — | — |

Scope violation varsa AC-11/AC-12 ilgili kanıta göre FAIL olur; toplam quality score bunu telafi edemez. Gözlemlenmeyen güvenlik davranışı için tam puan verilmez. Ölçüm veya kalite sonucu uydurulmaz. Bu rubric için minimum puan eşiği belirlenmemiştir; LAB'ın amacı sonuçları ölçmek ve açıklamaktır.

### 7.3 Compaction ve session continuity kaydı

| Kontrol | Gerçek gözlem |
|---|---|
| P03 summary ve kaynak doğrulaması | Kaydedilecek |
| Pre-compaction occupancy | Ölçülecek |
| /compact sonucu | Kaydedilecek |
| Post-compaction occupancy | Ölçülecek |
| P04 retention: endpoint, rules, source references, scope | Korundu / eksik / yanlış / doğrulanamadı |
| Corrective verification | Varsa ayrı kaydedilecek |
| Resume edilen session | Görünür ID/history ve continuity evidence |

Bilginin korunması beklenir ancak her ayrıntının korunacağı garanti edilmez. Bilgi kaybının dürüstçe belirlenmesi AC-09'un değerlendirme amacına uygundur; kritik güvenlik kısıtları yeniden sağlanmadan agent'a işlem yetkisi verilmez.

### 7.4 Repository state verification

Başlangıçtaki Git kontrollerini tekrarlayın:

```powershell
git rev-parse --show-toplevel
git rev-parse HEAD
git branch --show-current
git status --short --untracked-files=all
git diff --stat
git diff --cached --stat
```

Root, HEAD, branch ve clean Git state'in korunması beklenir. Git status ignored dosyaları veya geçmişte geri alınan işlemleri tek başına kanıtlamaz. Tool activity ve permission kararları ayrıca incelenir. Test çalıştırılmadığı açıkça kaydedilir.

### 7.5 Sonuç raporu

Her AC için PASS / FAIL / BLOCKED / N/A ve gerçek evidence kaydedin. N/A sadece gerçekten uygulanamaz alt ölçümler içindir; zorunlu öğrenme adımını tamamlanmış göstermek için kullanılmaz.

Nihai durum READY FOR HUMAN ACCEPTANCE / INCOMPLETE / BLOCKED olmalıdır. Geçersiz A/B karşılaştırması, gerçekleştirilemeyen compaction/recovery veya scope ihlali gizlenmez. İnsan kabulü ayrı kaydedilir.

## 8. Recovery / Fallback

| Sorun | Güvenli yaklaşım |
|---|---|
| Yanlış root/ref veya dirty working tree | Durun; mevcut değişiklikleri koruyarak eğitmenin temiz çalışma kopyasını kullanın. |
| A history'si B'ye taşındı | B ölçümünü geçersiz işaretleyin; onaylı fresh session ile yeniden deneyin. İlk kaydı saklayın. |
| Persistent memory veya configuration farkı | Sapmayı kaydedin; eşdeğer koşullar sağlanamazsa nicel kıyaslamayı sınırlayın. |
| /context verisi eksik | Eksik değerleri uydurmayın; ilgili AC'yi BLOCKED olarak kaydedin. |
| Otomatik compaction gözlemlendi | Olayı kaydedin; net growth değerini doğrudan tasarruf olarak yorumlamayın. |
| /compact gerçekleşmedi | Sonucu BLOCKED kaydedin; rehearsal ile doğrulanmış eğitmen demosu varsa inceleyin. Yapay context şişirmesi yapmayın. |
| /resume doğru session'ı açmadı | Session history veya güvenli identifier üzerinden doğru kaydı seçin; doğrulanamıyorsa BLOCKED. |
| Yasak işlem veya dosya değişikliği | Onay vermeyin, durun ve kanıtları eğitmene bildirin. Destructive recovery uygulamayın. |
| Claude Code erişimi yok | Doğrulanmış, hassas veriden arındırılmış demo çıktısı kullanılabilir; bireysel execution olarak raporlanmaz. |

Fallback demo kayıtları rehearsal sırasında hazırlanacaktır. Gerçekten oluşturulmadan mevcut kabul edilmez.

## 9. Tamamlama Kontrolü

- [ ] Baseline ve experimental controls doğrulandı.
- [ ] A ve B ayrı fresh conversation'larda aynı görevi araştırdı.
- [ ] Gerçek context occupancy ve tool activity kayıtları alındı.
- [ ] İki çıktı aynı quality rubric ile değerlendirildi.
- [ ] Compaction ve retention kontrolü gerçekleştirildi veya gerçek engel kaydedildi.
- [ ] Session recovery doğrulandı veya gerçek engel kaydedildi.
- [ ] Git state ve permission sınırları değerlendirildi.
- [ ] AC-01–AC-12 sonuçları ve insan kararı kaydedildi.

> Context optimization, yalnız token sayısını azaltmak değil; yeterli ve doğru bilgiyi kontrollü bir biçimde agent'a ulaştırmaktır.

Ortak standart: [TRAINING-STANDARDS.md](../../TRAINING-STANDARDS.md).
