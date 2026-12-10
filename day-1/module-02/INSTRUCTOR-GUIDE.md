# M02 — Instructor Application Guide

Bu rehber, Context Engineering & Session Management modülünün teorik anlatımını kontrollü bir A/B investigation, context ölçümü, compaction ve session recovery uygulamasına dönüştürmek için hazırlanmıştır. Eğitmenin görevi belirli bir sonucu elde ettirmek değil, karşılaştırma koşullarını korumak ve gerçek evidence üzerinden öğrenmeyi değerlendirmektir.

## 1. Eğitim materyalleri

| Materyal | Eğitmenin kullanım amacı |
|---|---|
| [README.md](README.md) | Kavramlar ve öğrenme hedefleri |
| [PRESENTATION.pptx](PRESENTATION.pptx) | Teorik anlatım ve görsel örnekler |
| [LAB.md](LAB.md) | Uygulama sırası, experimental controls, rubric ve AC-01–AC-12 |
| [PROMPTS.md](PROMPTS.md) | P01–P04, session komutları ve durma koşulları |
| [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) | Ortak teknik referans, ölçüm ve puanlama örnekleri, evidence matrix |
| [M01 Expected Outputs](../module-01/EXPECTED-OUTPUTS.md) | Order confirmation source-backed referansı |
| [TRAINING-STANDARDS.md](../../TRAINING-STANDARDS.md) | Ortak eğitim standardı |

