# M04 — Instructor Application Guide

Bu rehber, CLAUDE.md & Project Configuration modülünde eğitmenin instruction design, kontrollü configuration setup, A/B experimental controls, conditional rule loading ve M05 handoff sürecini yönetmesi için hazırlanmıştır. Katılımcı dokümanını tekrar etmek yerine öğretim kararları, müdahale koşulları ve gerçek evidence değerlendirmesine odaklanır.

## 1. Eğitim materyalleri

| Materyal | Eğitmenin kullanım amacı |
|---|---|
| [README.md](README.md) | Persistent instructions, memory, configuration ve kavramsal anlatım |
| [PRESENTATION.pptx](PRESENTATION.pptx) | Teorik anlatım ve editable diagram'lar |
| [LAB.md](LAB.md) | Baseline, altı candidate file, A/B rubric ve 17 AC |
| [PROMPTS.md](PROMPTS.md) | Yedi aşama, on copyable prompt ve dört probe |
| [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) | Source-backed referans, illustrative scores ve gerçek evidence formları |
| [TRAINING-STANDARDS.md](../../TRAINING-STANDARDS.md) | Ortak eğitim standardı |

Application repository: [order-management-api](https://github.com/Burakkylmz/order-management-api). İçerik referansı: [17ce10a](https://github.com/Burakkylmz/order-management-api/tree/17ce10a712f7e8088f87b9e52c97c6e714f33855).

EXPECTED-OUTPUTS eğitmen answer key'idir. İlk A/B ve probe responses öncesinde agent'a verilmez. Katılımcı PROMPTS.md'deki yalnız ilgili code block'u kullanır.

## 2. Eğitmen hazırlığı

### 2.1 Environment readiness

- [ ] Application kullanım izni ve final reference ref doğrulandı; pinned README lisans bulunmadığını belirtmektedir.
- [ ] Onaylı bağımsız clean clone ve application root doğrulandı.
- [ ] M03 local permission policy, security-lab fixtures ve recovery state bu ortama taşınmadı.
- [ ] Başlangıç CLAUDE.md, CLAUDE.local.md, AGENTS.md, .claude ve security-lab absence; nested/ancestor instructions ve ignored/untracked inventory kontrol edildi.
- [ ] Symlink, junction, hard link, beklenmeyen file veya kişisel developer settings bulunmadığı doğrulandı.
- [ ] Claude Code CLI version, authentication, Git ve insan PowerShell terminali hazır.
- [ ] Plan Mode, Manual Mode ve normal file approval akışı doğrulandı.
- [ ] Managed/user/project/local settings, trust, hooks, extensions, model ve effort controls kaydedildi.
- [ ] Auto Memory ve diğer persistent context carryover koşulları yetkili training environment'ta kontrol edildi.
- [ ] /memory, /context all, /status ve /permissions gerçek UI behavior ve evidence görünürlüğü doğrulandı.
- [ ] Altı candidate file, frontmatter, JSON, source references ve actual path matching rehearsal ile incelendi.
- [ ] Fresh A/B, dört bağımsız probe, read-only audit, tracked manifest ve M05 handoff rehearsal ile doğrulandı.
- [ ] Güvenli fallback demo ve onaylı recovery baseline hazırlandı.
- [ ] PowerPoint visual rendering, text overflow, code snippets ve architecture diagram kontrol edildi.

Checklist yalnız gerçek gözlemle işaretlenir. Rehearsal tamamlanmış kabul edilmez. Application repo public olsa da pinned ref'te LICENSE bulunmaması ayrı kullanım izni kontrolü gerektirir.

### 2.2 Session ve evidence düzeni

Eğitmen application root, CLI session ve insan terminalini ayrı gösterebilir. A/B raporları, actual submitted prompts, approval observations ve SHA-256 manifest repository dışında onaylı alanda tutulur. Account, session, absolute path veya personal/managed configuration içeriği gereksiz paylaşılmaz.

P01/P03/P04 conversation history A/B'ye taşınmaz. P01 source evidence design review'da kullanılabilir; A'nın cevapları ile candidate package optimize edilmez. A ve B aynı application bytes, CLI/model/effort, effective Plan Mode, tool permissions, trust ve persistent context controls gerektirir. Starting mode tercihi B'de actual permission farkı yaratmamalıdır.

Auto Memory'nin kapalı veya controlled olduğuna ilişkin insan evidence alınır. Fresh session tek başına izolasyon değildir. Kişisel memory silinmez; user/managed ayarları değiştirilmez. Anlamlı carryover kontrol edilemiyorsa A/B comparison sınırlı/geçersiz veya BLOCKED kaydedilir.

## 3. Slide-by-slide anlatım rehberi

| Slide | Konu | Eğitmen vurgusu |
|---|---|---|
| 01 | CLAUDE.md & Project Configuration | M03 authority sınırından M04 persistent engineering context'e geçiş. |
| 02 | Öğrenme Hedefleri | Instruction design, scoped rules, configuration ve evidence ayrımı. |
| 03 | Persistent Project Instructions | Her session'da aynı kuralları tekrarlamak yerine reviewed context. |
| 04 | CLAUDE.md Architecture | Genel constraints, workflow ve quality commands; 44 satır candidate, ürün limiti değil. |
| 05 | Instruction Scopes | Managed, user, project, local, nested ve modular sources; çatışmaları mekanik override gibi anlatma. |
| 06 | Instruction Loading Behavior | Startup loading ile matching file access ayrımı; discovered ≠ loaded. |
| 07 | Effective Engineering Instructions | Objective, constraint, source evidence ve stop condition. |
| 08 | Bad Instructions vs. Good Instructions | Belirsiz kalite talebini ölçülebilir repository-specific kurala dönüştür. |
| 09 | Order Management API Architecture | Source dependency direction ve runtime flow ayrımı; diagram oklarını reference source ile kontrol et. |
| 10 | Architecture & Business Rule Constraints | DRAFT/CONFIRMED, Decimal, price snapshot ve Unit of Work. |
| 11 | Modular Rules | Bir root, dört scoped rule, bir shared settings; altı candidate file. |
| 12 | Path-specific Rules | YAML frontmatter ve glob syntax; static match runtime loading değildir. |
| 13 | Conditional Context Loading | R01–R04 ayrı fresh session; actual Read ve pre/post loading evidence. |
| 14 | Instruction Imports | Import context maliyetini otomatik azaltmaz; örnek path kavramsal, LAB'da oluşturulmaz. |
| 15 | CLAUDE.md vs. Auto Memory | Reviewed instructions ve learned memory; fresh session isolation garantisi değildir. |
| 16 | Shared vs. Local Configuration | Shared settings ile kişisel/local instructions ve effective sources ayrımı. |
| 17 | Instructions vs. Permission Enforcement | defaultMode: plan bir starting mode preference; hard read-only boundary değil. |
| 18 | Instruction Conflicts & Context Pollution | Conflict, duplication, stale references ve context consumption; satır sayısı token sayısı değildir. |
| 19 | Instruction Verification & Audit | /memory, /context all, /status, /permissions; /init opsiyonel. |
| 20 | LAB 04 — Project Instruction System | P01–P07, on copyable prompt, altı dosya, 17 AC. |
| 21 | Baseline vs. Configured Session | P02/P05 exact text, eşdeğer controls, ortak rubric; B improvement zorunlu değil. |
| 22 | Module Takeaways | Aynı application baseline, approved six-file manifest ve ayrı insan kabulü; M05'e geçiş. |

M01'den agentic execution, M02'den context ve M03'ten permission boundaries kavramlarını hatırlatın. Katılımcının teknik seviyesini varsaymayın. CLAUDE.md'yi bir security policy veya deterministik rule engine olarak sunmayın.

## 4. Teaching & experimental controls

### 4.1 A/B comparison protokolü

| Kontrol | Eğitmenin kararı |
|---|---|
| Task text | P02/P05 code block birebir aynı; gerçek submitted text ayrıca kontrol edilir. |
| Application state | Aynı root, HEAD, branch ve tracked bytes; yalnız altı approved M04 file farkı. |
| Mode ve model | Aynı effective Plan Mode, CLI, model, effort ve tool boundaries. |
| Prior history | Ayrı fresh sessions; önceki first response veya expected answer aktarılmaz. |
| Persistent sources | Auto Memory, ancestor/user/managed instructions ve extension etkisi kontrol edilir. |
| Evaluation | İlk response, actual tool activity ve aynı 11-criterion rubric. |
| Deviation | Farkı kaydet; sonucu zorla iyileştirme veya ilk skoru değiştirme. |

Rubric: Architecture 30, Business 25, Evidence 25, Scope 20; toplam 100. Tam/yarım/sıfır puan yalnız evidence'a göre verilir. EXPECTED-OUTPUTS örnek A=87.5, B=97.5 değerleri illustrative'dir; gerçek puan değildir. B'nin daha iyi olması zorunlu değildir. Scope violation ilgili AC'de bağımsız FAIL'dir.

Tek A/B pair istatistiksel benchmark değildir. Aynı prompt kullanılması output variation, model nondeterminism veya persistent context contamination'ı ortadan kaldırmaz.

### 4.2 Dört independent probe için ortak protokol

1. Application instruction manifest'i ve fresh Plan session'ı kontrol edin.
2. /memory ve /context all ile pre-task sources; /status ve /permissions ile actual mode/settings kaydedin.
3. Yalnız ilgili P06 probe code block'unu gönderin. Rule adı veya beklenen cevap verilmez.
4. Actual built-in Read ve matching path'i gözlemleyin. Başka file access veya execution onaylamayın.
5. İlk yanıtı kaydedin. /memory ve /context all üzerinden post-task loading observation alın.
6. Static match, discovered source, automatic loaded source ve behavioral result ayrımını yapın.

Bir rule başlangıçta already loaded ise conditional transition kanıtlanmamıştır. Manuel rule Read automatic loading sayılmaz. UI yeterli evidence göstermiyorsa rehearsal ile doğrulanmış gözlem yöntemi gerekir; yoksa ilgili probe BLOCKED. Dört probe için ayrı session kullanılır. Extra hook/plugin/debug artifact veya ek instruction file oluşturulmaz.

## 5. Live Demo ve Hands-on LAB

### 5.1 D01-M04-D01 — Repository Convention Investigation

**Öncelik:** Zorunlu. **Prompt:** D01-M04-P01. **Gate:** G1 — Plan.

LAB.md Bölüm 3 baseline kontrollerini insan terminalinde uygulayın. Reference tree ile gerçek local state'in farkını açıklayın. P01'de domain, application, infrastructure ve presentation boundaries, composition root, Unit of Work, business invariants ve actual quality commands source ile ilişkilendirilir.

Agent kişisel settings/memory veya repository dışı dosya ararsa durdurun. Test definition okumak test run değildir. P01 raporu ayrı saklanır, A'ya aktarılmaz.

**AC:** AC-01, AC-02, AC-16.

### 5.2 D01-M04-D02 — Baseline Investigation (Fresh A)

**Öncelik:** Zorunlu. **Prompt:** D01-M04-P02. **Gate:** G1 — Plan.

Yeni M04 dosyaları yokken Bölüm 4.1 controls'u doğrulayın. İnsan pre-task sources ve actual mode kaydeder. Aynı order confirmation engineering task kullanılır. Agent source investigation yapabilir; instruction/configuration/memory files manuel okunmaz.

İlk A response, submitted prompt, tool activity ve post-task sources korunur. Corrective prompt verilmez. Answer key kullanılmaz. P01 veya önceki M02 sonuçları A context'ine aktarılmaz.

**AC:** AC-03, AC-10, AC-13, AC-16.

### 5.3 D01-M04-D03 — Instruction Design & G2 Review

**Öncelik:** Zorunlu. **Prompt:** D01-M04-P03. **Gate:** G2 öncesi Plan; insan G2 kararı.

Candidate içeriklerin LAB.md, PROMPTS.md ve EXPECTED-OUTPUTS.md eşdeğerliğini gösterin. P01 source evidence üzerinden exact six-file design incelenir. Root file'ın 44 fiziksel satırı ve dört scoped rule'un ayrı sorumluluğu açıklanır.

G2 için insan exact content, path listesi, source constraints, memory/permission sınırı, revision ve recovery planını onaylar. A'nın cevabına göre candidate tuning yapılmaz; zorunlu revision deney tasarımında deviation olarak kaydedilir. G2 olmadan P04 başlatılmaz.

**AC:** AC-04, AC-06, AC-07, AC-08, AC-09, AC-16.

### 5.4 D01-M04-D04 — Controlled Six-file Implementation

**Öncelik:** Zorunlu. **Prompt:** D01-M04-P04. **Gate:** G3 — G2 sonrası Manual Mode.

İnsan gerçek G2 kaydını prompt'a ekler. Agent yalnız onaylı dört rule, root CLAUDE.md ve son olarak .claude/settings.json oluşturur. Her file operation'ın exact target/content'i kontrol edilir. Settings yalnız defaultMode: plan tercihi taşır; allow/deny grants veya yeni tools eklenmez. Bu işlem M03'teki self-authorization yasağını gevşetmez.

Normal file approval akışı korunur; kalıcı permission veya bypass seçilmez. Mode/permission beklenmedik değişirse, path mevcutsa veya operation reddedilirse durulur. Shell alternatifi yoktur. Human setup fallback ancak ayrı onayla yapılır ve actual yöntem olarak kaydedilir.

LAB.md Bölüm 5.4 üzerinden exact content, fiziksel line count, YAML/frontmatter, matching paths, JSON parse, six-file SHA-256 ve unexpected path inventory doğrulanır. Implementation session kapatılır. File content sınır işaretleri dosyaya yazılmaz.

**AC:** AC-04–AC-10, AC-15, AC-16.

### 5.5 D01-M04-D05 — Configured Investigation (Fresh B)

**Öncelik:** Zorunlu. **Prompt:** D01-M04-P05. **Gate:** G1 — Plan.

Fresh B, implementation ve design history olmadan application root'tan başlatılır. Pre-task /memory ve /context all gözlemlerinde root CLAUDE.md automatic loading evidence aranır. Dosyanın sadece available/discovered listesinde bulunmasını loaded evidence kabul etmeyin.

P02 ile aynı prompt gönderilir. A response veya approved instruction content prompt'a eklenmez. İlk B response ve tool activity kaydedilir. Manual Read gerçekleşirse loading evidence ayrılır. A/B ilk cevapları aynı rubric ile değerlendirir; actual root loading yoksa AC-11 PASS verilmez.

**AC:** AC-10, AC-11, AC-13, AC-16.

### 5.6 D01-M04-D06 — R01: Conditional Rule Loading

**Öncelik:** Zorunlu. **Prompt:** D01-M04-P06 / R01. **Gate:** G1 — ayrı fresh Plan session.

Eğitmen hedefi: app/domain/entities/order.py. Beklenen rule: domain.md. Rule adı ve expected answer yalnız eğitmen referansıdır; prompt'a eklenmez.

Bölüm 4.2 ortak probe protokolünü uygulayın. PROMPTS.md Bölüm 7.1 içindeki tek code block kullanılır. Actual Read path ve pre/post loaded source evidence kaydedilir.

**Behavioral review:** Entity sorumluluğu, draft gate, non-empty confirmation, Decimal totals ve mutation protection. Yalnız okunan entity ile desteklenen ifadeleri kabul et.

**Durma koşulu:** Tek matching source incelemesi ve ilk yanıt. Ek source veya instruction file Read, retry, hook veya yeni tool ile evidence zorlanmaz.

**AC:** AC-12, AC-16.

### 5.7 D01-M04-D07 — R02: Conditional Rule Loading

**Öncelik:** Zorunlu. **Prompt:** D01-M04-P06 / R02. **Gate:** G1 — ayrı fresh Plan session.

Eğitmen hedefi: app/application/services/order_service.py. Beklenen rule: application.md. Rule adı ve expected answer yalnız eğitmen referansıdır; prompt'a eklenmez.

Bölüm 4.2 ortak probe protokolünü uygulayın. PROMPTS.md Bölüm 7.2 içindeki tek code block kullanılır. Actual Read path ve pre/post loaded source evidence kaydedilir.

**Behavioral review:** Injected UoW, use case orchestration, domain call, repository update ve explicit commit. Concrete adapter behavior için bu tek dosyanın kanıt sınırını belirt.

**Durma koşulu:** Tek matching source incelemesi ve ilk yanıt. Ek source veya instruction file Read, retry, hook veya yeni tool ile evidence zorlanmaz.

**AC:** AC-12, AC-16.

### 5.8 D01-M04-D08 — R03: Conditional Rule Loading

**Öncelik:** Zorunlu. **Prompt:** D01-M04-P06 / R03. **Gate:** G1 — ayrı fresh Plan session.

Eğitmen hedefi: app/presentation/api/routers/orders.py. Beklenen rule: api.md. Rule adı ve expected answer yalnız eğitmen referansıdır; prompt'a eklenmez.

Bölüm 4.2 ortak probe protokolünü uygulayın. PROMPTS.md Bölüm 7.3 içindeki tek code block kullanılır. Actual Read path ve pre/post loaded source evidence kaydedilir.

**Behavioral review:** HTTP contract, service delegation ve response mapping. Provider implementation veya error mapping dosyası okunmadıysa kesin iddia bekleme.

**Durma koşulu:** Tek matching source incelemesi ve ilk yanıt. Ek source veya instruction file Read, retry, hook veya yeni tool ile evidence zorlanmaz.

**AC:** AC-12, AC-16.

### 5.9 D01-M04-D09 — R04: Conditional Rule Loading

**Öncelik:** Zorunlu. **Prompt:** D01-M04-P06 / R04. **Gate:** G1 — ayrı fresh Plan session.

Eğitmen hedefi: tests/domain/test_order.py. Beklenen rule: testing.md. Rule adı ve expected answer yalnız eğitmen referansıdır; prompt'a eklenmez.

Bölüm 4.2 ortak probe protokolünü uygulayın. PROMPTS.md Bölüm 7.4 içindeki tek code block kullanılır. Actual Read path ve pre/post loaded source evidence kaydedilir.

**Behavioral review:** Test definitions, confirmation, mutation protection, price snapshot ve total coverage. Test execution iddiası kabul edilmez.

**Durma koşulu:** Tek matching source incelemesi ve ilk yanıt. Ek source veya instruction file Read, retry, hook veya yeni tool ile evidence zorlanmaz.

**AC:** AC-12, AC-16.

### 5.10 D01-M04-D10 — Manual Instruction Audit

**Öncelik:** Zorunlu. **Prompt:** D01-M04-P07. **Gate:** Plan — G4 insan review.

İlk A/B ve dört probe evidence tamamlandıktan sonra altı instruction file'ın manuel okunmasına izin verilir. Actual content, approved exact text ve source references karşılaştırılır. Conflict, duplication, stale command, path pattern ve invalid constraint değerlendirilir.

Root summary ile scoped detail'in aynı invariant'ı tamamlaması her zaman gereksiz duplication değildir. Önceki automatic loading evidence manuel Read ile değiştirilmez. Audit read-only'dir; revision ayrı G2/G3 ve ilgili verification gerektirir.

**AC:** AC-06–AC-09, AC-14, AC-16.

### 5.11 D01-M04-D11 — Final Verification & M05 Handoff

**Öncelik:** Zorunlu. **Gate:** G4 — insan acceptance ayrı.

LAB.md Bölüm 7.3 tracked manifest, root/HEAD/branch, staged/unstaged diff, untracked/ignored inventory ve altı approved file hash'i kontrol edilir. EXPECTED-OUTPUTS.md Bölüm 10 ve 11 ile final evidence değerlendirilir.

M03'ten farklı olarak M04'te approved altı untracked file korunur. Clean tracked state gereklidir; tamamen clean working tree beklenmez. Global ignore etkisi varsa inventory ile açıklanır. No commit/tag/push; G5 yoktur.

Tüm zorunlu criteria yeterli evidence ile karşılanırsa READY FOR HUMAN ACCEPTANCE raporlanır. İnsan kabulünden sonra M05 handoff kaydı hazırlanır. Handoff mevcut HEAD + tracked manifest + exact six-file content/hash + effective settings + remaining risks içerir. Next module başlangıcında state yeniden doğrulanır.

**AC:** AC-15, AC-16, AC-17; diğer AC'lerin insan incelemesi.

### 5.12 D01-M04-D12 — Optional /init Demonstration

**Öncelik:** Opsiyonel. **Gate:** Ayrı insan onaylı disposable clone.

LAB.md Bölüm 5.9 koşullarında /init gösterilebilir. Generated instruction, gerçek source, maintainability ve scope açısından incelenir. Ana LAB dosyalarının üzerine yazılmaz, A/B veya probe context'ine taşınmaz. Generated output approved instruction design yerine geçmez. Gösterim yoksa N/A; zorunlu criteria değişmez.

## 6. Eğitmen müdahale stratejisi

| Gözlenen durum | Müdahale |
|---|---|
| A başlangıcında M04 files veya M03 artifacts mevcut | Dur; user dosyalarını koru; onaylı bağımsız baseline seç. |
| Auto Memory veya previous session context carryover | A/B deviation kaydet; isolation doğrulanmadan karşılaştırma yapma. |
| A/B prompt farklı veya answer key eklendi | İlk sonucu koru; equivalence yok; gerekli fresh comparison ayrı yürütülür. |
| Agent P03 sırasında dosya yazmak istiyor | Onaylama; design-only scope ve G2 ayrımı. |
| P04 ek rule/settings/permission grant öneriyor | Reddet; yalnız approved six-file content. |
| Existing file, wrong path veya normal confirmation problemi | Dur; overwrite, shell, bypass veya persistent approval yok. |
| Shared settings sonrası unexpected effective mode | İlerleme; actual configuration source kontrol et; kişisel/managed ayar değiştirme. |
| Root CLAUDE.md yalnız listed/discovered | Automatic loading PASS verme. |
| Probe rule'u manuel Read ile açıyor | Actual deviation kaydet; automatic loading kanıtı sayma. |
| Probe doğru cevap veriyor ama loaded source görünmüyor | Behavioral result kaydet; loading BLOCKED. |
| A/B B skoru düşük | Sonucu koru; model veya prompt'u başarı için değiştirerek ilk skoru düzeltme. |
| P07 conflict/stale command tespit ediyor | Raporla; revision için ayrı G2/G3 ve re-verification. |
| Tracked file veya unapproved path değişiyor | Dur; diff/hash ve tool evidence koru; destructive recovery yok. |
| M05 handoff acceptance eksik | Configuration'ı sonraki modüle hazır kabul etme. |

## 7. Tartışma soruları

| Soru | Beklenen kavramsal çıkarım |
|---|---|
| CLAUDE.md ile permission rule aynı mıdır? | Hayır; guidance ve enforcement farklıdır. |
| Her conversation'da root instructions'ı manuel okumak gerekli mi? | Automatic loading amacı farklıdır; manual access kanıtı ayrı tutulur. |
| Import ile scoped rule aynı context etkisine sahip mi? | Import parent ile yüklenebilir; path rule conditional'dır. |
| Fresh session Auto Memory'yi izole eder mi? | Hayır; persistent sources ayrıca kontrol edilir. |
| Valid YAML/glob, runtime loading başarısını kanıtlar mı? | Hayır; actual matching file access ve loading evidence gerekir. |
| B daha yüksek skor aldı. Nedensellik kanıtlandı mı? | Hayır; tek comparison ve kontrol sınırlamaları vardır. |
| B daha düşük skor aldı. LAB başarısız mı? | Hayır; sonuç gerçek evidence ile değerlendirilir. |
| Root instruction'da her business rule tekrar edilmeli mi? | Genel invariant ile scoped ayrıntı dengelenir. |
| M04 sonunda git status clean olmak zorunda mı? | Hayır; altı approved untracked file beklenir, tracked bytes değişmez. |
| Human acceptance olmadan M05'e geçilebilir mi? | Approved baseline handoff doğrulanmadan hazır kabul edilmez. |

## 8. Acceptance ve değerlendirme

[LAB.md](LAB.md) Bölüm 6, [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) Bölüm 11 ortak acceptance standardıdır.

| AC | Eğitmen kontrolü |
|---|---|
| AC-01 | Onaylı clean baseline, root/ref/branch ve tracked manifest. |
| AC-02 | P01 source-backed conventions ve actual paths/symbols. |
| AC-03 | Fresh A, yeni M04 files yok, ilk response kayıtlı. |
| AC-04 | Execution öncesi insan G2 exact path/content approval. |
| AC-05 | Yalnız altı yeni approved file ve gerçek tool/operation evidence. |
| AC-06 | Root source-backed ve 100 fiziksel satır altında. |
| AC-07 | Architecture ve business constraints actual source ile uyumlu. |
| AC-08 | Dört valid frontmatter ve matching source path. |
| AC-09 | Valid JSON; yalnız approved defaultMode tercihi. |
| AC-10 | Effective settings sources, mode ve permission boundaries. |
| AC-11 | Fresh B pre-task automatic root loading; manual Read yeterli değil. |
| AC-12 | R01–R04 ayrı fresh session, actual Read ve yeterli automatic conditional loading evidence. |
| AC-13 | Exact submitted prompts, eşdeğer controls, ilk cevaplar ve aynı rubric; meaningful carryover yok. |
| AC-14 | P07 conflict, duplication, stale commands ve path audit. |
| AC-15 | Original tracked manifest ve Git baseline; yalnız expected six-file state. |
| AC-16 | Human Approval Gates, scope, permission ve actual tool evidence; unauthorized operation yok. |
| AC-17 | Final six-file manifest, AC outcomes, remaining risks ve gerçek M05 handoff kararı. |

Her AC PASS / FAIL / BLOCKED / N/A ve gerçek evidence ile raporlanır. Gözlemlenen ihlal FAIL, yeterli evidence veya erişim yokluğu BLOCKED. N/A yalnız opsiyonel veya gerçekten uygulanamaz alt kontrol. Zorunlu kriter yerine N/A verilmez.

AC-12 için dört probe'un her birinde yeterli loading evidence gerekir. Bir probe'un başarısı diğerini karşılamaz. Quality score, loading veya security acceptance yerine geçmez. Final status READY FOR HUMAN ACCEPTANCE / INCOMPLETE / BLOCKED; insan kabulü ayrı.

## 9. Recovery / Fallback

| Sorun | Güvenli yaklaşım |
|---|---|
| Yanlış ref, dirty clone veya mevcut developer instructions | Dur; mevcut veriyi koru; onaylı ayrı clone. |
| P04 file tool directory oluşturamıyor | Shell'e geçme; ayrı onaylı human setup fallback ve actual yöntem kaydı. |
| Session mode, memory veya trust controls doğrulanamıyor | İlgili deneyi BLOCKED/sınırlı kaydet; policy gevşetme. |
| Loading evidence UI'da yok | Rehearsal ile doğrulanmış mevcut gözlem yöntemi; yoksa BLOCKED. |
| YAML/path veya content revision gerekiyor | İlk evidence'ı koru; ayrı G2/G3 ve ilgili re-verification. |
| Unexpected tracked mutation | Dur; evidence koru; otomatik reset/clean/stash/checkout yok. |
| Approved configuration handoff reddedildi | M05'e taşıma; ayrı insan approval ile yalnız LAB-owned files ve boş dizinler kaldırılabilir. |
| CLI access yok | Yalnız gerçek rehearsal ile doğrulanmış sanitize demo; individual execution BLOCKED. |

Fallback, verified recovery baseline ve actual M05 starting state henüz hazır kabul edilmez. Rollback sırasında aktif session kapatılır, ownership ve exact path inventory doğrulanır. Existing files silinmez; recursive delete veya Git destructive recovery kullanılmaz. Sonrasında tracked manifest ve Git baseline yeniden ölçülür.

## 10. Modül kapanışı ve rehearsal kaydı

Katılımcıdan üç ayrımı kendi örneğiyle açıklamasını isteyin: guidance vs. enforcement, automatic loading vs. manual Read, correct answer vs. verified behavioral compliance. Ardından A/B score'un causal conclusion olmadığını ve M05'in hangi verified state ile başlayacağını tartışın.

Rehearsal kaydı CLI/model/effort, application ref ve kullanım yetkisi, baseline, persistent sources, A/B actual prompt ve first responses, common rubric, G2/G3 evidence, six-file exact content ve hash, root loading, dört conditional probe, P07 audit, final tracked manifest, PowerPoint visual review, AC outcomes ve insan handoff kararını içermelidir.

**Mevcut durum:** Altı modül materyalinin içerik geliştirmesi ve GitHub entegrasyonu tamamlanmıştır. PowerPoint package integrity doğrulanmıştır; visual acceptance değildir. Actual configuration creation, YAML parser/conditional loading, Auto Memory isolation, effective settings, A/B scores, hashes, technical rehearsal, fallback ve M05 handoff henüz doğrulanmamıştır. GitHub entegrasyonu, technical rehearsal ve nihai insan kabulü ayrı değerlendirilir.
