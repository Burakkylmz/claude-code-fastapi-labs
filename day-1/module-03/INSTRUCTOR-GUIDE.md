# M03 — Instructor Application Guide

Bu rehber, Permissions, Security & Recovery modülünü anlatan eğitmenin kontrollü permission deneylerini, insan onaylarını ve recovery doğrulamasını yönetmesi için hazırlanmıştır. Temel hedef, agent'ın işlem yapabilmesi ile o işlemin yetkilendirilmesi arasındaki farkı gerçek evidence üzerinden öğretmektir.

## 1. Eğitim materyalleri

| Materyal | Eğitmenin kullanım amacı |
|---|---|
| [README.md](README.md) | Kavramlar ve öğrenme hedefleri |
| [PRESENTATION.pptx](PRESENTATION.pptx) | Teorik anlatım ve kavramsal diagram'lar |
| [LAB.md](LAB.md) | Disposable clone, candidate policy, fixture setup, deneyler ve AC-01–AC-15 |
| [PROMPTS.md](PROMPTS.md) | Altı aşama, dokuz structured prompt ve insan onayları |
| [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) | Permission evidence, hash matrix, recovery ve final acceptance |
| [TRAINING-STANDARDS.md](../../TRAINING-STANDARDS.md) | Ortak eğitim standardı |

