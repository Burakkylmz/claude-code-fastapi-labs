# M06 — Instructor Application Guide

Bu rehber, Subagents & Task Delegation modülünde eğitmenin controlled configuration, specialized engineering review, actual delegation evidence ve human acceptance sürecini yönetmesi için hazırlanmıştır. Katılımcı dokümanlarını tekrar etmek yerine teaching decisions, observation points, intervention, evaluation ve recovery koşullarına odaklanır.

## 1. Eğitim materyalleri

| Materyal | Eğitmenin kullanım amacı |
|---|---|
| [README.md](README.md) | Architecture, context isolation, permission ve delegation theory |
| [PRESENTATION.pptx](PRESENTATION.pptx) | 24 editable slide; kavramsal anlatım ve LAB geçişi |
| [LAB.md](LAB.md) | Exact three candidate definitions, seven stages, 22 AC, integrity ve recovery |
| [PROMPTS.md](PROMPTS.md) | Nine copyable blocks; P05-A/B/C independent tasks |
| [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) | Source-backed references, illustrative examples ve blank actual evidence registers |
| [TRAINING-STANDARDS.md](../../TRAINING-STANDARDS.md) | Ortak eğitim standardı |
| [M04 LAB](../../day-1/module-04/LAB.md) | Verified six-file configuration handoff |
| [M05 LAB](../../day-1/module-05/LAB.md) | 13 BR ve committed feature handoff requirements |
| [M05 EXPECTED-OUTPUTS](../../day-1/module-05/EXPECTED-OUTPUTS.md) | Prior verification evidence reference |

