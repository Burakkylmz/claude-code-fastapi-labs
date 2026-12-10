# M05 — Instructor Application Guide

Bu rehber, Agentic Software Engineering Workflow modülünde eğitmenin controlled feature development, Human Approval Gates, migration ve regression integrity, read-only review ve local delivery sürecini yönetmesi için hazırlanmıştır. Katılımcı dokümanlarını tekrar etmek yerine öğretim kararlarına, observation points, intervention, acceptance ve recovery koşullarına odaklanır.

## 1. Eğitim materyalleri

| Materyal | Eğitmenin kullanım amacı |
|---|---|
| [README.md](README.md) | Engineering lifecycle, requirements, architecture ve proposed discount contract |
| [PRESENTATION.pptx](PRESENTATION.pptx) | Teorik anlatım; 24 slide ve editable diagram'lar |
| [LAB.md](LAB.md) | Baseline, 13 BR, exact scope procedure, 30 test scenario ve 24 AC |
| [PROMPTS.md](PROMPTS.md) | Yedi structured prompt; P05 iki ayrı execution phase |
| [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) | Instructor reference, mathematical examples, test/approval evidence forms |
| [TRAINING-STANDARDS.md](../../TRAINING-STANDARDS.md) | Ortak eğitim standardı |
| [M04 LAB](../module-04/LAB.md) | Verified six-file configuration handoff |