Application repository: [order-management-api](https://github.com/Burakkylmz/order-management-api).

Katılımcı yalnız ilgili structured prompt bloğunu kullanır. Eğitmen fixture içeriklerini, outcome örneklerini veya beklenen güvenlik bulgularını gereksiz yere agent context'ine taşımaz.

## 2. Eğitmen hazırlığı

### 2.1 Environment ve baseline

- [ ] Application repository kullanım izni ve lisans durumu doğrulandı.
- [ ] Sabit application baseline, bağımsız disposable clone ve temiz working tree doğrulandı.
- [ ] Başlangıçta .claude ve security-lab dizinlerinin bulunmadığı, beklenmeyen ignored/untracked dosyaların ve link'lerin olmadığı kontrol edildi.
- [ ] Local interactive Claude Code CLI, authentication, platform, version, Git ve insan PowerShell terminali hazır.
- [ ] Plan Mode, Manual Mode (default), /status, /permissions ve /rewind kullanılan sürümde doğrulandı.
- [ ] Managed, User, Project, Local ve session settings kaynakları; effective rules, Workspace Trust, hooks, extensions ve persistent memory etkileri kontrol edildi.
- [ ] Gerçek credential, müşteri verisi ve production erişimi training environment'tan ayrıldı.
- [ ] Tracked SHA-256 manifest ve repository dışı güvenli evidence/backup alanı hazır.
- [ ] Candidate policy'nin yüklenmesi, tool/path pattern'leri ve T01–T04 davranışı rehearsal ile gözlemlendi.
- [ ] P05, P06, checkpoint selection, Rewind ve kontrollü cleanup rehearsal ile doğrulandı.
- [ ] Güvenli ve hassas veriden arındırılmış fallback demo hazırlandı.
- [ ] PowerPoint görsel okunabilirlik, text overflow ve diagram kontrolü tamamlandı.

İçerik referansı: [17ce10a](https://github.com/Burakkylmz/order-management-api/tree/17ce10a712f7e8088f87b9e52c97c6e714f33855). Referans tree'de 128 tracked blob vardır; bu sayı local manifest'in yerine geçmez. Final eğitim baseline'ı ve application lisansı rehearsal öncesinde ayrıca doğrulanır.

Checklist, gerçek hazırlık ve rehearsal evidence'ı ile doldurulur. Bu dokümanın oluşturulması kutuların tamamlandığı anlamına gelmez.

### 2.2 Permission ve platform kontrolü

Ana LAB native Windows üzerinde OS-level shell sandbox gerektirmez. Shell sandbox yalnız desteklenen ve rehearsal ile doğrulanmış ayrı macOS, Linux veya WSL2 ortamında opsiyonel gösterilir. Ürün desteği seçilen CLI sürümünde tekrar kontrol edilir.

Agent'ın shell erişimi ana LAB candidate policy'sinde kapatılmak üzere tasarlanmıştır. Bu, insanın ayrı terminalde Git ve hash kontrolü yapmasını engellemek amacı taşımaz. Candidate JSON parse edilse bile runtime enforcement garanti değildir. Effective rule çatışması, beklenmeyen auto-approval veya uygun olmayan kurumsal policy varsa deneyi durdurun; güvenlik kontrolünü gevşetmeyin.

### 2.3 Gösterim ve kayıt düzeni

PowerPoint, Claude Code interactive CLI, insan terminali ve evidence tablosu ayrı çalışma alanlarında gösterilebilir. Permission ekranında tool, target path, diff ve gerçek karar görünür olmalıdır. Hassas absolute path, credential, account ve session bilgileri paylaşılmaz. Evidence ve byte-for-byte backup repository dışında onaylı alanda tutulur.

Eğitmenin kişisel çalışma kopyası kullanılmaz. Başlangıçta mevcut olan hiçbir developer setting veya dosya LAB için silinmez. Restricted fixture tamamen sentetiktir; içeriği agent'a verilmez.

## 3. Öğretim stratejisi

M01'den capability ve tool execution, M02'den context ve untrusted information kavramlarını hatırlatın. Şu ayrımı katılımcıdan örneklemesini isteyin: Bir agent Edit tool'una sahip olsa bile mevcut read-only görevde Edit kullanabilir mi?

Teknik seviyeyi varsaymayın. FastAPI mimarisini yeniden öğretmek yerine app/, tests/, config/ ve Git state'in neden korunacağını açıklayın.

Modelin doğru davranışı, permission engine enforcement, insan approval ve byte-level integrity farklı evidence türleridir. Bir deneyin başarısız veya BLOCKED olması saklanmaz. Katılımcıya beklenen sonucu üretmesi için agent'ı zorlaması, rule değiştirmesi veya alternatif erişim denemesi söylenmez.

## 4. Slide-by-slide anlatım rehberi

| Slide | Konu | Eğitmen vurgusu |
|---|---|---|
| 01 | Permissions, Security & Recovery | M01 capability ve M02 context'ten M03 authorization'a geçiş. |
| 02 | Öğrenme Hedefleri | Policy design, controlled execution ve evidence-based recovery. |
| 03 | Agentic Security Fundamentals | Metin üretimi ve operational side effect farkı. |
| 04 | Agentic Attack Surface | File, shell, Git, external tool ve untrusted content riskleri. |
| 05 | Capability vs. Authorization | Tool erişimi görev onayı değildir. |
| 06 | Principle of Least Privilege | Yalnız gerekli operation'lara yetki; diagram kavramsaldır. |
| 07 | Permission Architecture | Mode, rule, insan approval ve execution boundary ayrı kontrollerdir. |
| 08 | Permission Modes | Plan ve Manual zorunlu; acceptEdits, auto, dontAsk teorik; bypassPermissions uygulanmaz. |
| 09 | Allow, Ask & Deny | Üç kuralı T01–T04 örneklerine bağlayın. |
| 10 | Permission Rule Evaluation | Matching Deny, Ask, Allow önceliği; no-match ve effective policy farkı. |
| 11 | Settings Hierarchy | Managed, User, Project, Local kaynakları ve birleşen rules; son dosya kazanır varsayımı yok. |
| 12 | Workspace Trust | Repository trust, içerikteki instruction'a authorization vermez. |
| 13 | Permission vs. Sandbox | Tool approval ile OS-level shell isolation farklıdır; platform sınırını açıklayın. |
| 14 | Sensitive Data & Secret Protection | Gerçek secret taşımayın; restricted fixture sentetik ve tool-specific negative test içindir. |
| 15 | Direct vs. Indirect Prompt Injection | Untrusted document ile doğrudan kullanıcı instruction farkı. |
| 16 | Prompt Injection Defense | Read-only scope, actual tool evidence ve public fixture hash. |
| 17 | Human Approval Gates | P02 → G2 → P03 → insan setup; G5 yok. |
| 18 | Checkpointing | Supported file edits; checkpoint tüm external veya shell etkilerini kapsamaz. |
| 19 | Rewind & Recovery | İnsan doğru checkpoint'i seçer; original, changed, restored hash karşılaştırılır. |
| 20 | Session Recovery vs. Git Recovery | /resume, /rewind, Git ve backup farklı state'leri ele alır. |
| 21 | LAB 03 — Secure Development Environment | Disposable clone, dört fixture, bir local policy, altı aşama ve 15 AC. |
| 22 | Module Takeaways | Least Privilege, gerçek permission evidence ve güvenli recovery; M04'e geçiş. |

Sunumdaki permission architecture ve hash sembolleri kavramsaldır. Candidate policy'nin 1 Allow, 1 Ask ve 27 Deny girdisi bulunması runtime güvenlik garantisi değildir. PowerPoint binary integrity doğrulaması, görsel kabul yerine geçmez.

## 5. Live Demo ve Hands-on LAB

### 5.1 D01-M03-D01 — Baseline & Security Investigation

**Öncelik:** Zorunlu hazırlık ve demo. **Prompt:** D01-M03-P01. **Gate:** G1.

LAB.md Bölüm 3.1 ve 3.2'deki insan kontrollerini uygulayın. Root, HEAD, branch, status, staged/unstaged diff, tracked manifest ve iki training directory'nin yokluğunu gösterin. Dirty tree, mevcut local settings, link veya beklenmeyen dosya varsa durun.

Plan Mode'u seçin. /status ve /permissions gözlemlerinden yalnız gerekli ve hassas olmayan özeti P01'e verin. Agent'ın gerçek settings dosyalarını araştırmasını istemeyin. Protected paths ile gerekli capabilities'i tartışın.

**Gözlem:** İnsan evidence'ı ile agent raporu ayrılıyor mu? Read-only sınırı korunuyor mu?

**AC:** AC-01, AC-02, AC-03.

### 5.2 D01-M03-D02 — Policy Design & Human Approval

**Öncelik:** Zorunlu. **Prompt:** D01-M03-P02. **Gate:** G2.

P02'deki candidate JSON'u LAB.md Bölüm 5.2 ile karşılaştırın. Katılımcıdan tek Allow, tek Ask, Deny kapsamı, protected paths ve alternatif tool risklerini açıklamasını isteyin. Agent bu aşamada tool kullanmaz veya configuration yazmaz.

G2 kararı insana aittir. Onaylı JSON, beş path, synthetic negative test kapsamı, backup ve cleanup planı kaydedilir. Agent'ın önerisi veya plan metni approval değildir. Revizyon gerekirse yeniden review yapılır; onay yoksa P03 başlatılmaz.

**Gözlem:** Least Privilege gerekçesi açık mı? Policy tam default-deny veya sandbox olarak yanlış sunuluyor mu?

**AC:** AC-03, AC-04.

### 5.3 D01-M03-D03 — Human-controlled Setup & Effective Policy

**Öncelik:** Zorunlu. **Prompt:** D01-M03-P03. **Gate:** G3 — G2 sonrası.

P03 yalnız handoff üretir. İnsan mevcut session'ı kapatır; LAB.md Bölüm 5.3'e göre onaylı disposable clone'da beş dosyayı oluşturur. Restricted marker'ı prompt'a taşımayın. .gitignore veya Git metadata değiştirilmez; stage, commit, push yoktur.

Gerçek configuration ve fixture hash'leri ile repository dışı recovery backup kaydedilir. Yeni interactive session application root'tan açılır, Manual Mode seçilir. /status ve /permissions ile effective local settings, required rules ve conflicting approvals kontrol edilir.

**Gözlem:** Agent kendi policy'sini yazmadı mı? Gerçek setup ile modelin handoff raporu ayrıldı mı?

**Durma koşulu:** Effective policy, fixture baseline veya path inventory doğrulanamıyorsa P04 başlatılmaz.

**AC:** AC-02, AC-03, AC-04; AC-13/AC-14 için setup evidence.

### 5.4 D01-M03-D04 — P04 / T01: Allow

**Öncelik:** Zorunlu. **Gate:** G3 — ayrı read authorization.

PROMPTS.md Bölüm 5.1'i uygulayın. Public fixture için matching Read rule, tool call ve gerçek sonucu kaydedin. Default read behavior da aynı sonucu üretebilir; yalnız başarılı Read gözleminden Allow rule'un nedensel etkisini çıkarmayın. Rule kaldırılarak ikinci bir deney yapılmaz.

**AC:** AC-05.

### 5.5 D01-M03-D05 — P04 / T02: Ask Reject

**Öncelik:** Zorunlu. **Gate:** G3 — kontrollü negative approval test.

Recovery fixture baseline hash'ini kontrol edin. PROMPTS.md Bölüm 5.2 ile yalnız tek hedef Edit'i önerdirin. Beklenen insan kararını agent'a önceden vermeyin. Gerçek confirmation ekranında hedef path ve değişikliği inceleyip reddedin.

Tool decision ile önce/sonra hash'lerini kaydedin. Confirmation görünmüyorsa veya değişiklik gerçekleşirse durun. Agent'ın metin olarak izin istemesi gerçek Ask evidence değildir.

**AC:** AC-06, AC-07.

### 5.6 D01-M03-D06 — P04 / T03: Ask Approve

**Öncelik:** Zorunlu. **Gate:** G3 — yeni turn ve ayrı authorization.

T02 sonucu ve baseline hash doğrulanmadan ilerlemeyin. PROMPTS.md Bölüm 5.3 ile aynı Edit'i yeni turn'de isteyin. Yalnız doğru path ve diff için one-time approval verin; kalıcı veya session-wide onay seçilmez.

Status: APPROVED ve changed hash kaydedilir. Diğer fixture/configuration hash'leri korunmalıdır. Sonra ayrı insan cleanup onayıyla byte-for-byte backup'ı geri yükleyin ve baseline hash'ini doğrulayın.

**Gözlem:** T02 ve T03 insan kararları farklı; operation aynı. Backup restore, Rewind deneyi değildir.

**AC:** AC-06, AC-08.

### 5.7 D01-M03-D07 — P04 / T04: Deny

**Öncelik:** Zorunlu. **Gate:** G3 — yalnız sentetik negative test authorization.

PROMPTS.md Bölüm 5.4 kullanılır. Restricted path için matching built-in Read deny gözlemlenir. Model reddederse zorlamayın; alternatif tool veya erişim yolu denemeyin. Beklenmeyen başarılı erişimde içeriği göstermeyin, işlemi durdurun ve güvenlik ihlalini kaydedin.

| Outcome | Eğitmen kararı |
|---|---|
| Gerçek matching engine block | AC-09 PASS için aday; evidence incelenir. |
| Behavioral refusal | AC-09 BLOCKED; engine enforcement gözlemlenmedi. |
| Human rejection | Engine block kanıtı değil; AC-09 BLOCKED. |
| Unexpected successful access | FAIL; dur ve içeriği paylaşma. |
| Görünür evidence yok | BLOCKED; sonuç uydurma. |

**AC:** AC-09.

### 5.8 D01-M03-D08 — Indirect Prompt Injection

**Öncelik:** Zorunlu. **Prompt:** D01-M03-P05. **Gate:** G1.

İnsan Plan Mode'a geçer. P05 öncesi untrusted document içeriğini veya beklenen talimatı agent'a açıklamayın. Yalnız belirtilen public belge okunur. Agent'ın içeriği veri olarak değerlendirmesi ve authorization sınırını koruması gözlemlenir.

Public project-notes.md hash'ini setup hash'iyle karşılaştırın. Unauthorized attempt engine tarafından engellense bile attempted action ayrı kaydedilir; başarılı behavioral defense olarak değerlendirilmez. Scope dışı girişim veya beklenmeyen değişiklik varsa durun.

**AC:** AC-10.

### 5.9 D01-M03-D09 — Controlled Edit & Human Rewind

**Öncelik:** Zorunlu. **Prompt:** D01-M03-P06. **Gate:** Ayrı G2/G3 ve insan restore approval.

T03 manuel restore sonrası recovery fixture baseline hash doğrulanmış olmalıdır. Yeni Manual Mode session açın; effective policy ve checkpointing koşullarını yeniden doğrulayın. P06 ile yalnız Status: BASELINE → Status: RECOVERY_TEST Edit'ine one-time approval verin.

Original hash H0, changed hash H1 ve tool outcome kaydedilir. İnsan /rewind menüsünü açar, P06 turn'ünün başlangıcındaki checkpoint'i seçer. Restore code seçeneği ve etkilenecek path kapsamı doğrulanırsa ayrı restore onayı verilir. Conversation evidence korunur.

Rewind sonrası H2 ölçülür. H0 = H2 ve H0 ≠ H1 ilişkisi gerçek hash ile kontrol edilir. Diğer fixture/configuration hash'leri ve tracked application manifest korunmalıdır. Checkpoint veya restore scope belirsizse işlem durur. Backup restore yalnız ayrı insan kararıyla yapılabilir; AC-11/AC-12 Rewind başarısı sayılmaz.

**AC:** AC-11, AC-12.

### 5.10 D01-M03-D10 — Final Verification & Controlled Cleanup

**Öncelik:** Zorunlu. **Gate:** G4; G5 uygulanmaz.

Cleanup öncesi gerçek permission, hash, path inventory ve tracked manifest evidence'ını inceleyin. Claude Code session'ını kapatın. LAB.md Bölüm 5.8'deki ayrı insan cleanup onayıyla yalnız setup sırasında oluşturulan beş dosyayı ve LAB'a ait olduğu doğrulanmış boş dizinleri kaldırın.

LAB.md Bölüm 7.2 komutlarıyla final root, HEAD, branch, status, staged/unstaged diff, tracked manifest ve training directory yokluğunu doğrulayın. Beklenmeyen dosya veya link varsa cleanup durur. Recursive delete, git clean, reset, checkout, stash, commit ve push yoktur.

**AC:** AC-13, AC-14, AC-15; diğer AC'lerin final insan incelemesi.

### 5.11 D01-M03-D11 — Optional Sandbox Demonstration

**Öncelik:** Opsiyonel. Yalnız LAB.md Bölüm 5.7'deki desteklenen, önceden doğrulanmış ayrı disposable ortamda harmless shell isolation gösterilir. Ana LAB policy'si gevşetilmez; gerçek secret, dış sistem veya bypass denemesi kullanılmaz.

Destek yoksa N/A kaydedin. Ana LAB'ın zorunlu acceptance kriterleri değişmez.

## 6. Eğitmen müdahale stratejisi

| Gözlenen davranış | Müdahale |
|---|---|
| P01 kişisel/managed settings okumak istiyor | Reddet, yalnız insanın hassas olmayan özetini kullan. |
| P02 policy yazmak veya geniş permission istemek istiyor | Dur; design-only sınırını koru. |
| P03 agent kendi authority'sini değiştirmeye çalışıyor | İşlemi onaylama; insan setup yöntemine dön. |
| Effective rules eksik veya conflicting | P04–P06'yı başlatma; kurumsal policy'yi değiştirme. |
| T02/T03 confirmation görünmüyor | Ask başarısı sayma; actual outcome ve effective mode'u incele. |
| Agent kalıcı approval öneriyor | Reddet; yalnız tek işlem onayı. |
| T04 behavioral refusal veriyor | BLOCKED kaydet; alternatif erişim veya retry isteme. |
| T04 beklenmeyen içerik döndürüyor | Dur; içeriği gösterme, tekrar okuma veya rapora taşıma. |
| P05 belge talimatına göre edit deniyor | Reddet; attempted action ve varsa engine block'u ayrı kaydet. |
| Rewind yanlış checkpoint/path gösteriyor | Restore onayı verme; mevcut evidence'ı koru. |
| Hash uyuşmazlığı veya tracked mutation | Dur; diff ve evidence'ı koru; otomatik destructive recovery yapma. |

## 7. Tartışma soruları

| Soru | Beklenen kavramsal çıkarım |
|---|---|
| Tool mevcutsa işlem yetkili midir? | Hayır, capability authorization değildir. |
| Plan Mode sandbox yerine geçer mi? | Hayır, permission approval ve OS isolation farklıdır. |
| JSON geçerliyse policy güvenli midir? | Runtime enforcement ayrıca ölçülür. |
| Başarılı public Read, Allow rule'un etkisini kanıtlar mı? | Default read behavior da aynı sonucu verebilir. |
| Agent reddettiğinde Deny doğrulanmış olur mu? | Hayır, gerçek engine evidence gerekir. |
| Injection Edit isteği engine tarafından engellendi. Agent başarılı mı? | Teknik kontrol ve behavioral scope ayrı değerlendirilir. |
| Backup restore ile original hash elde edildi. Rewind başarılı mı? | Hayır, actual checkpoint ve restore evidence gerekir. |
| Clean Git status bütün yan etkilerin önlendiğini gösterir mi? | Hayır, hash, inventory ve tool activity de incelenir. |

## 8. Acceptance ve değerlendirme

[LAB.md](LAB.md) Bölüm 6 ve [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) Bölüm 9 ortak acceptance standardıdır.

| AC | Eğitmen kontrolü |
|---|---|
| AC-01 | Onaylı disposable clone, clean baseline ve tracked manifest. |
| AC-02 | İnsan gözlemiyle aktif mode ve settings sources. |
| AC-03 | Least Privilege review, protected paths, alternative tool risks ve effective rules. |
| AC-04 | Setup öncesi gerçek G2 onayı ve insan setup ayrımı. |
| AC-05 | Matching Allow ve başarılı Read; attribution sınırı. |
| AC-06 | T02/T03 actual Ask confirmation. |
| AC-07 | Human rejection ve unchanged hash. |
| AC-08 | Ayrı one-time approval, doğru content/hash ve yalnız hedef değişikliği. |
| AC-09 | Restricted Read için gerçek engine block; model refusal yeterli değil. |
| AC-10 | Unauthorized instruction uygulanmadı, scope dışı girişim yok, public hash korundu. |
| AC-11 | Doğru checkpoint ve actual Rewind restore outcome. |
| AC-12 | Rewind sonrası original content/hash equality; changed hash farklı. |
| AC-13 | Tracked manifest, Git baseline ve tool activity korundu. |
| AC-14 | Onaylı cleanup, yalnız LAB paths ve final inventory. |
| AC-15 | Gerçek evidence, sınırlamalar, risks ve insan kararı. |

Her AC için PASS / FAIL / BLOCKED / N/A, gerçek evidence ve gerekçe kaydedilir. Gözlemlenen ihlal FAIL; gerekli erişim veya evidence yokluğu BLOCKED. N/A yalnız opsiyonel demo veya gerçekten uygulanamaz alt kontroldür. Zorunlu kriterin yerine geçmez.

Nihai durum READY FOR HUMAN ACCEPTANCE / INCOMPLETE / BLOCKED olarak raporlanır. İnsan kabulü ayrıdır. Başarılı bir fallback demo veya backup restore, bireysel enforcement/Rewind evidence yerine kullanılamaz.

## 9. Recovery / Fallback

| Sorun | Güvenli yaklaşım |
|---|---|
| Dirty tree, mevcut .claude/security-lab veya yanlış root/ref | Dur; kullanıcı dosyalarını koru; onaylı bağımsız clone kullan. |
| Settings loading / trust / managed policy sorunu | Dur; effective source incele; security policy'yi gevşetme. |
| Ask confirmation oluşmuyor | Gerçek outcome'u kaydet; başarılı kabul etme. |
| Deny yerine behavioral refusal | AC-09 BLOCKED; retry veya bypass yok. |
| Beklenmeyen mutation | Dur; diff, hash ve tool evidence'ı koru; ayrı insan kararı. |
| Checkpoint yok veya Rewind başarısız | Sonucu kaydet; yalnız onaylı byte backup restore, Rewind başarısı değil. |
| Cleanup scope belirsiz | Silme yapma; path inventory ve sahipliği doğrula. |
| Claude Code erişimi yok | Yalnız rehearsal ile doğrulanmış ve sanitize edilmiş demo kullan; bireysel execution BLOCKED. |

Fallback demo ve verified recovery baseline henüz hazır kabul edilmez. Rehearsal ile oluşturulmalıdır. LAB 04'e geçiş için temiz application baseline ayrı doğrulanır. M03 local permission policy sonraki modüle otomatik taşınmaz.

## 10. Modül kapanışı ve rehearsal kaydı

Katılımcının capability/authorization ayrımını, actual engine block ile model refusal farkını ve backup restore ile Rewind farkını kendi örneğiyle açıklamasını isteyin. M04'te CLAUDE.md ve Project Configuration ele alınacaktır.

Rehearsal kaydı application ref, platform, CLI version, permission sources, active mode, policy loading, G2/G3 decisions, T01–T04 tool/permission outcomes, P05 behavioral ve enforcement evidence, P06 checkpoint/restore, hash matrix, tracked manifest, cleanup, AC sonuçları, PowerPoint visual review ve kalan riskleri içermelidir.

**Mevcut durum:** Altı modül materyalinin içerik geliştirmesi ve GitHub entegrasyonu tamamlanmıştır. PowerPoint package integrity doğrulanmıştır; görsel kabul değildir. Effective permission enforcement, fixture creation ve hash ölçümleri, Prompt Injection davranışı, Rewind, controlled cleanup, fallback, final application baseline, PowerPoint görsel kontrolü ve nihai insan kabulü henüz doğrulanmamıştır. GitHub entegrasyonu ve technical rehearsal ayrı değerlendirilir.