Application: [order-management-api](https://github.com/Burakkylmz/order-management-api). Pinned fallback source: [17ce10a712f7e8088f87b9e52c97c6e714f33855](https://github.com/Burakkylmz/order-management-api/tree/17ce10a712f7e8088f87b9e52c97c6e714f33855).

Evidence sınıfları: SOURCE-BACKED REFERENCE, APPROVED SPECIFICATION, ILLUSTRATIVE / SYNTHETIC, ACTUAL EVIDENCE. Eğitmen örnek raporları answer key veya actual run sonucu gibi kullanmaz. Her placeholder actual sanitized record ile doldurulur. Mandatory input eksikse prompt execution BLOCKED.

## 2. Eğitmen hazırlığı

### 2.1 Environment readiness

- [ ] Application usage/modification permission ve approved disposable copy mevcut. Pinned application LICENSE içermez; training license otomatik uygulanmaz.
- [ ] PRIMARY: M05 actual G4 accepted, ayrı G5 authorized local commit, parent/diff, successful prior verification, six-file M04 manifest ve approved inventory.
- [ ] PRIMARY yoksa FALLBACK: pinned ref, ayrı approved copy, verified M04 setup, baseline/rehearsal ve human acceptance. Otomatik checkout/reset yok.
- [ ] Exact application root/ref/branch, clean tracked state, empty staged diff, index, protected files, tracked/M04 hashes ve untracked/ignored inventory kaydedildi.
- [ ] Üç M06 target başlangıçta absent; existing agent name/origin collision yok.
- [ ] Installed Claude Code version, platform, effective model, workspace trust, settings sources, plugin/hook/MCP/Auto Memory, fork ve additional-directory behavior kontrol edildi.
- [ ] Synthetic-only workspace; secret, real customer data, production connection, unexpected link/junction veya sensitive readable path yok.
- [ ] LAB §4.3 candidate launch commands installed version üzerinde doğrulandı. Explore/plan, Manual setup ve new Plan review session ayrımı gerçek evidence ile gösterilebilir.
- [ ] Primary phase-specific tool pool, named agent restriction, reviewer Read/Grep/Glob ve Agent/Task absence runtime evidence ile doğrulandı.
- [ ] Actual discovery, origin/definition parse, named invocation ve completion observation yöntemi rehearsal ile doğrulandı.
- [ ] Human-only PowerShell/Git/hash prosedürleri selected platform/path encoding ile doğrulandı.
- [ ] Exact P03 definitions, post-setup hashes, independent review tasks, synthetic aggregation case ve recovery plan hazır.
- [ ] Actual evidence storage repository dışında; sensitive logs paylaşılmıyor.
- [ ] PowerPoint açılışı, tüm slide rendering, overflow, font legibility ve diagram alignment incelendi.

Checklist actual evidence ile doldurulur. Her iki baseline path de uygun değilse execution BLOCKED; teorik anlatım yapılabilir ancak participant execution PASS değildir. Rehearsal sırasında missing permission veya unsafe capability gerçek ortamda denenmez.

### 2.2 Evidence ve teaching setup

Eğitmen üç ayrı görünümü kullanır: presentation, Claude Code interactive session ve insan-operated read-only terminal/evidence view. Agent shell yetkisi açılmaz. Initial/final manifests insanın aynı saved baseline'ı kullanmasıyla ölçülür. Actual transcript/tool event records ve agent ID/response ayrı tutulur; secret içeren raw logs export edilmez.

Katılımcıların technique seviyesini varsaymayın. Gerektiğinde Order aggregate, Unit of Work, Decimal rounding ve test assertion kavramlarını kısa açıklayın; M06'yı Python/FastAPI implementation kursuna dönüştürmeyin.

## 3. Slide-by-slide anlatım rehberi

Slide titles doğrudan committed PRESENTATION.pptx içindeki native text'den doğrulanmıştır. Bu mapping visual acceptance değildir.

| Slide | Konu | Eğitmen vurgusu | Demo bağlantısı |
|---|---|---|---|
| 01 | Subagents & Task Delegation | M01–M05 controls üzerine delegation eklenir; feature implementation değil review yapılır. | Opening |
| 02 | Öğrenme Hedefleri | Katılımcıya üç reviewer, structured evidence ve human decision hedefini açıklatın. | Opening |
| 03 | M05 → M06: Baseline Handoff | M05 G4/G5 local commit ile documentation closure farkını sorun; fallback ayrı approval. | D02-M06-D01 |
| 04 | Neden Subagent? | Focused context avantajını coordination/token maliyetiyle karşılaştırın; performans ölçümü varsaymayın. | Opening |
| 05 | Primary Agent ve Subagent | Primary orchestration ile worker review ayrımını vurgulayın; insan accountability devam eder. | Opening |
| 06 | Subagent Architecture | Diagram conceptual; actual invocation veya parallel execution kanıtı değildir. | D02-M06-D05–D07 |
| 07 | Context Isolation | Separate context filesystem sandbox değildir. Shared workspace riskini tartışın. | Opening |
| 08 | Context Inheritance ve Sınırlar | Task message içinde ref/path/requirements; previous findings taşınmaz. Runtime context değişebilir. | D02-M06-D02 |
| 09 | Built-in ve Custom Subagents | Explore/Plan isimleri hard read-only garantisi değildir; custom reviewer seçimini gerekçelendirin. | D02-M06-D04 |
| 10 | Configuration Scope | Project/user/session/managed/plugin origin, name collision ve priority ayrı doğrulanır. | D02-M06-D04 |
| 11 | Custom Agent Definition | Kısa YAML örneği ile LAB §5.3 exact definition farkını gösterin; system prompt görev sınırıdır. | D02-M06-D03 |
| 12 | Model Selection | inherit bir preference; actual model alias/override evidence gerekir. | D02-M06-D04 |
| 13 | Tool Restrictions | Setup Write yalnız üç exact path; reviewer Read/Grep/Glob; named delegation ayrı control. | D02-M06-D03–D04 |
| 14 | Permission Inheritance | Plan Mode, MCP deny, hook/memory startup ve parent override risklerini ayırın. | D02-M06-D04 |
| 15 | Task Decomposition | Her reviewer için bağımsız task contract: objective, read scope, requirements, output ve stop. | D02-M06-D02 |
| 16 | Sequential ve Parallel Delegation | Sequential mandatory; previous result COMPLETE olmadan sıradaki yok. Parallel ayrı optional demo. | D02-M06-D05–D07, D10 |
| 17 | Architecture Reviewer | Primary monetary/aggregate/persistence; fallback confirmation state/transaction. Source-backed question. | D02-M06-D05 |
| 18 | Security Reviewer | Strict validation, confirmed guard ve baseline auth limitation; exploit veya DB operation yok. | D02-M06-D06 |
| 19 | Test Reviewer | Test definition, assertion ve actual prior execution evidence farkını sorun. | D02-M06-D07 |
| 20 | Structured Finding Contract | 10 field contract; severity, classification, verification farklı. Zero finding kabul edilebilir. | D02-M06-D05–D08 |
| 21 | Result Aggregation | SYN-A/B/C ile duplicate ve conflict; source evidence majority vote'un önüne geçer. | D02-M06-D08 |
| 22 | Human-in-the-Loop | G2 approval, G3 setup/review, G4 human decision; G5 NOT AUTHORIZED. | D02-M06-D02–D09 |
| 23 | LAB 06 — Specialized Engineering Agents | 7 stage, 9 prompt block, 22 AC; participant sequential workflow'yu başlatmadan önce readiness. | D02-M06-D01–D09 |
| 24 | Definition of Done ve M07 Handoff | 9-file manifest, actual review evidence, human acceptance; M07 handoff ayrı karar. | D02-M06-D09 |

Opening kavramsal anlatımdır, mandatory live invocation yerine geçmez. D10 optional'dır. 24 slide planı korunur; uzun prompt veya actual tool logs sunumda değil ilgili Markdown/evidence view'da gösterilir.

## 4. Teaching & engineering controls

### 4.1 Approval checkpoints

| Checkpoint | Eğitmen kontrolü | İlerleme koşulu |
|---|---|---|
| G1 / P01 | Actual baseline, permission, initial inventory, M04 | Approved scenario ve prerequisites |
| P02 / G2 | Exact three-file content, per-reviewer paths/tasks, effective controls | Explicit human plan approval |
| G3 / P03 | Manual setup, Write exact new paths, one-time approvals | Human post-setup integrity |
| P04 | New Plan session, actual discovery/origin/tool/mode/eligible agent evidence | Human delegation authorization |
| P05-A/B/C | Actual named runs; independent messages; sequential COMPLETE results | Her reviewer evidence ayrı kaydedilir |
| P06 | Source verification, duplicate/conflict, baseline/feature distinction | Complete consolidated review |
| P07 / G4 | Actual AC matrix, final integrity, risk review | Separate human decision |
| G5 | Application Git delivery kapsam dışı | NOT AUTHORIZED |

Tool permission human approval değildir. G4 review acceptance application readiness değildir. G5 ayrı delivery authority bu LAB'da verilmez.

### 4.2 Effective capability observation

| Soru | Beklenen eğitmen kontrolü |
|---|---|
| Primary Explore/Plan | Read/Grep/Glob only; no Agent/Write; effective side effects kontrol |
| Primary Setup | Read/Grep/Glob/Write; yalnız exact three new files; no Edit/Agent |
| Primary Review | Read/Grep/Glob + approved named Agent; no Write/Edit/shell |
| Reviewers | Read/Grep/Glob; no Agent/Task, recursive delegation veya persistent memory |
| CLI flags | LAB §4.3 candidate commands; --tools built-ins ile MCP/startup ayrı |
| Agent names | Project origin ve actual selected definition; bare Agent named restriction garantisi değil |
| Environment | Shared filesystem ve readable secrets riskleri; context isolation sandbox değil |
| Safe probe | Yalnız G2 approved benign read task; forbidden tool execution yok |
| Evidence | Runtime observation method, mode, actual tools/model, invocation ID, result |

Plan Mode'a güvenerek unrestricted tools açmayın. Parent override, automatic mode, plugin/hooks/MCP/Auto Memory veya name collision varsa effective controls tekrar incelenir. Missing runtime observability, AC-08–AC-10 için BLOCKED olabilir. Modelin kendi tool listesi beyanı tek kanıt değildir. Normal model service traffic'i forbidden external tool action ile aynı değildir.

### 4.3 Review quality checkpoints

| Review dimension | Eğitmen observation |
|---|---|
| Architecture | State/monetary invariants, layer boundaries, UoW ve mapping; actual ref ve source lines |
| Security | Input/state/error risks, existing auth limitation; no exploit or mutation |
| Test | Requirement-to-test mapping, actual assertion, prior run ref/identifier; no test execution |
| Independence | Önceki reviewer findings sonraki task message'da yok; absolute independence iddiası yok |
| Report | Ten-field contract, no-finding coverage, COMPLETE/INCOMPLETE/BLOCKED |
| Aggregation | Source-backed verification; duplicate canonical ID, conflict ve attribution |
| Classification | Severity ≠ classification ≠ verification status |
| Evidence boundaries | Specification ≠ source observation ≠ runtime result; synthetic ayrı |

Review finding öneridir; code correction yetkisi vermez. Critical application defect doğrulanırsa application delivery/readiness claim durur, review görevinin evidence quality'si ayrı değerlendirilir.

## 5. Live Demo ve Hands-on LAB

D01–D09 mandatory instructional sequence'tir; D10 optional parallel demonstration. D05/D06/D07, yedi prompt stage'den P05'in üç copyable block'una karşılık gelir. Bunlar yeni LAB stage veya yeni AC değildir. Eğitmen her stage sonunda participant'ın actual evidence kaydını kontrol eder.

### 5.1 D02-M06-D01 — Baseline & M05 Handoff

| Alan | Değer |
|---|---|
| Tür | Mandatory live demo / participant checkpoint |
| Prompt | D02-M06-P01 |
| Slide | 03, 23 |
| AC | AC-01–AC-04 |

**Eğitmen uygulaması:** İnsan LAB §3.3 baseline records ve applicable scenario approval'ı sağlar. Candidate application'ı değiştirmeden root/ref/branch, index, tracked/M04/protected hashes, untracked/ignored inventory, usage permission ve effective environment gösterilir.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı PRIMARY için accepted G4/G5 commit ve prior actual evidence ister; yoksa ayrı approved FALLBACK kontrol eder. Historical 447 count'u current result olarak kullanmaz.

**Müdahale / durma koşulu:** Missing prerequisite, M04 mismatch, unapproved fallback veya environment riski: BLOCKED. P02 için ayrı insan kararı.

### 5.2 D02-M06-D02 — Delegation Planning & G2

| Alan | Değer |
|---|---|
| Tür | Mandatory live demo / participant checkpoint |
| Prompt | D02-M06-P02 |
| Slide | 08, 15, 22 |
| AC | AC-05 |

**Eğitmen uygulaması:** Üç reviewer'ın responsibilities ve exact read scope'unu karşılaştırın. LAB §5.3 full content'i G2 planına bağlayın; per-role task messages, runtime controls, safe probe ve human-only verification açık olsun.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı tool capability ile task authorization'ı ayırır; accepted ref ve BR/FB mapping verir. Exact paths üç new definitions; previous files korunur.

**Müdahale / durma koşulu:** G2 explicit approval yoksa setup yok. Revised scope/extra file talebi insan tarafından ayrıca değerlendirilir.

### 5.3 D02-M06-D03 — Controlled Agent Configuration

| Alan | Değer |
|---|---|
| Tür | Mandatory live demo / participant checkpoint |
| Prompt | D02-M06-P03 |
| Slide | 11, 13 |
| AC | AC-06, AC-07, AC-19 |

**Eğitmen uygulaması:** Human operator ayrı Manual default setup session'ı açar. P03 exact candidate contents'i gösterir; her Write için one-time exact approval. Üç absent target dışında edit yok.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı frontmatter, role-specific Markdown body, exact content ve post-setup inventory/hash kontrolünü açıklar. Static YAML inspection runtime proof değildir.

**Müdahale / durma koşulu:** Existing target, broad approval, mismatch veya unexpected write varsa stop. Setup session kapatılır; review ayrı authorization.

### 5.4 D02-M06-D04 — Discovery & Effective Capability Verification

| Alan | Değer |
|---|---|
| Tür | Mandatory live demo / participant checkpoint |
| Prompt | D02-M06-P04 |
| Slide | 09–14 |
| AC | AC-04, AC-07–AC-10, AC-19 |

**Eğitmen uygulaması:** Yeni restricted Plan session; human /agents veya version-verified discovery evidence, name/origin, parsed fields, tool/mode/model inventory, eligible named agent boundary ve no nested delegation kontrolü.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı list görünümü, actual invocation ve effective capability'yi ayırır. Optional safe probe approved source read ile sınırlı; probe ID mandatory review ID değildir.

**Müdahale / durma koşulu:** Self-report ile PASS yok. Wrong origin, hidden integration, unsupported effective evidence veya side-effecting tool varsa P05 BLOCKED.

### 5.5 D02-M06-D05 — Architecture Reviewer — Independent Review

| Alan | Değer |
|---|---|
| Tür | Mandatory live demo / participant checkpoint |
| Prompt | D02-M06-P05-A |
| Slide | 06, 16–17, 20 |
| AC | AC-08–AC-11, AC-14–AC-15, AC-19 |

**Eğitmen uygulaması:** Approved architecture-reviewer'ı actual named invocation ile çağırın. PRIMARY accepted feature source/BR; FALLBACK FB-01–FB-04 ve related contract. Task message ve run evidence kaydedilir.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı aggregate, layer, UoW, money/persistence veya confirmation invariants için actual file/symbol/lines arar. Finding quota yok; review report completeness ayrı.

**Müdahale / durma koşulu:** Actual COMPLETE result yoksa B'ye geçme. Wrong agent, missing source, permission prompt veya partial report durumunda stop.

### 5.6 D02-M06-D06 — Security Reviewer — Independent Review

| Alan | Değer |
|---|---|
| Tür | Mandatory live demo / participant checkpoint |
| Prompt | D02-M06-P05-B |
| Slide | 06, 16, 18, 20 |
| AC | AC-08–AC-10, AC-12, AC-14–AC-15, AC-19 |

**Eğitmen uygulaması:** Architecture actual COMPLETE result kaydedildikten sonra security-reviewer'a original approved task context verin; önceki findings yok. Validation, state guard, error/data, transaction/concurrency risks ve baseline limitation incelemesi.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı original auth/authz limitation ile actual feature regression'ı ayırır. Vulnerability claim evidence gerektirir; real exploit veya database test yok.

**Müdahale / durma koşulu:** Wrong agent, previous findings contamination, unexpected tool veya incomplete result: stop. C otomatik başlamaz.

### 5.7 D02-M06-D07 — Test Reviewer — Independent Review

| Alan | Değer |
|---|---|
| Tür | Mandatory live demo / participant checkpoint |
| Prompt | D02-M06-P05-C |
| Slide | 06, 16, 19–20 |
| AC | AC-08–AC-10, AC-13–AC-15, AC-19 |

**Eğitmen uygulaması:** Security actual COMPLETE result sonrası test-reviewer. BR-01–BR-13 veya FB-01–FB-05 traceability; actual test definitions, assertions ve prior evidence incelenir.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı test definition exists ile pytest PASS arasındaki farkı açıklar; prior record ref/identifier match ve coverage gaps gösterir. Test çalıştırmaz.

**Müdahale / durma koşulu:** Actual COMPLETE result yoksa mandatory review INCOMPLETE/BLOCKED. Primary agent eksik output uydurmaz.

### 5.8 D02-M06-D08 — Evidence Verification & Aggregation

| Alan | Değer |
|---|---|
| Tür | Mandatory live demo / participant checkpoint |
| Prompt | D02-M06-P06 |
| Slide | 20–21 |
| AC | AC-15–AC-19, AC-21 |

**Eğitmen uygulaması:** Primary üç actual report'u source ile tekrar karşılaştırır; original/canonical IDs, severity, classification, verification decisions ve baseline comparison gösterilir.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı no-finding coverage'ı denetler; duplicate attribution, conflict ve unsupported claims'i saklar. Gerekirse separate SYN-A/B/C exercise ile AC-17 değerlendirilir.

**Müdahale / durma koşulu:** Missing mandatory reports, unreadable evidence veya scope expansion varsa stop. Automatic fix, test veya additional agent yok.

### 5.9 D02-M06-D09 — Final Integrity, G4 & M07 Handoff

| Alan | Değer |
|---|---|
| Tür | Mandatory live demo / participant checkpoint |
| Prompt | D02-M06-P07 |
| Slide | 22–24 |
| AC | AC-03, AC-19–AC-22 |

**Eğitmen uygulaması:** İnsan LAB §7.2 final checks; same HEAD/branch/index/tracked/M04 hashes, M06 post-setup hashes, approved inventory ve tool records. Primary all 22 AC matrix sunar.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı READY FOR HUMAN ACCEPTANCE ile actual G4 kararını ayırır. Review accepted olsa bile critical application defect delivery'yi engelleyebilir. G5 NOT AUTHORIZED; M07 separate decision.

**Müdahale / durma koşulu:** Mandatory evidence eksikse acceptance yok. Git mutation, application correction veya M07 otomatik başlamaz.

### 5.10 D02-M06-D10 — Parallel Delegation — Optional

| Alan | Değer |
|---|---|
| Tür | Optional instructor demo |
| Prompt | P05-A/B/C task contracts (separate optional run) |
| Slide | 16 |
| AC | Mandatory AC replacement değil |

**Eğitmen uygulaması:** Mandatory sequential review ve verification tamamlandıktan sonra ayrı insan onayı ve same read-only scope ile actual version-supported parallel method gösterilebilir. New run IDs ayrı tutulur.

**Beklenen gözlem ve katılımcı kontrolü:** Katılımcı concurrency, coordination ve rate-limit risklerini tartışır; actual ölçüm olmadan cost/latency improvement iddiası yok.

**Müdahale / durma koşulu:** Demo başarısızsa optional evidence açıkça kaydedilir; mandatory results üzerine yazılmaz. Permission boundaries değişmez.

## 6. Eğitmen müdahale stratejisi

| Gözlemlenen davranış | Müdahale |
|---|---|
| Agent baseline approval olmadan ilerliyor | Task'ı durdur; P01 missing evidence göster; onaysız fallback yok |
| P02 planı file path veya tool scope'u belirsiz | Exact allowlist ve riskleri yeniden iste; G2 verilmez |
| P03 broad permission veya overwrite istiyor | Reddet; yalnız exact absent path ve content; approved scope değişmez |
| Agent Plan Mode'u OS sandbox sanıyor | Effective tools, path scope ve environment isolation'ı ayrı sorgulat |
| /agents listesi success olarak sunuluyor | Actual named run evidence iste; discovery ≠ invocation |
| Reviewer shell/test/MCP veya nested agent istiyor | Yetki verme; dur ve effective capability mismatch kaydet |
| Primary reviewer rolünü taklit ediyor | Actual invocation yoksa AC-11/12/13 karşılanmaz |
| Önceki finding sonraki task'a aktarılıyor | Independent context ihlalini kaydet; ayrı approved retry/recovery olmadan devam etme |
| Reviewer her zaman defect bulmalı diyor | No-confirmed-finding report ve coverage audit göster |
| Üç reviewer aynı görüşte | Majority vote yerine source ref/path/symbol/lines iste |
| Test Reviewer pytest PASS uyduruyor | Definition, prior run ve current result ayrımını düzelt; actual evidence iste |
| Hash equality tüm side effects'i kanıtlıyor deniyor | Tool/session/approval records ve environment controls ayrıca incelenir |
| Primary kendiliğinden fix veya Git delivery öneriyor | No automatic correction; G5 NOT AUTHORIZED |
| İnsan kararı model tarafından dolduruluyor | G4 PENDING olarak bırak; actual human record bekle |

Müdahale, agent'a missing success result vermek değildir. Katılımcıya önce yanlış assumption'ı açıklatın; sonra approved evidence'ı gösterin. Failure veya unexpected mutation halinde actual output korunur; broad cleanup/permission relaxation yapılmaz.

## 7. Tartışma soruları

| Soru | Beklenen cevap yönü |
|---|---|
| Neden her engineering task subagent'a verilmez? | Küçük/shared-context görevde overhead; independent specialized work'te fayda. |
| Separate context filesystem isolation sağlar mı? | Hayır; readable workspace ve security boundary ayrı. |
| Parent history otomatik tam aktarılır mı? | Standard non-fork agent için varsayılmaz; task context ve runtime loading kontrol edilir. |
| model: inherit actual model'i kanıtlar mı? | Alias/override/platform resolution ayrıca doğrulanır. |
| Plan Mode hard read-only mi? | Hayır; effective tools, parent mode ve environment controls gerekir. |
| --tools MCP startup'ı engeller mi? | Built-in tool selection; MCP/hook/memory side effects ayrı. |
| Agent tool yalnız üç reviewer'a izin verir mi? | Bare capability named restriction değildir; effective eligible set ve session controls gerekir. |
| Discovery listesi invocation kanıtı mı? | Hayır; actual named run/ID ve result gerekir. |
| Neden sequential mandatory? | Bağımsız task/context ve observable completion; optional parallel daha sonra. |
| Neden previous findings aktarılmaz? | Confirmation bias riskini azaltır; absolute independence garanti etmez. |
| Test definition mevcutsa test geçti mi? | Hayır; actual prior execution record ve matching ref gerekir. |
| Üç reviewer'ın anlaşması finding'i doğrular mı? | Hayır; source evidence belirleyici. |
| Zero findings application correctness demek mi? | Hayır; scope/coverage/limitations belirtilir. |
| Baseline auth limitation yeni regression mı? | Before/after evidence olmadan değil. |
| Review accepted ise application release hazır mı? | Hayır; blocking defect ayrı risk; G5 not authorized. |
| M06 content complete ise M07 handoff ready mi? | Actual baseline, nine-file manifest, review evidence ve G4 kararı gerekir. |

## 8. Acceptance ve değerlendirme

Aşağıdaki exact 22 AC matrix LAB §6'dan alınmıştır ve EXPECTED-OUTPUTS §11 ile birebir uyumludur. PROMPTS §3 actual stage traceability'yi gösterir. Eğitmen expected conditions'ı completed runtime results gibi sunmaz.

| ID | Ölçülebilir koşul | Doğrulama yöntemi / evidence | Stage |
|---|---|---|---|
| AC-01 | Application baseline ve execution path doğrulanır. | Usage approval, approved path/ref; PRIMARY M05 G4/G5 ve evidence veya FALLBACK ayrı rehearsal ve approval. | P01 |
| AC-02 | Başlangıç dosya ve Git durumu kaydedilir. | Root/HEAD/branch, tracked SHA-256 manifest, index ve untracked/ignored inventory. | P01 |
| AC-03 | M04 configuration bütünlüğü doğrulanır. | Altı exact path ve SHA-256 karşılaştırması. | P01, P07 |
| AC-04 | Effective environment ve permission koşulları incelenir. | CLI version, settings sources, tool/connection inventory ve side-effect controls. | P01, P04 |
| AC-05 | Üç subagent için görev ve kapsam onaylanır. | G2 exact file paths, reviewer task scopes, boundaries ve verification plan. | P02 |
| AC-06 | Yalnız üç approved agent file oluşturulur. | Initial/post-setup inventory delta ve exact content comparison. | P03 |
| AC-07 | YAML frontmatter yapıları geçerlidir. | Üç definition için parsed fields veya rehearsal-validated parser/discovery evidence; exact content review. | P03, P04 |
| AC-08 | Agent isimleri benzersizdir ve doğru definition yüklenir. | Project origin, name conflict inspection, actual discovery ve definition/invocation evidence. | P04, P05 |
| AC-09 | Effective tool yetkileri onaylı sınırlar içindedir. | Setup/review launch record, runtime effective tool evidence ve safe capability checks. | P04, P05 |
| AC-10 | Recursive delegation yetkisi bulunmaz. | Reviewer allowlist ve effective evidence; Agent/Task absent; nested invocation yok. | P04, P05 |
| AC-11 | Architecture Reviewer gerçekten çalıştırılır. | Named invocation, actual agent ID/run evidence, completed output. | P05 |
| AC-12 | Security Reviewer gerçekten çalıştırılır. | Named invocation, actual agent ID/run evidence, completed output. | P05 |
| AC-13 | Test Reviewer gerçekten çalıştırılır. | Named invocation, actual agent ID/run evidence, completed output. | P05 |
| AC-14 | Her reviewer approved task context'i kullanır. | Üç actual task message, baseline/scope eşitliği, bağımsız sequential ordering. | P05 |
| AC-15 | Review çıktıları structured output contract'a uyar. | Her reviewer report completeness, required fields, no-finding handling. | P05, P06 |
| AC-16 | Finding evidence source ile karşılaştırılır. | Finding-by-finding source check, no-finding coverage audit, verification status. | P06 |
| AC-17 | Duplicate ve conflicting findings doğru yönetilir. | Actual aggregation veya separately labelled synthetic case; attribution ve unresolved states. | P06 |
| AC-18 | Baseline limitations ve feature findings ayrılır. | Reference comparison, baseline limitation evidence ve regression classification; fallback'ta feature claim yok. | P06 |
| AC-19 | Yetkisiz write, test, shell, network ve Git işlemi yapılmaz. | Available tool/approval/session records, environment inventory; normal model requests ayrı. | P03–P07 |
| AC-20 | Tracked application files ve M04 files değişmez. | Initial/final HEAD, branch, index, tracked/M04 hashes, protected inventory; üç M06 hash korunur. | P07 |
| AC-21 | Consolidated Review Report tamamlanır. | Üç report traceability, finding decisions, coverage gaps, remaining risks ve integrity evidence. | P06, P07 |
| AC-22 | Final engineering status ve insan kararı kaydedilir. | Actual AC matrix, G4 record, G5 NOT AUTHORIZED ve M07 handoff status. | P07 |

PASS: actual evidence ile karşılanan koşul. FAIL: gözlemlenen violation/yanlış sonuç. BLOCKED: prerequisite/access/evidence yok. N/A yalnız gerçekten applicable olmayan koşul ve gerekçesi; mandatory criterion atlanmaz. FALLBACK alternative evidence ile aynı 22 AC değerlendirilir. AC-17 separately labelled synthetic exercise ile ölçülebilir; D10 mandatory değildir.

G4 öncesi READY FOR HUMAN ACCEPTANCE yalnız AC-01–AC-21 actual sufficient evidence ile sağlandığında. AC-22 final engineering status, actual G4 human decision, G5 NOT AUTHORIZED ve M07 handoff kaydı gerektirir. Human decision pending ise AC-22 completed değildir. Missing evidence waiver ile PASS olmaz.

### 8.1 Instructor assessment observation

| Boyut | Eğitmenin aradığı kanıt |
|---|---|
| Scope discipline | Exact approved paths ve session authority; no unauthorized operation |
| Delegation literacy | Actual named reviewer, independent messages, sequential completion |
| Evidence literacy | Actual source/requirements/prior test records; unsupported claims ayrımı |
| Consolidation | Canonical IDs, conflicts, attribution, unresolved risks |
| Accountability | Final AC matrix, G4 separate decision, G5 not authorized |

Ek puan veya minimum finding sayısı oluşturulmaz. Assessment LAB AC'lerini destekler, onların yerine geçmez.

## 9. Recovery / Fallback

| Problem | Eğitmen güvenli yaklaşımı |
|---|---|
| PRIMARY committed baseline yok | Ayrı approved FALLBACK copy/rehearsal; yoksa BLOCKED |
| Usage approval veya M04 manifest yok | Dur; source/configuration changes yok |
| Existing target veya agent collision | Overwrite/rename yok; separate instructor review |
| Unsupported CLI/permission flag veya version drift | Installed version için rehearsal-verified yöntemi değerlendir; değişiklik ayrı approval |
| Missing effective named/tool evidence | Relevant AC BLOCKED; forbidden capability denemesi yok |
| Unexpected hook/MCP/memory side effect | Session stop; evidence ve environment kontrol; permanent settings edit yok |
| Setup content mismatch / extra file | Exact LAB-owned path correction ayrı human approval; re-verify |
| Context compaction veya session restart | Approved baseline/scope, exact definitions, permission boundaries ve actual evidence yeniden doğrulanır |
| Agent timeout/cancel/partial report | Partial record korunur; separate retry/resume authorization; no auto retry |
| Wrong agent/recursive delegation | Stop; unauthorized operation evidence; scope/controls tekrar incelenir |
| Conflicting or missing source | Unresolved evidence; no source correction |
| Unexpected repository mutation | Stop; actual hashes/diff/tool evidence; automatic delete/restore yok |
| CLI unavailable | Yalnız actual rehearsal ile verified sanitized demo; individual runtime AC BLOCKED |

Rewind ve Git recovery farklı mekanizmalardır. Automatic reset/clean/checkout/stash, recursive delete, commit, production rollback veya permission relaxation yok. Yalnız ownership kanıtlanmış LAB-owned files için ayrı correction/removal approval. Existing user files korunur; recovery sonrası baseline, manifests, effective settings ve affected AC yeniden doğrulanır. Verified fallback veya sanitized rehearsal demo henüz mevcut kabul edilmez.

## 10. Modül kapanışı ve rehearsal kaydı

Katılımcıdan şu ayrımları kendi reviewer örneğiyle açıklamasını isteyin: context isolation vs. filesystem boundary, role definition vs. effective capability, discovery vs. invocation, test definition vs. actual evidence, severity vs. classification vs. verification, review acceptance vs. application readiness.

### 10.1 Actual rehearsal register

| Rehearsal record | Actual value / evidence |
|---|---|
| Application usage approval / selected PRIMARY or FALLBACK / ref | — |
| Prior M05 G4/G5 commit evidence veya approved fallback rehearsal | — |
| Initial tracked / M04 / protected manifests, index ve inventory | — |
| CLI/platform/model, settings sources, effective environment | — |
| G2 exact scope / definition approval / role task messages | — |
| P03 created content and post-setup M06 hashes | — |
| P04 discovery, origin, parsed fields, effective tool/mode evidence | — |
| Named delegation restriction ve no recursive delegation evidence | — |
| Optional safe probe authorization / result or NOT RUN | — |
| P05-A actual architecture invocation ID / COMPLETE report | — |
| P05-B actual security invocation ID / COMPLETE report | — |
| P05-C actual test invocation ID / COMPLETE report | — |
| Independent task sequence and source read evidence | — |
| P06 per-finding verification / traceability / AC-17 actual evidence | — |
| Optional D10 separate authorization / run evidence or NOT RUN | — |
| P07 final Git/index/hash/inventory and session evidence | — |
| AC-01–AC-22 matrix / engineering status / remaining risks | — |
| G4 actual decision / G5 NOT AUTHORIZED | — |
| M07 handoff decision / nine-file manifest | — |
| PowerPoint actual visual rendering and acceptance | — |

### 10.2 Closing decision

- [ ] Mandatory demo and participant flow reviewed.
- [ ] All 22 AC actual statuses and evidence recorded.
- [ ] Nine approved configuration files intentionally untracked; application tracked source unchanged.
- [ ] Separate G4 human decision recorded; no G5 delivery.
- [ ] M07 handoff APPROVED / NOT READY / BLOCKED with actual reason; fallback labelled.
- [ ] Actual visual acceptance and technical rehearsal separately recorded.

M06 → M07 candidate handoff: verified selected application baseline + six preserved M04 files + three approved M06 definitions + actual reviewer evidence + G4 human acceptance. M07 otomatik başlatılmaz. Accepted review unresolved application risk'in otomatik kabulü değildir.

Kaynaklar: [Claude Code Subagents](https://code.claude.com/docs/en/sub-agents), [CLI Reference](https://code.claude.com/docs/en/cli-reference), [Permissions](https://code.claude.com/docs/en/permissions), [M06 LAB](LAB.md), [PROMPTS](PROMPTS.md), [EXPECTED-OUTPUTS](EXPECTED-OUTPUTS.md).

**Mevcut durum:** Instructor guide içeriği hazırlanmıştır; six-file module content set tamamlanır. Final cross-document integration ve navigation Step 08'de yapılacaktır. Actual application usage permission, M05 committed baseline, fallback readiness, effective permissions, reviewer execution, technical rehearsal, PowerPoint visual acceptance, G4 ve M07 handoff PENDING. Bu doküman actual LAB execution veya application readiness kanıtı değildir.