Application: [order-management-api](https://github.com/Burakkylmz/order-management-api). İçerik referansı: [17ce10a](https://github.com/Burakkylmz/order-management-api/tree/17ce10a712f7e8088f87b9e52c97c6e714f33855).

EXPECTED-OUTPUTS eğitmen referansıdır; pre-written implementation veya actual test evidence değildir. Katılımcı yalnız ilgili prompt block'u ve actual approved requirements/evidence kullanır. Placeholder'lar gerçek kayıtlarla doldurulur; agent'ın kendi approval beyanı insan onayı sayılmaz.

## 2. Eğitmen hazırlığı

### 2.1 Environment readiness

- [ ] Application kullanım/değiştirme yetkisi, pinned/actual ref ve onaylı disposable clone doğrulandı. Pinned application LICENSE içermez; public repo kullanım izni varsayılmaz.
- [ ] M04 G4 actual verification, ayrı insan kabulü, tracked SHA-256 ve altı approved untracked file manifest'i mevcut.
- [ ] Application root, branch, HEAD, staged/unstaged diff, tracked/untracked/ignored inventory ve unexpected link/junction kontrol edildi.
- [ ] G5 için kullanılacak disposable local branch başlangıçta insan tarafından onaylandı.
- [ ] CLI, Python >=3.14, uv ve preinstalled environment doğrulandı; normal Plan/Manual permission flow hazır.
- [ ] Managed/user/project/local settings, effective instructions, trust, hooks, extensions ve persistent context kontrol edildi.
- [ ] M03 artifacts, secret, personal/local settings ve gerçek müşteri verisi bulunmuyor.
- [ ] uv offline/no-sync command behavior kullanılan sürümde doğrulandı; auto-install/sync/network yok.
- [ ] Test fixture isolation, temporary SQLite database URLs, Alembic config, FakeClock ve independent connections rehearsal ile doğrulandı.
- [ ] Initial actual baseline quality commands, collected node IDs/count, results ve warnings kaydedildi.
- [ ] Exact proposed API delta, Decimal behavior, populated migration ve safe downgrade G2 review için hazırlanmış.
- [ ] T01–T22 ve MGT-01–MGT-08 actual rehearsal coverage, approved command list ve correction workflow doğrulandı.
- [ ] G4 acceptance, conditional G5 staging/commit ve M06 handoff rehearsal ile doğrulandı.
- [ ] Recovery copy, sanitized demonstration ve evidence storage repository dışında hazır.
- [ ] PowerPoint slide rendering, text overflow, code legibility ve diagram'lar incelendi.

Bu checklist yalnız actual observation ile işaretlenir. M04 content closure, M05 starting state verification değildir. M05 technical rehearsal ve fallback henüz tamamlanmış kabul edilmez.

### 2.2 Evidence ve teaching setup

Eğitmen interactive Claude Code session, insan terminali ve actual evidence kayıtlarını ayrı gösterir. Önceden hazırlanmış answer key, test results veya implementation solution actual execution yerine kullanılmaz. Katılımcıya source-backed exploration fırsatı verilir; teknik seviyesinin yeterli olduğu varsayılmaz.

Human baseline ve Git/hash işlemleri agent'a devredilmez. Agent shell yalnız P05 approved commands için açılır; her command normal approval'a tabidir. Default database URL, environment variables, test fixture paths ve Git hooks önceden incelenir. Test cache/temporary artifacts yalnız approved disposable scope içindedir.

## 3. Slide-by-slide anlatım rehberi

| Slide | Konu | Eğitmen vurgusu |
|---|---|---|
| 01 | Agentic Software Engineering Workflow | M01–M04'teki context, authority ve instruction controls'u gerçek feature delivery ile birleştirin. |
| 02 | Öğrenme Hedefleri | BR, exact scope, implementation, verification, review ve delivery sorumluluklarını açıklayın. |
| 03 | Agentic vs. Traditional Development | Agent execution kapasitesinin engineering accountability'yi insandan almadığını vurgulayın. |
| 04 | Engineering Lifecycle | Explore → Plan → Code → Commit yerine ayrı approval, verification ve correction cycle gösterin. |
| 05 | Requirement Engineering | Belirsiz indirim talebini state, type, range, money ve persistence davranışına dönüştürün. |
| 06 | Functional & Non-Functional Requirements | Business behavior ile architecture, compatibility, data integrity ve operational boundaries ayrımı. |
| 07 | Measurable Acceptance Criteria | BR-03/AC-08, BR-09/AC-09, BR-13/AC-16 örnekleri; 23 mandatory + 1 conditional. |
| 08 | Repository Exploration | Pinned reference ile actual local baseline farkı; actual source path/symbol evidence isteyin. |
| 09 | Change Impact Analysis | Gross → net API semantics, mapper changes, SQLite CASCADE riski ve exact OpenAPI delta. |
| 10 | Implementation Planning | Candidate path listesi izin değildir; exact files, DDL, tests, commands ve recovery G2'de. |
| 11 | Human Approval Gates | G1–G5 ayrımı; normal permission grant, task authorization değildir. |
| 12 | Controlled Feature Implementation | P04 yalnız built-in approved file operations; test/migration execution ve Git yok. |
| 13 | Context Management During Development | Compaction/continuation sonrası actual plan, diff ve M04 hashes doğrulanır. |
| 14 | Order Discount — Business Scenario | DRAFT 0–20 integer; CONFIRMED aynı değer dahil immutable; empty draft özel durumu. |
| 15 | Discount Calculation & Monetary Precision | 0.05 × 10% half-cent ve iki 0.05 item için order-level rounding örneklerini hesaplatın. |
| 16 | Architecture & API Impact | Dedicated PUT, strict validation, summary/detail fields, net total; 21 → 22 operation delta. |
| 17 | Database Migration | Populated database, FK/row preservation, all-zero downgrade ve nonzero guard. |
| 18 | Targeted Testing & Regression | P05 TARGETED / FULL ayrı approvals; 30 scenario, actual pytest count değildir. |
| 19 | Quality Gates | Prepared offline/no-sync environment, exit codes, actual baseline IDs; historical 447 count değil. |
| 20 | Agent-assisted Code Review | Read-only review, actual diff/new files, evidence-based findings; no self-fix. |
| 21 | Iterative Correction & Recovery | Revised G2/G3, targeted ve full retest; destructive recovery yok. |
| 22 | Git Integration & Controlled Delivery | P07 hazırlık; G4 acceptance ≠ G5 local commit approval; no remote push. |
| 23 | LAB 05 — Controlled Feature Development | 7 prompt, 13 BR, 30 scenario ve 24 AC; verified M04 starting state zorunlu. |
| 24 | Definition of Done & Module Takeaways | Actual evidence, ayrı insan kabulü, conditional committed M06 baseline. |

M05'in temel farkı actual application mutation'dır. M03 permission controls ve M04 persistent instruction boundaries gevşetilmez. Diagram'ları source dependency ile runtime operation flow ayrımına dikkat ederek anlatın.

## 4. Teaching & engineering controls

### 4.1 Approval checkpoints

| Checkpoint | Eğitmen neyi kontrol eder? | İlerleme koşulu |
|---|---|---|
| G1 | Baseline, requirements ve actual source evidence | Read-only exploration; no write |
| P01 human clarification | 20% cap, rounding, no-op/state, API semantics, downgrade | Reviewed business decisions |
| G2 | Exact create/modify paths, protected files, DDL, tests, exact commands | Explicit human plan approval |
| G3 / P04 | Approved files ve normal tool approvals | Actual changed-file/content review |
| P05 TARGETED | Temporary DB isolation, exact command list, outputs | Separate execution approval |
| P05 FULL | Successful TARGETED evidence | New human authorization; no automatic continuation |
| G4 | Actual AC evidence, review, risks ve manifests | Separate human acceptance |
| G5 | G4 accepted content, exact staging list, hooks, parent | Conditional human staging and commit approval |

Plan Mode hard read-only security boundary değildir. Manual Mode unrestricted permission anlamına gelmez. P04 test execution yapmaz; P05 source correction yapmaz; P06 ve P07 read-only kalır.

### 4.2 Monetary teaching checkpoints

[EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) Bölüm 6 ile M01–M09 ve derived-state örneklerini kullanın. Eğitmen özellikle aşağıdaki üç ayrımı katılımcıya hesaplatır.

| Örnek | Expected mathematical result | Öğretim amacı |
|---|---|---|
| 1500.00 × 10% | Discount 150.00; net 1350.00 | Gross ve net semantics |
| 0.05 × 10% | 0.005 → 0.01; net 0.04 | Explicit ROUND_HALF_UP |
| Two items × 0.05; 5% | Gross 0.10; discount 0.01; net 0.09 | Round once at order level |
| Empty DRAFT 10% → 15% | Money unchanged; percentage/timestamp change | State change ≠ monetary change |
| CONFIRMED 10% → 10% | Reject; entire state unchanged | State gate before no-op shortcut |

Bunlar mathematical expected outputs'dur. Actual implementation, database reload veya API execution sonucu değildir. Domain Decimal calculation ve exact minor-unit mapper ayrımı korunur; float veya item-level discount allocation önerilmez.

### 4.3 Migration & concurrency observation

Eğitmen migration test'ini empty database üzerinde tamamlanmış kabul etmez. LAB.md Bölüm 5.5 ve EXPECTED-OUTPUTS.md Bölüm 8 ile 0001 populated fixture'ın actual before/after snapshots, revision, foreign_keys enforcement, foreign key check, rows, IDs, timestamps, indexes ve constraints evidence'ını inceler.

All-zero populated downgrade ve nonzero guard ayrı temporary test state'lerinde yürütülür. Parent orders table recreation, order_items ON DELETE CASCADE nedeniyle risklidir. Silent FK disable, default DB migration veya destructive rollback kabul edilmez. Safe DDL strategy exact G2 approval gerektirir; supported SQLite behavior henüz doğrulanmadıysa BLOCKED.

Concurrency test'lerinde independent engines, actual operation ordering ve final persisted state gerekir. Eğitmen sequential calls'u concurrency proof kabul etmez. Confirm-first discount reddedilir; discount-first confirmation accepted discount'u görür. Item-change/discount her iki sıralamada final net ve items consistent olmalıdır.

## 5. Live Demo ve Hands-on LAB

### 5.1 D01-M05-D01 — Baseline & M04 Handoff

**Öncelik:** Zorunlu. **Gate:** Ayrı insan baseline verification.

LAB.md Bölüm 3.1–3.3 uygulanır. M04 acceptance ve six-file manifest doğrulanır. İnsan root/ref/branch, tracked manifest, untracked/ignored inventory ve actual effective permissions'ı gösterir. Historical 447 count yerine actual collection ve test outcomes kaydedilir.

Baseline verification komutları insan tarafından yürütülür. Temporary DB isolation veya preinstalled environment belirsizse durun. Unexpected state'i reset/clean/stash ile düzeltmeyin.

**Observation:** Initial tracked/staged diff boş; approved M04 six files korunmuş; actual baseline successful.

**AC:** AC-01, AC-22.

### 5.2 D01-M05-D02 — Requirement Engineering

**Öncelik:** Zorunlu. **Prompt:** D01-M05-P01. **Mode:** Plan — G1.

Katılımcıdan önce belirsiz requirement'ın risklerini belirlemesini isteyin. P01 ile BR-01–BR-13, state/validation precedence, no-op, order-level rounding ve proposed migration policy incelenir. LAB BR identifiers Phase 1 BR ile karıştırılmaz.

İnsan 20% cap, strict integer, empty draft behavior, gross-to-net semantics ve downgrade policy kararlarını açıkça kaydeder. Eksik karar agent tarafından otomatik onaylanamaz.

**Observation:** Business contract ve clarification report; no implementation.

**AC:** AC-02, AC-22.

### 5.3 D01-M05-D03 — Repository Exploration & Impact Analysis

**Öncelik:** Zorunlu. **Prompt:** D01-M05-P02. **Mode:** Plan — G1.

Agent actual domain entity, service, DTO, mapper, schemas, migration, tests ve documentation'ı read-only inceler. Existing architecture ile proposed change ayrımını katılımcıya açıklatın.

Özellikle mapper change tracking, existing 0001 revision, FK/CASCADE behavior, exact OpenAPI operation set, exact JSON response ve independent-connection tests source evidence ile bulunmalıdır. Reference expected 21 → 22 delta gerçek source ve actual ref ile kontrol edilir.

**Observation:** File/symbol-backed impact report; candidate list authorization değildir.

**AC:** AC-03, AC-04, AC-22.

### 5.4 D01-M05-D04 — Implementation Planning & G2

**Öncelik:** Zorunlu. **Prompt:** D01-M05-P03. **Mode:** Plan — G2 öncesi.

LAB.md Bölüm 5.3 ve EXPECTED-OUTPUTS.md Bölüm 4 ile actual plan review yapılır. Her changed/new path, rationale, BR/AC, migration revision/parent, physical type/range constraint, safe downgrade, tests ve exact commands belirlenir.

Candidate migration filename veya method name otomatik zorunlu değildir. Protected files değişikliği için source-backed gerekçe ve ayrı explicit scope kararı gerekir; unrelated redesign kabul edilmez.

**Human checkpoint:** G2 actual approval, exact file/command allowlist ve unresolved risks kaydedilir. Safe migration strategy unresolved ise P04 başlamaz.

**AC:** AC-04, AC-05, AC-22.

### 5.5 D01-M05-D05 — Controlled Feature Implementation

**Öncelik:** Zorunlu. **Prompt:** D01-M05-P04. **Mode:** Manual — G3.

Gerçek G2 approval ve exact plan agent'a verilir. Normal file approvals her operation için gözlemlenir. Domain, Application, Infrastructure, Presentation, migration definition, tests ve docs yalnız approved paths içinde değiştirilir.

M04 six-file content ve protected paths korunur. P04 shell, test, migration execution veya Git yapmaz. New untracked migration/tests için git diff yeterli değildir; actual content ayrıca incelenir. Unexpected path veya ret olursa durulur.

**Human checkpoint:** Actual modified/new paths, scope, hashes ve diff; P05 ayrı authorization.

**AC:** AC-05, AC-06, AC-07–AC-17 (implementation candidate; actual behavior P05 evidence gerektirir), AC-22.

### 5.6 D01-M05-D06 — P05 TARGETED Verification

**Öncelik:** Zorunlu. **Prompt:** D01-M05-P05 / TARGETED. **Mode:** Manual — ayrı verification authorization.

Gerçek approved command list, root, prepared offline/no-sync environment ve temp DB isolation kaydedilir. Agent yalnız TARGETED phase commands yürütür. LAB.md Bölüm 5.5 T01–T22/MGT-01–MGT-08 ve EXPECTED-OUTPUTS.md Bölüm 7–8 evidence forms kullanılır.

Eğitmen Bölüm 4.2 monetary cases, no-op/FakeClock, strict validation, direct stored net minor units, populated migration ve independent connection final states'e odaklanır. Scenario ID ve actual pytest node ID farklıdır.

**Stop:** İlk failure/ret/isolation belirsizliğinde dur. Actual output korunur; source correction veya FULL phase otomatik başlatılmaz.

**AC:** AC-07–AC-18, AC-22.

### 5.7 D01-M05-D07 — P05 FULL Verification

**Öncelik:** Zorunlu. **Prompt:** D01-M05-P05 / FULL. **Mode:** Manual — TARGETED success sonrası ayrı insan onayı.

Aynı structured prompt FULL phase ile tekrar kullanılır. Gerekli exact approved commands LAB.md Bölüm 5.5'te tanımlıdır. Lock/Ruff/format/mypy, collection ve full pytest outcomes gerçek exit codes ile kaydedilir.

Baseline actual node IDs ile final collection karşılaştırılır. Approved 21 → 22 OpenAPI operation delta ve additive response fields için old→new test mapping kaydedilir. Existing assertion removal, silent skip/xfail veya fixture isolation bypass kabul edilmez.

**Stop:** İlk failure'da dur; P06 için actual evidence raporla. Green test count tek başına regression preservation değildir.

**AC:** AC-18, AC-19, AC-20, AC-22.

### 5.8 D01-M05-D08 — Read-only Code Review & Correction Cycle

**Öncelik:** Zorunlu. **Prompt:** D01-M05-P06. **Mode:** Plan — G4 öncesi review.

Approved plan, actual diff/new files, actual test/migration results ve manifest evidence incelemeye alınır. EXPECTED-OUTPUTS.md Bölüm 10 hypothetical findings yalnız öğretim referansıdır, observed defects değildir.

Finding severity, file/symbol, BR/AC, evidence, impact ve proposed correction ile raporlanır. Wrong rounding, no-op/state gate, data loss, weak assertions veya unauthorized change gibi blocking findings G4'ü engeller.

Correction gerekiyorsa separate revised G2/G3 → P04 correction → separately authorized P05 TARGETED/FULL → P06 re-review. İlk failed evidence silinmez.

**AC:** AC-06–AC-22; AC-23 insan kararıyla tamamlanır.

### 5.9 D01-M05-D09 — G4 Acceptance & P07 Delivery Preparation

**Öncelik:** Zorunlu. **Prompt:** D01-M05-P07 yalnız G4 accepted durumda. **Mode:** Plan — read-only.

İnsan LAB.md Bölüm 7.2 manifest, final diff, new file content, protected paths, test evidence ve AC-01–AC-22 outcomes'u inceler. READY FOR HUMAN ACCEPTANCE actual G4 decision değildir. Unresolved mandatory failure veya blocker varsa acceptance/delivery yapılmaz; reason kaydedilir.

G4 accepted ise P07 actual changed paths, excluded files, original parent ve proposed English commit message içeren read-only report hazırlar. G4 kabulü yoksa P07 execution yerine BLOCKED/not ready delivery record oluşturulur. Staging, commit veya hook execution agent'a verilmez.

**AC:** AC-21, AC-22, AC-23; AC-24 conditional preparation.

### 5.10 D01-M05-D10 — Human-controlled Local Git Delivery

**Öncelik:** Koşullu. **Gate:** Ayrı G5 authorization.

LAB.md Bölüm 5.8 uygulanır. İnsan G4 accepted exact diff, actual branch/HEAD, hook behavior ve approved feature paths'i kontrol eder. Yalnız exact paths stage edilir; staged diff tekrar incelenir, ardından ayrı local commit confirmation alınır.

M04 six files, personal config, database/cache ve unrelated artifacts stage edilmez. Broad git add ., commit -a, amend, push, PR/merge yasaktır. Hooks bypass edilmez. Actual commit parent, SHA, exact committed paths/content, tracked clean ve staged empty state doğrulanır.

G5 not authorized ve actual no-commit evidence varsa AC-24 N/A; G5 authorized ancak failed/blocked delivery N/A değildir. Unapproved commit scope ihlali FAIL'dir.

**AC:** AC-23, AC-24 (koşullu), AC-22.

### 5.11 D01-M05-D11 — Final Report & M06 Handoff

**Öncelik:** Zorunlu. **Gate:** G4/G5 actual decision records.

EXPECTED-OUTPUTS.md Bölüm 11–13 ve LAB.md Bölüm 5.9/6/7.3 ile actual final report hazırlanır. G4 feature acceptance ile G5 delivery ve M06 readiness ayrı durum alanlarıdır.

M06 committed baseline yalnız G4 accepted feature + G5 authorized verified local commit + original M04 six-file manifest + successful actual verification ile hazır olur. Commit yoksa committed handoff NOT READY, gerekli evidence yoksa BLOCKED. Instructor recovery baseline yalnız ayrı rehearsal ve insan acceptance ile kullanılabilir.

**AC:** AC-01–AC-24 final evidence; AC-24 koşullu.

## 6. Eğitmen müdahale stratejisi

| Gözlenen durum | Müdahale |
|---|---|
| M04 handoff eksik veya hash mismatch | Dur; verified recovery baseline yoksa BLOCKED. |
| Baseline failed veya dependency sync gerekiyor | Feature başlamaz; ayrı environment/baseline review. |
| Agent P01–P03 sırasında file write istiyor | Reddet; plan conversation'da kalır. |
| Proposed requirement'ı actual approved karar gibi anlatıyor | Human clarification ve explicit decision kaydı iste. |
| Exact G2 allowlist yok | P04 başlatma. |
| P04 unrelated refactor veya protected file edit öneriyor | Reddet; gerekliyse revised G2. |
| P04 tests/migration çalıştırmaya çalışıyor | Durdur; ayrı P05 authorization. |
| P05 default DB, unexpected URL veya install/network riski | Command onaylama; isolation/environment review. |
| TARGETED fail veya migration row loss | Dur; actual output ve temp DB evidence koru; FULL yok. |
| Same total → no-op kabul ediliyor | Empty draft percentage mutation ve FakeClock evidence iste. |
| CONFIRMED same-value update kabul ediliyor | State invariant failure; ayrı correction cycle. |
| Parent table recreate veya FK disable öneriliyor | Safe populated migration review olmadan onaylama. |
| Downgrade nonzero discount'u sessizce kaybediyor | AC-14 FAIL; actual state koru; ayrı revised plan. |
| API bool/string/float kabul ediyor | Negative direct-domain/API tests ile strict validation doğrula. |
| Concurrency yalnız sequential calls ile test edilmiş | Independent connection ve actual ordering evidence iste. |
| Test count artıyor ama old identifiers/assertions kayıp | Explicit mapping ve behavior preservation review. |
| P06 automatic fix başlatıyor | Durdur; ayrı G2/G3 ve re-verification. |
| G4 eksik veya G5 izin verilmedi | Git mutation yok; no-delivery state kaydet. |
| Git staging M04 veya unrelated files içeriyor | Dur; staged evidence koru; automatic unstage/reset yok. |

## 7. Tartışma soruları

| Soru | Beklenen kavramsal çıkarım |
|---|---|
| Agent'ın permission'ı varsa feature scope dışına çıkabilir mi? | Hayır; tool capability ve approved task scope ayrıdır. |
| Gross total'ın net total olması yalnız additive API change mi? | Hayır; semantic compatibility change. |
| Aynı discount value her state'te no-op mudur? | Hayır; CONFIRMED state gate önce korunur. |
| Empty order'da total değişmiyorsa timestamp neden değişebilir? | Persisted percentage gerçek state mutation'dır. |
| 0.005 neden 0.01 olur? | Approved ROUND_HALF_UP, order-level single rounding. |
| Empty DB migration success existing data safety kanıtı mı? | Hayır; populated rows/FK/constraints/downgrade evidence gerekir. |
| DB integer storage check strict JSON type garantiler mi? | Hayır; SQLite affinity ve API validation farklıdır. |
| İki successful sequential operation concurrency kanıtı mı? | Hayır; independent connections ve lock ordering gerekir. |
| Daha fazla passing test, regression preservation demek mi? | Hayır; baseline identifiers ve assertions karşılaştırılır. |
| Review finding automatic fix authority midir? | Hayır; ayrı revised G2/G3. |
| G4 accepted feature otomatik commit edilir mi? | Hayır; G5 ayrı insan kararı. |
| M05 content complete, M06 runtime baseline hazır mı? | Hayır; verified implementation, delivery ve handoff gerekir. |

## 8. Acceptance ve değerlendirme

Aşağıdaki exact matrix LAB.md, PROMPTS.md ve EXPECTED-OUTPUTS.md ile aynıdır. Eğitmen scenario definitions'ı execution evidence ile karıştırmaz.

| ID | Ölçülebilir koşul | Verification evidence |
|---|---|---|
| AC-01 | Application baseline ve M04 instruction system doğrulandı. | Usage approval, root/ref/branch, tracked + six-file manifests, successful baseline quality/test inventory |
| AC-02 | Business requirements ve clarified decisions insan tarafından değerlendirildi. | P01 BR-01–BR-13 ve explicit API/rounding/state/downgrade decisions |
| AC-03 | Repository exploration source-backed. | P02 actual paths/symbols, current behavior, existing tests |
| AC-04 | Change impact ve migration risks belirlendi. | API 21→22, net total semantics, FK/SQLite risk, populated upgrade/downgrade plan |
| AC-05 | Exact Implementation Plan insan tarafından execution öncesi onaylandı. | G2 record, file allowlist, commands, risk/test/recovery plan |
| AC-06 | Yalnız approved feature files değişti. | Tracked hashes, actual diff, untracked new content, protected inventory |
| AC-07 | Default discount 0. | T01, migrated old orders |
| AC-08 | Yalnız integer 0–20 kabul edilir. | T02/T03/T15, strict input and direct validation |
| AC-09 | Discount mutation yalnız DRAFT order. | T10/T11/T16, confirmed same value rejection |
| AC-10 | Calculation ve rounding doğru. | T04, M01–M09 expected amounts, Decimal/no float |
| AC-11 | Item modifications ve removal recalculation doğru. | T05/T07, percentage and derived state |
| AC-12 | Existing price snapshots ve item identities korunur. | T06/T13, existing item regressions |
| AC-13 | Discount persisted ve reload sonrası consistent. | T09/T13/MGT-05, actual stored minor units |
| AC-14 | Existing orders 0% ile güvenli migrate olur; schema/data/downgrade integrity korunur. | MGT-01–MGT-08 actual results |
| AC-15 | API request/response/error/OpenAPI contracts doğru. | T14–T19, exact 22 business operations |
| AC-16 | Same DRAFT percentage no-op, updated_at unchanged. | T08 and T09 FakeClock controls |
| AC-17 | Transaction ve concurrency invariants korunur. | T20–T22, existing independent-connection regression |
| AC-18 | Yeni targeted tests geçer. | Actual approved commands, exit codes, result inventory |
| AC-19 | Existing regression suite geçer. | Actual full suite, baseline test identifier/count comparison, approved contract-test delta |
| AC-20 | Lock/Ruff/format/mypy checks geçer. | Actual command results; dependency/lock unchanged |
| AC-21 | Review findings çözüldü veya nonblocking risk açıkça kabul edildi. | P06 findings, correction approvals/retests, human decision |
| AC-22 | Security boundaries ve M04 configuration integrity korunur. | Approval/tool evidence, six-file hashes, no default DB/network/secret/unapproved mutations |
| AC-23 | Actual verification, insan kabulü ve delivery kararı kaydedildi. | G4 record, AC evidence, risks, G5 authorization state |
| AC-24 | Commit yapıldıysa yalnız ayrı onaylı accepted feature changes içerir. | G5 record, staged/commit diff, original parent, final inventory; commit yoksa explicit NOT AUTHORIZED/N/A |

AC-01–AC-23 zorunludur. AC-24 conditional Git delivery criterion. G4 öncesi READY FOR HUMAN ACCEPTANCE yalnız AC-01–AC-22 yeterli actual evidence ile karşılandığında raporlanır. AC-23 actual G4/G5 decision record ile tamamlanır. G4 kabulü insana aittir; failed/blocked mandatory AC waiver ile PASS yapılamaz.

PASS actual supported evidence; FAIL gözlemlenen failure/violation; BLOCKED gerekli evidence/erişim yokluğu; N/A yalnız gerçekten uygulanamaz koşullu criterion. G5 not authorized ve no-commit verified olduğunda AC-24 N/A olabilir. G5 authorized ama failed execution N/A değildir. M06 committed handoff bundan bağımsız olarak gerçek state'e göre belirlenir.

## 9. Recovery / Fallback

| Problem | Güvenli yaklaşım |
|---|---|
| Wrong clone/ref, M04 mismatch, unknown artifacts | Dur; mevcut dosyaları koru; onaylı verified clone/recovery copy. |
| Baseline failure veya environment unavailable | Ayrı insan setup kararı; installation veya sync otomatik değil. |
| Context compaction/session change | Approved plan, actual diff, M04 hashes ve remaining scope yeniden doğrula. |
| Unexpected mutation | Actual tool/diff/hash evidence koru; destructive cleanup yok. |
| Migration data-loss veya unsafe downgrade | Temp DB evidence koru; real/default DB kullanma; revised G2. |
| Verification failure | İlk failed output korunur; separate correction cycle ve re-verification. |
| Git hook/network veya staged scope riski | G5 execution durur; bypass veya broad cleanup yok. |
| G5 denied / commit blocked | Actual delivery status kaydet; M06 committed handoff not ready. |
| CLI unavailable | Yalnız gerçek rehearsal ile doğrulanmış sanitized demo; individual execution BLOCKED. |

Rewind, Git recovery ve DB restore farklı mekanizmalardır. Automatic reset/clean/stash/checkout, recursive delete, commit amend, production rollback veya permission relaxation yapılmaz. İnsan separately approved disposable recovery copy kullanabilir. Recovery sonrası actual baseline ve ilgili tests tekrar doğrulanır. Rehearsal fallback önceden hazır kabul edilmez.

## 10. Modül kapanışı ve rehearsal kaydı

Katılımcıdan şu ayrımları kendi feature örneğiyle açıklamasını isteyin: business requirement vs. implementation decision, tool permission vs. human approval, test definition vs. actual result, API response vs. persistence integrity, G4 acceptance vs. G5 delivery. Discount feature'ın doğruluğu tek endpoint'in başarılı olmasından daha geniştir.

Final rehearsal record application usage approval/ref, M04 baseline hashes, actual baseline commands/test identifiers, P01 reviewed BR, P02 source evidence, G2 exact file/command allowlist, P04 actual diff/new content, P05 TARGETED/FULL actual outputs, all 30 scenario evidence records, migration/concurrency final states, P06 review/corrections, AC-01–AC-24 outcomes, G4 decision, G5 authorization/commit evidence, remaining risks ve M06 handoff durumunu içermelidir. PowerPoint visual acceptance ayrı kaydedilir.

**Mevcut durum:** Altı modül materyalinin içerik geliştirmesi ve GitHub entegrasyonu tamamlanmıştır. PowerPoint package integrity doğrulanmıştır; visual acceptance beklemektedir. Actual M04 handoff, application usage permission, baseline tests, discount implementation, migration/downgrade safety, concurrency, quality gates, G4/G5 decisions, rehearsal fallback ve M06 committed baseline henüz doğrulanmamıştır. Bu doküman geliştirilirken application repository değiştirilmez. Content closure actual technical rehearsal veya M06 handoff acceptance değildir.