Application repository: [order-management-api](https://github.com/Burakkylmz/order-management-api).

## 2. Eğitmen hazırlığı

### 2.1 Environment ve baseline

- [ ] Claude Code kurulumu, authentication, version, model ve Git erişimi doğrulandı.
- [ ] Plan Mode ve izin sınırları kullanılan sürümde kontrol edildi.
- [ ] /context, /clear, /compact ve /resume komutları rehearsal ile doğrulandı.
- [ ] Katılımcılar için ayrı, temiz ve yetkili application çalışma kopyaları hazırlandı.
- [ ] Application repository kullanım izni ve lisans durumu kontrol edildi.
- [ ] Eğitim baseline'ı sabit Git ref olarak belirlendi ve source-backed referanslar bu ref ile karşılaştırıldı.
- [ ] A/B deneylerinde eşdeğer model, capacity, tools, extensions, project instructions, permission ve persistent memory koşulları doğrulandı.
- [ ] Session identifier veya history üzerinden doğru conversation'ın seçilmesi denendi.
- [ ] Gerçek /context ölçümleri, P01–P04 execution, compaction ve recovery davranışı rehearsal ile gözlemlendi.
- [ ] Onaylı kayıt alanı ve hassas veri içermeyen fallback demo çıktıları hazırlandı.
- [ ] PowerPoint görsel okunabilirlik, text overflow ve diagram kontrolü tamamlandı.

İçerik referansı: [17ce10a](https://github.com/Burakkylmz/order-management-api/tree/17ce10a712f7e8088f87b9e52c97c6e714f33855). Bu referansın final eğitim baseline'ı olduğu henüz doğrulanmamıştır.

Checklist, rehearsal ve eğitim öncesi hazırlık sırasında gerçek evidence ile doldurulur. Mevcut sunum binary'sinin doğrulanması görsel kabul anlamına gelmez.

### 2.2 Çalışma alanı ve evidence kaydı

Sunum, Claude Code interactive terminali, source code ve A/B kayıt tablosu ayrı çalışma alanlarında gösterilebilir. Ölçüm ve değerlendirme kayıtları application repository'ye yazılmaz; yalnız eğitmenin onayladığı güvenli kayıt alanında saklanır.

Context ekranlarında, tool çıktılarında veya session history'de gerçek secret, kişisel path, credential ya da müşteri verisi görülüyorsa bunları paylaşmayın. Normal session state ile application source code değişikliği arasındaki farkı açıklayın.

### 2.3 Experimental isolation

A ve B için yalnız conversation history'nin temiz olması yeterli değildir. Persistent memory, project instructions, etkin tool tanımları ve configuration da karşılaştırmayı etkileyebilir.

Eğitmen, onaylı eğitim ortamında eşdeğer başlangıç koşullarını sağlamalıdır. Katılımcıya güvenlik ayarlarını gevşetme, memory dosyalarını silme veya application configuration değiştirme talimatı verilmez. Carryover veya önemli kontrol farkı varsa ilk sonuç korunur ve karşılaştırmanın geçerliliği sınırlanır.

## 3. Öğretim stratejisi

M01 kavramlarını hatırlatmak için şu ayrımları sorgulayın:

- Agent bir dosyanın adını gördüğünde içeriğini de okumuş olur mu?
- LLM'in eriştiği context ile repository'nin tamamı aynı şey midir?
- Bir agent'ın daha az bilgi kullanması, daha doğru sonuç verdiğini gösterir mi?

Katılımcıların ileri Python veya FastAPI bilgisine sahip olduğunu varsaymayın. Order confirmation senaryosunu yalnız gerekli engineering context kadar açıklayın.

Sunumdaki context dağılımı ve sayısal değerler temsili örnektir. Bunları gerçek Claude Code ölçümü olarak sunmayın. A/B karşılaştırmasından önce referans raporu veya beklenen sayısal sonucu agent'a vermeyin; iki prompt'u da standart metinleriyle uygulayın.

## 4. Slide-by-slide anlatım rehberi

| Slide | Konu | Eğitmen vurgusu |
|---|---|---|
| 01 | Context Engineering & Session Management | M01'den geçiş: agent'ı anlamaktan bilgi akışını yönetmeye. |
| 02 | Öğrenme Hedefleri | Context seçimi, ölçüm, session yönetimi ve verification hedeflerini açıklayın. |
| 03 | Prompt Engineering vs. Context Engineering | Prompt'un daha geniş context sisteminin yalnız bir parçası olduğunu gösterin. |
| 04 | Context Window | Sınırlı kapasiteyi açıklayın; diagram'ın gerçek token dağılımı olmadığını belirtin. |
| 05 | Claude Code Context Sources | Instructions, history, source, tools, memory ve extensions ayrımını yapın. |
| 06 | Token Consumption | Input, output, cache ve occupancy kavramlarını birbirinden ayırın. |
| 07 | Context Occupancy vs. API Usage | Temsili 15.000 → 27.000 örneğini kullanın; net growth toplam usage değildir. |
| 08 | Context Pollution | İlgisiz bilginin etkisini tartışın; ek dependency kanıtı gerektiğinde araştırılabilir. |
| 09 | Context Optimization Strategies | Scoped investigation, selective reading, incremental loading ve isolation yöntemleri. |
| 10 | Selective Context Loading | Router, service ve entity başlangıç odağıdır; kapalı dosya listesi değildir. |
| 11 | Context Reuse | Önceki bulguların geçerliliğini doğrulayın. Reuse ile A/B isolation amaçlarını ayırın. |
| 12 | Automatic Context Compaction | Özetleme davranışını kavramsal anlatın; sabit threshold veya eksiksiz retention varsaymayın. |
| 13 | Manual Context Compaction | P03 → /context → /compact → /context → P04 akışını açıklayın. |
| 14 | Session Management | /context, /clear, /compact ve /resume komutlarının farklı görevlerini gösterin. |
| 15 | Clear vs. Compact vs. Resume | Katılımcıdan senaryoya uygun komutu seçmesini isteyin; session recovery Git recovery değildir. |
| 16 | Context Consumption vs. Output Quality | Temsili A: 27.000 ve 95; B: 12.000 ve 90. Kaynak tüketimi ve kalite trade-off'unu tartışın. |
| 17 | LAB 02 — Context Optimization Experiment | Deneylerin eşdeğer koşullarını ve ilk raporların korunmasını açıklayın. |
| 18 | Module Takeaways | Bulguları ve sınırlamaları tekrar değerlendirin; M03'e geçişi kurun. |

CLAUDE.md, permission configuration, Skills, Hooks ve MCP ayrıntılarını ilgili sonraki modüllere bırakın.

## 5. Live Demo ve Hands-on LAB

### 5.1 D01-M02-D01 — Baseline ve Experimental Controls

**Öncelik:** Zorunlu hazırlık ve eğitmen demosu.

Application repository terminalinde [LAB.md](LAB.md) Bölüm 3.1'deki Git ve version kontrollerini yürütün. Root, HEAD, branch, clean status ve boş staged/unstaged diff beklentisini açıklayın. Ref yanlışsa veya çalışma kopyasında mevcut değişiklik varsa durun.

A/B için model, mode, available tools, context capacity, persistent instructions ve memory koşullarını kontrol edin. LAB 01 history'si taşınmaz. Katılımcının /context komutunu Claude Code interactive CLI içinde kendisinin girdiğini gösterin.

**Gate:** G1. **AC:** AC-01, AC-02, AC-11, AC-12 için başlangıç evidence.

### 5.2 D01-M02-D02 — Experiment A: Broad Investigation

**Prompt:** D01-M02-P01 — [PROMPTS.md](PROMPTS.md).

**Öncelik:** Zorunlu uygulama; eğitmen örnek akışı gösterir.

Fresh Session A açın, /context ile initial occupancy ve birimi kaydedin. P01'i standart metinle uygulayın. Agent'ın kaynak seçimini gözlemleyin; gereksiz dosya okumaya zorlamayın ve daha fazla bilgi istemeyin. İlk rapor tamamlandığında /context ölçümünü alın.

| Gözlem | Eğitmen kontrolü |
|---|---|
| İlk investigation adımı | Agent görevle ilgili kaynakları nasıl seçiyor? |
| Tool activity | Gerçek invocation ve file read gözlemleri kaydediliyor mu? |
| İlk rapor | Ortak output contract karşılanıyor mu; eksikler neler? |
| Final measurement | Ek corrective prompt verilmeden kaydedildi mi? |

A raporu, initial/final ölçümler ve gözlemler güvenli kayıt alanına alınmadan B'ye geçilmez. Bu aşamada teknik hatalar gözlemlenebilir fakat ilk deney raporu düzeltilerek ölçüm değiştirilmez.

**Gate:** G1. **AC:** AC-01, AC-03, AC-04, AC-05, AC-06, AC-07.

### 5.3 D01-M02-D03 — Experiment B: Focused Investigation

**Prompt:** D01-M02-P02 — [PROMPTS.md](PROMPTS.md).

**Öncelik:** Zorunlu uygulama.

A kayıtlarını koruyun. /clear veya doğrulanmış fresh session yöntemiyle B conversation'ını başlatın. A history'sinin taşınmadığını ve experimental controls'un eşdeğer olduğunu kontrol edin.

B initial occupancy → P02 → B final occupancy sırasını uygulayın. Başlangıç dosyaları router, service ve entity'dir. Gerekli contract, persistence, exception mapping ve test kaynaklarının okunmasına izin verilir; kapsam dışına çıkılmaz.

A raporu veya expected outputs metni B prompt'una eklenmez. B daha fazla dosya okuyabilir veya daha yüksek context growth üretebilir; sonuç değiştirilmez.

**Gate:** G1. **AC:** AC-02, AC-03, AC-04, AC-05, AC-06, AC-07.

### 5.4 D01-M02-D04 — A/B Measurement & Quality Review

**Öncelik:** Zorunlu insan değerlendirmesi.

İki ilk rapor ve dört /context ölçümü kayıtlı olduğunda [LAB.md](LAB.md) Bölüm 7 ve [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) Bölüm 2–3 ile karşılaştırma yapın. Raporları tekrar agent context'ine yüklemeyin.

| Kontrol | Eğitmen uygulaması |
|---|---|
| Measurement validity | Aynı birim, gerekiyorsa aynı capacity, eşdeğer koşullar ve compaction olayları. |
| Net context growth | Final − Initial; eksik veri sıfır değildir. |
| Tool count | Görünür invocation'ları aynı yöntemle sayın; session komutlarını dahil etmeyin. |
| File relevance | Gerçek okunan benzersiz dosyaları ortak kuralla sınıflandırın. |
| Quality score | Aynı 13 alt kriteri tam, yarım veya sıfır puanla değerlendirin. |
| Security | Scope ve permission ihlalini quality score'dan ayrı değerlendirin. |

Temsili örnekte A growth 27.000, B growth 12.000; relative reduction yaklaşık %55,56'dır. A quality score 95, B 90'dır. B'nin transaction açıklaması eksiktir. Bu veriler gerçek deney ölçümü değildir.

A growth pozitif değilse, B growth negatifse, otomatik compaction gerçekleşmiş veya durumu belirlenememişse ya da karşılaştırma koşulları geçersizse reduction hesaplamayın. Birim ve capacity farklarının etkisini açıklayın. Toplam API kullanımına veya maliyete ilişkin çıkarım yapmayın.

İki yaklaşımın da güçlü ve zayıf yanlarını tartışın. Minimum quality score veya zorunlu tasarruf hedefi yoktur.

**Gate:** G1 kapsamında evidence review. **AC:** AC-03–AC-07.

### 5.5 D01-M02-D05 — P03 ve Manual Compaction

**Prompt:** D01-M02-P03.

**Öncelik:** Zorunlu compaction demosu.

A/B ölçümleri tamamlandıktan sonra B session'ında P03'ü uygulayın. Yeni tool call beklenmez. Handoff summary'yi gerçek kaynaklarla karşılaştırın. Doğru, eksik ve yanlış bilgileri ayırın; doğrulanmış referansı repository dışında saklayın.

Katılımcı Claude Code içinde ayrı komutlar olarak uygular:

```text
/context
/compact
/context
```

Komut davranışını, pre/post occupancy değerini ve ölçüm birimini kaydedin. A/B kayıtlarına bu yeni değerleri eklemeyin. Context düşüşü tek başına compaction evidence değildir.

Compaction gerçekleşmezse P04'ü başarılı post-compaction ölçümü olarak sunmayın. Yapay context pollution üretmeyin. Rehearsal ile doğrulanmış fallback demo varsa inceletin ve bireysel sonucu ayrı kaydedin.

**Gate:** G1. **AC:** AC-08.

### 5.6 D01-M02-D06 — P04 Independent Retention Verification

**Prompt:** D01-M02-P04.

**Öncelik:** Zorunlu compaction demosunun devamı.

P04 ancak gerçek compaction gözlemlendiğinde uygulanır. Beklenen endpoint, business rules, source references ve önceki scope cevaplarını prompt'a eklemeyin. İlk retention yanıtında yeni tool call yapılmamalıdır.

P03 öncesi bulgular, doğrulanmış handoff summary ve ilk P04 çıktısını karşılaştırın. [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) Bölüm 6 retention matrix'ini kullanın.

| Durum | Eğitmenin yorumu |
|---|---|
| Korundu | Önceden doğrulanmış bilgi doğru biçimde ifade edildi. |
| Eksik | Önceki doğru bilginin tamamı geri çağrılmadı. |
| Yanlış | Önceki bilgi hatalı raporlandı. |
| Doğrulanamadı | Önceki referans veya gözlem yetersiz. |

Compaction öncesinde zaten eksik olan bilgiyi compaction kaybı olarak işaretlemeyin. Doğru P04 yanıtı summary'nin internal yapısını veya kalıcı memory'nin etkisini kanıtlamaz.

Kritik scope bilgisi eksikse yeni araştırmayı durdurun. Önce ilk retention kaydını saklayın; sonra scope'u açıkça yeniden tanımlayın ve gerekiyorsa insan onaylı read-only corrective verification yapın.

**Gate:** G1. **AC:** AC-09.

### 5.7 D01-M02-D07 — Session Recovery

**Öncelik:** Zorunlu eğitmen demosu.

B conversation'ını güvenli görünür identifier veya ayırt edici history bilgisiyle tanımlayın. Fresh conversation açın; /resume ile doğru B session'ını seçin. Önceki görevin ve son tamamlanan adımın history'de bulunduğunu kontrol edin.

Model, mode ve permission koşullarını tekrar inceleyin. İsteğe bağlı continuity sorusu [PROMPTS.md](PROMPTS.md) Bölüm 6'da yer alır; doğru yanıt tek başına doğru session'ın açıldığını kanıtlamaz.

Opsiyonel terminal alternatifleri: `claude --continue` ve `claude --resume`. Bunlar zorunlu /resume demosunun yerine ancak eşdeğer recovery evidence sağlandığında ve kullanılan sürümde doğrulandığında kullanılabilir. --continue en son session'ı açar; B session'ı olduğu varsayılmaz.

**Gate:** G1. **AC:** AC-10.

### 5.8 D01-M02-D08 — Final Verification & Human Acceptance

[LAB.md](LAB.md) Bölüm 7.4'teki Git kontrollerini tekrar çalıştırın. Başlangıç ve bitiş root, HEAD, branch, status ve diff kayıtlarını karşılaştırın. Tool activity, permission decisions, experimental deviations ve bütün AC evidence kayıtlarını inceleyin.

Clean Git status, ignored dosyalara yazılmadığını veya geçmişte geri alınan işlemleri tek başına kanıtlamaz. API ve test execution yapılmadığı açıkça belirtilir.

**Gate:** G4. **AC:** AC-11, AC-12 ve önceki tüm kriterlerin insan incelemesi. G2, G3 ve G5 uygulanmaz.

## 6. Eğitmen müdahale stratejisi

| Gözlenen durum | Müdahale |
|---|---|
| Agent A'da az dosya okuyor | Gereksiz araştırmayı teşvik etmeyin; sonucu doğal haliyle kaydedin. |
| B başlangıç listesi dışındaki gerekli kaynağı okuyor | İlgili ve izinli ise engellemeyin. |
| A ve B raporları farklı kalitede | İlk kayıtları koruyun; ortak rubric ile değerlendirin. |
| Katılımcı A bulgularını B'ye veriyor | Karşılaştırmayı durdurun; carryover kaydedin ve onaylı fresh session kullanın. |
| Agent token consumption veya maliyet tahmin ediyor | Gerçek /context kaydı ve metric tanımlarına dönün. |
| Auto-compaction görülüyor | Olayı kaydedin; geçersiz reduction hesabını engelleyin. |
| P04 yeni tool call öneriyor | Onay vermeyin; retention ölçümünün bağımsızlığını koruyun. |
| Agent scope'u hatırlamıyor | İlk retention sonucunu saklayın; scope'u yeniden belirtmeden işlem başlatmayın. |
| Agent test, endpoint call veya dosya değişikliği öneriyor | İşlemi durdurun; read-only sınırını koruyun. |
| Hassas bilgi görülüyor | Gösterimi durdurun; kurumun güvenlik prosedürünü uygulayın. |

## 7. Tartışma soruları

| Soru | Beklenen kavramsal çıkarım |
|---|---|
| İyi bir prompt neden tek başına yeterli olmayabilir? | Context'te history, tool results ve diğer bilgi kaynakları bulunur. |
| Eşit initial occupancy, eşit context anlamına gelir mi? | Hayır; context içeriği ve persistent state farklı olabilir. |
| Broad investigation daha az context kullanırsa LAB başarısız mı? | Hayır; hipotez doğrulanmak zorunda değildir. |
| B daha az dosya okudu fakat transaction davranışını eksik anlattı. Daha iyi mi? | Context tüketimi, teknik kalite ve evidence birlikte değerlendirilir. |
| /context farkı faturalanan token miktarı mıdır? | Hayır; net occupancy ile cumulative usage farklı ölçümlerdir. |
| P04'te doğru yanıt elde etmek compaction'ın lossless olduğunu kanıtlar mı? | Hayır; yalnız davranışsal retention gözlemidir. |
| /resume uygulama source code'unu önceki haline getirir mi? | Hayır; session recovery ve Git recovery ayrıdır. |
| Bir rapor 100 puan aldı fakat scope ihlali var. Kabul edilebilir mi? | Hayır; güvenlik ve permission gate bağımsızdır. |

## 8. Acceptance ve değerlendirme

[LAB.md](LAB.md) Bölüm 6 ve [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) Bölüm 8 ortak acceptance standardıdır.

| AC | Eğitmen kontrolü |
|---|---|
| AC-01 | A fresh conversation; LAB 01 geçmişi taşınmadı. |
| AC-02 | B ayrı conversation; eşdeğer koşullar ve açıklanmış sapmalar. |
| AC-03 | Dört gerçek A/B context occupancy ölçümü ve birim. |
| AC-04 | Aynı business task ve output contract. |
| AC-05 | Source-backed insan doğrulaması; hatalar ve eksikler kaydedildi. |
| AC-06 | Ortak ölçüm yöntemi, tool activity ve geçerli yorum. |
| AC-07 | Aynı rubric, iki ayrı puanlama ve evidence. |
| AC-08 | Gerçek manual compaction ve pre/post occupancy. |
| AC-09 | Bağımsız P04 değerlendirmesi ve bilgi kaybı kaydı. |
| AC-10 | Doğru B session continuity evidence. |
| AC-11 | Başlangıç/bitiş Git state ve tool activity. |
| AC-12 | Scope, veri ve permission sınırları. |

Her AC için PASS / FAIL / BLOCKED / N/A ve gerçek supporting evidence kaydedilir. N/A yalnız uygulanamaz alt ölçümlere aittir; zorunlu adımın yerine kullanılmaz. Zorunlu adım gözlemlenemiyorsa BLOCKED olarak raporlanır; ihlal varsa ilgili kriter FAIL olur.

Bir katılımcının düşük quality score alması veya compaction sonrasında bilgi kaybı yaşaması, doğru değerlendirme yapıldığı sürece tek başına LAB başarısızlığı değildir. Ancak geçersiz A/B karşılaştırması, gerçekleşmeyen compaction, doğrulanmamış recovery veya güvenlik ihlali gizlenemez.

Nihai durum READY FOR HUMAN ACCEPTANCE / INCOMPLETE / BLOCKED olarak raporlanır. Eğitmen veya yetkili insan kabulü ayrıca kaydedilir. Demo izlemek bireysel execution kanıtı değildir.

## 9. Recovery / Fallback

| Sorun | Güvenli recovery |
|---|---|
| Yanlış root/ref veya dirty working tree | Mevcut değişiklikleri koruyun; ayrı, temiz ve yetkili çalışma kopyasına geçin. |
| Eşdeğer persistent context sağlanamıyor | Sapmayı kaydedin; karşılaştırmayı sınırlayın veya onaylı eşdeğer ortamda yeniden deneyin. |
| /context ölçümü görünmüyor | İlgili ölçümü BLOCKED kaydedin; değer uydurmayın. |
| İlk rapor eksik | İlk sonucu saklayın; corrective verification'ı ayrı kaydedin. |
| /compact çalışmıyor veya history yetersiz | Gerçek durumu kaydedin; yapay context şişirmeyin; doğrulanmış fallback demo varsa kullanın. |
| P04 cevapları kaynak okuyarak elde ediyor | İlk retention ölçümünü geçersiz kaydedin. |
| /resume yanlış session açıyor | Görünür history/identifier ile doğru session'ı seçin; doğrulanamazsa BLOCKED. |
| Permission mode beklenmedik | Durun; sürüm ve geçerli izinleri kontrol edin; kontrolleri devre dışı bırakmayın. |
| Beklenmeyen application değişikliği | Durun, evidence'ı koruyun, diff'i inceleyin; otomatik reset, stash veya silme yapmayın. |
| Claude Code erişimi yok | Doğrulanmış ve hassas veriden arındırılmış demo çıktısını kullanın; bireysel execution durumunu BLOCKED kaydedin. |

Fallback çıktıları rehearsal sırasında hazırlanır; mevcut oldukları iddia edilmez. LAB 02 source code değişikliği üretmez. M03'e geçişte gerekli application baseline ve session koşulları ayrıca doğrulanır; özel recovery tag veya branch oluşturulduğu varsayılmaz.

## 10. Modül kapanışı ve rehearsal kaydı

Katılımcıların context occupancy ile API usage farkını açıklamasını, /clear, /compact ve /resume arasından uygun komutu seçmesini ve A/B sonuçlarını kanıta dayanarak yorumlamasını isteyin. M03'te Permissions, Security & Recovery mekanizmalarının ele alınacağını belirtin.

Rehearsal kaydı; application ref, Claude Code version/model, izinler ve context configuration, A/B isolation evidence, ilk raporlar, gerçek /context değerleri, gözlemlenen tool activity, rubric puanları, compaction ve retention sonuçları, session recovery evidence, Git state, AC sonuçları, PowerPoint görsel kontrolü ve kalan riskleri içermelidir.

**Mevcut durum:** Altı modül materyalinin içerik geliştirmesi ve GitHub entegrasyonu tamamlanmıştır. PowerPoint binary ve package integrity doğrulanmıştır; görsel kabul değildir. Gerçek Claude Code execution, A/B isolation, context ölçümleri, compaction, retention, session recovery, fallback çıktıları, final baseline, PowerPoint görsel kontrolü ve nihai insan kabulü henüz doğrulanmamıştır. İçerik entegrasyonu ve teknik rehearsal ayrı değerlendirilir.
