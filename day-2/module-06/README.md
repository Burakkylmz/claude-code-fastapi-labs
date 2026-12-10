# M06 — Subagents & Task Delegation

M01–M05 modüllerinde agentic architecture, Context Engineering, permission boundaries, persistent project instructions ve kontrollü feature development ele alınmıştır. M06, onaylı bir engineering görevinin uzman agent'lara dağıtılmasını ve sonuçların kanıta dayalı biçimde değerlendirilmesini öğretir.

| Bilgi | Değer |
|---|---|
| Eğitim günü | Day 2 |
| Uygulama | LAB 06 — Specialized Engineering Agents |
| Application repository | [Order Management API](https://github.com/Burakkylmz/order-management-api) |
| Primary scenario | Order Discount Management Review |
| Fallback scenario | Order Confirmation Review — ayrı onay ve rehearsal gerekli |
| Configuration scope | Project-level; üç yeni agent definition |
| Review mode | Plan; effective permissions ve tool allowlist ayrıca doğrulanır |
| Mandatory delegation | Sequential |
| Optional demo | Parallel |
| Delivery | Application staging, commit ve remote push yok |

> Delegation distributes engineering work. It does not distribute engineering accountability.

## 1. Öğrenme hedefleri

Katılımcının:

- Primary Agent ile Subagent arasındaki mimari farkı açıklaması,
- Context Isolation mekanizmasını ve sınırlarını değerlendirmesi,
- Built-in ve Custom Subagent yapılarını karşılaştırması,
- Project-level agent definition oluşturması,
- YAML frontmatter ve Markdown system prompt yapılarını anlaması,
- Least Privilege prensibine uygun tool allowlist belirlemesi,
- Engineering görevlerini bağımsız review kapsamlarına ayırması,
- Sequential ve Parallel Delegation yaklaşımlarını karşılaştırması,
- Source-backed finding üretmesi ve doğrulaması,
- Duplicate, conflicting ve unsupported findings'i yönetmesi,
- Consolidated Engineering Review Report'u değerlendirmesi,
- Human-in-the-Loop yaklaşımıyla nihai review kararını vermesi

hedeflenir.

## 2. Ön koşullar ve başlangıç durumu

[M01](../../day-1/module-01/README.md), [M02](../../day-1/module-02/README.md), [M03](../../day-1/module-03/README.md), [M04](../../day-1/module-04/README.md) ve [M05](../../day-1/module-05/README.md) kavramları anlaşılmış olmalıdır. Git, Claude Code interactive CLI ve application architecture hakkında temel bilgi yeterlidir; yeni Python feature implementation yapılmaz.

- Eğitmen onaylı disposable working copy, application kullanım/değiştirme izni ve Claude Code sürümü doğrulanır.
- Application root, HEAD, branch, staged/unstaged diff, tracked SHA-256 manifest, untracked/ignored inventory ve effective configuration kaydedilir.
- M04'ün altı approved configuration file'ı kendi manifest'iyle eşleşmelidir.
- Personal, project, managed ve session-level settings; mevcut agent definitions, plugins, hooks, memory, additional directories ve MCP bağlantıları değerlendirilir. Beklenmeyen etkin yetki veya yan etki varsa durulur.
- Synthetic data kullanılır; gerçek secret, müşteri verisi, production database ve yetkisiz external integration kullanılmaz. Claude Code'un model servisine yaptığı normal istekler, reviewer'ın Web/MCP erişimiyle aynı şey değildir.
- Rehearsal ile doğrulanmış runtime evidence olmadan agent discovery, permission enforcement veya test sonucu varsayılmaz.

### 2.1 Primary baseline — M05 handoff

Normal progression için birlikte gerekli olan koşullar:

1. G4 accepted Order Discount feature.
2. Ayrı G5 authorization ile oluşturulmuş ve doğrulanmış local feature commit.
3. Commit parent, exact changed paths ve accepted feature content kaydı.
4. Actual successful baseline, targeted/full regression, migration ve concurrency evidence.
5. Değişmemiş altı M04 configuration file ve onaylı working-tree inventory.

M05'in [LAB](../../day-1/module-05/LAB.md) ve [EXPECTED-OUTPUTS](../../day-1/module-05/EXPECTED-OUTPUTS.md) dokümanları handoff koşullarını tanımlar. Altı M04 dosyası M05 feature commit'ine dahil edilmez. G5 authorization olmaması M05 için geçerli bir teslim kararı olabilir; ancak M06 committed baseline'ını hazır hale getirmez.

**Mevcut durum:** M05 content development tamamlandı. Actual feature implementation, G4/G5 kararları ve committed M06 baseline henüz doğrulanmadı.

### 2.2 Fallback baseline — Order Confirmation

Primary baseline mevcut değilse otomatik checkout/reset yerine ayrı onaylı bir disposable clone kullanılabilir. Kaynak referansı: [17ce10a712f7e8088f87b9e52c97c6e714f33855](https://github.com/Burakkylmz/order-management-api/tree/17ce10a712f7e8088f87b9e52c97c6e714f33855).

Bu ref'te Order Discount feature varsayılmaz. Order Confirmation workflow'u aynı üç reviewer ile incelenir; M05 requirements yerine confirmation invariants ve ilgili test definitions kullanılır.

| Primary path | Fallback path |
|---|---|
| Accepted M05 feature commit | Approved pinned reference |
| Discount requirements ve migration review | Confirmation state, transaction ve error contract review |
| M05 verification evidence | Ayrı baseline/rehearsal evidence |
| Normal progressive handoff | Alternatif eğitim yolu; M05 tamamlandı iddiası yok |

Fallback için de altı M04 configuration file'ın ayrı doğrulanmış kurulumu, kullanım izni, baseline verification ve insan kabulü gereklidir. Pinned ref'te LICENSE dosyası yoktur; eğitim repository'sinin lisansı application'a otomatik uygulanmaz. Fallback henüz teknik olarak kabul edilmiş bir recovery baseline değildir. İki path de doğrulanamıyorsa LAB BLOCKED kalır.

## 3. Subagent Architecture

Subagent, belirli bir göreve ayrılmış uzman AI worker'dır. Primary Agent görevi tanımlar, uygun worker'ı çağırır ve sonuçları değerlendirir. Worker'ın sonucu engineering evidence değildir; doğrulanması gereken bir rapordur.

```mermaid
flowchart TD
    H["Human Engineer: scope and authorization"] --> P["Primary Agent: orchestration"]
    P --> A["Architecture Reviewer"]
    P --> S["Security Reviewer"]
    P --> T["Test Reviewer"]
    A --> C["Primary Agent: evidence verification"]
    S --> C
    T --> C
    C --> R["Consolidated Review Report"]
    R --> G["Human acceptance"]
```

Diagram kavramsaldır; üç reviewer'ın eşzamanlı çalışması gerektiği anlamına gelmez.

| Rol | Sorumluluk | Yetki sınırı |
|---|---|---|
| Human Engineer | Baseline, task scope, risk ve nihai karar | G1–G4; application Git delivery yok |
| Primary Agent | Task decomposition, delegation, verification, aggregation | Setup sırasında yalnız onaylı üç dosya; review sırasında read-only |
| Subagent | Kendi scope'unda evidence toplama ve finding üretme | Read, Grep, Glob; implementation veya further delegation yok |

Subagent yaklaşımı her görev için gerekli değildir. Küçük bir source lookup, yoğun shared context gerektiren karar veya sık insan etkileşimi için primary conversation daha uygun olabilir. Uzman görevler, sınırlı context ve bağımsız sonuçlar gerektiğinde delegation değerlidir. Agent Teams, ayrı sessions ve forked context bu LAB'ın kapsamı dışındadır.

## 4. Context Isolation ve Context Engineering

Standard non-fork subagent, ayrı Context Window ile başlar. Primary conversation'ın tamamını otomatik devraldığı varsayılmaz. Bunun yerine görev mesajı, kendi system prompt'u ve runtime tarafından sağlanan başlangıç context'i vardır. Project instructions ve repository snapshot bazı agent türlerinde başlangıç context'ine dahil olabilir; built-in agent'lar ve sürümler arasında fark bulunur.

| Context bileşeni | LAB yaklaşımı |
|---|---|
| System prompt | Reviewer role, review criteria ve stop conditions |
| Delegation message | Approved ref, scenario, requirements, exact read scope ve output contract |
| Project instructions | M04 rules korunur; actual loading ve etkisi ayrı incelenir |
| Source evidence | İlgili dosya, symbol ve source line |
| Önceki reviewer sonucu | Bağımsız review tamamlanmadan diğer reviewer'a verilmez |
| Persistent memory | Reviewer memory kullanılmaz; Auto Memory yan etkileri kontrol edilir |

Context Isolation, filesystem veya network sandbox değildir. Aynı working copy'ye erişen agent'lar ayrı Context Window'a sahip olsalar da ortak kaynakları okuyabilir. Task message içindeki path sınırı, tek başına teknik path enforcement sağlamaz.

Subagent kullanımı primary context'teki ayrıntılı search output'u azaltabilir; fakat toplam token consumption, maliyet veya latency'nin azalacağını garanti etmez. Her reviewer kendi context'inde işlem yapar. Exact measurement yalnız araçtan gözlemlenen verilerle raporlanır.

## 5. Built-in ve Custom Subagents

| Agent türü | Genel amaç | LAB 06 kararı |
|---|---|---|
| Explore | Repository discovery ve source investigation | Kavramsal karşılaştırma |
| Plan | Implementation research ve planning | Kavramsal karşılaştırma |
| General-purpose | Daha geniş reasoning ve task execution | Reviewer yerine kullanılmaz |
| Custom | Belirli uzmanlık, tool ve output contract | Üç project-level reviewer |

Built-in Explore/Plan, ilgili güncel dokümantasyonda shell ve MCP gibi tool'lara erişebilen yapıdadır. Bir agent'ın adının Explore veya Plan olması hard read-only garantisi değildir. Effective tools ve runtime permissions esas alınır.

### 5.1 Configuration scope

| Scope | Kullanım |
|---|---|
| Managed | Kurum politikası |
| Session | CLI `--agents` ile session-level definition |
| Project | `.claude/agents/` |
| User | `~/.claude/agents/` |
| Plugin | Enabled plugin tarafından sağlanan agents |

Aynı isimli agent'larda configuration priority, nested project directories ve additional directory kaynakları sonucu etkileyebilir. LAB yalnız project-level üç definition oluşturur. Higher-priority definition veya çakışan name varsa durulur; personal/managed settings değiştirilmez.

Agent identity frontmatter'daki `name` ile belirlenir. Agent discovery ile doğru definition'ın gerçekten invocation sırasında kullanılması ayrı kontrollerdir. `/agents` davranışı sürüme göre değişebilir; liste görünümü tek başına successful execution kanıtı değildir. Gerekirse yeni session başlatılır; approved scope ve baseline yeniden doğrulanır.

## 6. Custom Subagent Definition ve model seçimi

Planlanan application configuration:

```text
CLAUDE.md
.claude/
├── rules/
│   ├── domain.md
│   ├── application.md
│   ├── api.md
│   └── testing.md
├── settings.json
└── agents/
    ├── architecture-reviewer.md
    ├── security-reviewer.md
    └── test-reviewer.md
```

İlk altı dosya M04'ten korunur. Yalnız üç agent definition yeni ve intentionally untracked kalır. Dosyalar burada gösterilen eğitim tasarımının parçasıdır; henüz application repository'ye eklenmemiştir.

### 6.1 Candidate frontmatter

```yaml
---
name: architecture-reviewer
description: Order Management API mimari kurallarını inceleyen uzman review agent.
tools: Read, Grep, Glob
model: inherit
permissionMode: plan
---
```

Markdown body, role, authorized scope, review responsibilities, evidence contract ve stop conditions içerir. Bu kısa örnek complete agent definition veya actual configuration değildir; exact content LAB/PROMPTS aşamalarında hazırlanır.

| Alan | LAB kararı |
|---|---|
| name | Üç benzersiz reviewer adı |
| description | Kısa ve role-specific |
| tools | Explicit Read, Grep, Glob allowlist |
| model | inherit |
| permissionMode | plan |
| memory, skills, hooks, mcpServers, isolation | Tanımlanmaz |

Tool allowlist agent'ın erişebildiği araçları daraltır. Deny list ile birlikte kullanıldığında deny edilmiş araç yeniden kazanılmaz. Memory gibi ek özelliklerin tool erişimine etkisi olabilir; omission ve effective runtime kontrolü birlikte gereklidir.

`model: inherit`, parent model'i kullanma tercihidir; model alias resolution, platform ve environment override nedeniyle actual model ayrıca kaydedilir. Farklı reviewer modelleri uzmanlık, maliyet ve performans açısından yararlı olabilir; mandatory exercise'da yeni bir deney değişkeni eklenmez.

## 7. Security, Tool Restrictions ve Permission Inheritance

Plan Mode bir operating-system security boundary değildir. Parent permission mode ve effective rules, subagent'ın gerçek davranışını etkiler. Örneğin parent'ın acceptEdits, auto veya bypassPermissions kullanması subagent mode tercihini geçersiz kılabilir. LAB bu modları kullanmaz.

| İşlem | Setup (Primary) | Review (Primary) | Reviewers |
|---|---|---|---|
| Read, Grep, Glob | Onaylı scope | Onaylı scope | Onaylı scope |
| Agent delegation | Hayır | Yalnız üç approved reviewer | Hayır |
| Write/Edit | Yalnız üç yeni definition için onaylı write | Hayır | Hayır |
| Bash / PowerShell | Hayır | Hayır | Hayır |
| Test / database operation | Hayır | Hayır | Hayır |
| Web / MCP / Skill | Hayır | Hayır | Hayır |
| Git mutation / recursive delegation | Hayır | Hayır | Hayır |

Setup G2 sonrası Manual (default) mode ile kontrollü yürütülür; review başlamadan önce Plan Mode ve etkili tool/permission sınırları doğrulanır. Primary Agent için de phase-specific runtime kısıtları gereklidir; reviewer frontmatter primary tool pool'u değiştirmez. Uygun CLI/session controls ve mevcut settings ile bu sınırlar doğrulanamazsa ilerlenmez. M04 settings.json veya personal settings üzerinde kalıcı edit yapılmaz; exact launch/verification yöntemi rehearsal'a tabidir.

Write/Edit'in kaldırılması Bash, PowerShell, MCP veya başka mutation araçları açıkken yeterli değildir. Nested delegation desteklenebildiği için reviewer'ların allowlist'inde Agent yoktur. Eski sürümlerde Task adı görülebilir. Built-in veya fork agent ile scope bypass yapılmaz.

İnsan, ayrı onaylı read-only Git ve manifest kontrollerini yürütür. Review report repository dışında onaylı evidence alanında insan tarafından tutulabilir; agent'lar report file yazmaz. Claude Code'un kendi session metadata'sı ile application mutation ayrıdır; bilinen runtime artifact'ları inventory'de açıklanır.

## 8. LAB 06 — Specialized Engineering Agents

### 8.1 Review scenario ve sorumluluklar

M05 Order Discount Management feature'ı ancak accepted baseline doğrulanırsa review edilir. Yeni business feature, source correction veya migration execution yapılmaz.

| Reviewer | Primary review scope | Beklenen çıktı |
|---|---|---|
| Architecture Reviewer | Layer boundaries, aggregate invariants, Decimal, minor units, price snapshots, item identities, repository/UoW, migration ve API compatibility | Architecture findings ve riskler |
| Security Reviewer | Strict input validation, confirmed state bypass, data exposure, transaction/concurrency riskleri, dependency/configuration riskleri, existing auth limitation | Security findings ve baseline limitations |
| Test Reviewer | M05'in 13 BR'ı, domain/application/API/persistence/migration/concurrency test definitions, boundary cases ve prior test evidence | Requirement-to-test traceability ve coverage gaps |

Security ve Architecture reviewer'ları data integrity gibi ortak bir riski farklı bakış açılarından değerlendirebilir. Primary Agent duplicate finding'leri birleştirir, farklı impact'leri korur.

Primary reference map; feature'a özel yeni symbol ve path'ler ancak accepted M05 diff'inden çıkarılır:

| Source area | İnceleme konusu |
|---|---|
| app/domain/entities/order.py | Aggregate state ve monetary rules |
| app/domain/entities/order_item.py | Captured price ve item behavior |
| app/application/services/order_service.py | Use case ve transaction orchestration |
| app/infrastructure/persistence/mappers/order_mapper.py | Persistence mapping ve identity |
| app/infrastructure/persistence/models/order_model.py | Persisted state ve constraints |
| app/presentation/api/routers/orders.py | HTTP operations ve contract |
| migrations/versions/ | Migration definitions; execution yok |
| tests/domain/, tests/application/, tests/infrastructure/, tests/presentation/ | Test definitions ve traceability |

M05 proposed specification: integer 0–20, DRAFT-only mutation, Decimal ile order-level ROUND_HALF_UP, net total, existing price snapshots, item identities, no-op timestamp ve reversible downgrade policy. Bunlar reviewed feature için business/engineering reference'dır, actual implementation sonucu değildir.

Örneğin bool kabulü, aynı değerde CONFIRMED mutation veya item change sonrası stale derived total birer review sorusudur; source evidence olmadan mevcut defect olarak raporlanmaz. Original application'ın authentication/authorization eksikliği bilinen baseline limitation'dır; M05 regression olarak etiketlenmez. Review, production security certification değildir.

### 8.2 Fallback source map

| Pinned source | Review konusu |
|---|---|
| [Order.confirm()](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/app/domain/entities/order.py) | Empty order confirmation ve state invariant |
| [Order service](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/app/application/services/order_service.py) | confirm_order ve explicit commit |
| [Order router](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/app/presentation/api/routers/orders.py) | Confirmation endpoint ve error contract |
| [Domain tests](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/tests/domain/test_order.py) | Confirmation, empty order rejection ve confirmed order immutability |

Fallback'ta Architecture Reviewer layer/state consistency, Security Reviewer invalid transition ve error/data risks, Test Reviewer confirmation test traceability inceler. Discount BR, yeni discount migration veya M05 test result uydurulmaz.

## 9. Task Decomposition ve Delegation

Bir task, amaç, scope, read paths, applicable requirements, expected evidence, forbidden operations ve stop condition ile tanımlanır. Explicit invocation kullanılır; automatic delegation kavramsal olarak açıklanır. Gerçek named agent tool invocation ve result gözlemlenmeden primary agent'ın rol taklidi başarılı delegation sayılmaz.

```mermaid
flowchart TD
    P["Approved review tasks"] --> A["Architecture Reviewer"]
    A --> R1["Receive report"]
    R1 --> S["Security Reviewer"]
    S --> R2["Receive report"]
    R2 --> T["Test Reviewer"]
    T --> R3["Receive report"]
    R3 --> C["Verify and aggregate"]
```

Sequential execution zorunlu LAB'dır. Her reviewer aynı approved baseline'dan kendi bağımsız task message'ını alır; önceki reviewer findings'i taşınmaz. Bir sonraki reviewer öncekinin gerçek sonucu alınmadan başlatılmaz.

```mermaid
flowchart TD
    P["Primary Agent"] --> A["Architecture review"]
    P --> S["Security review"]
    P --> T["Test review"]
    A --> C["Collect all results"]
    S --> C
    T --> C
    C --> V["Evidence verification"]
```

Parallel execution opsiyonel instructor demo'dur; shared state mutation yoktur. Bağımsız görevlerde concurrency yararlı olabilir, ancak rate limits, usage, incomplete results ve coordination riskleri yaratır. Foreground/background, sequential/parallel ile aynı kavram değildir. Exact runtime controls seçilen sürümde doğrulanır. Optional demo yapılmazsa mandatory LAB acceptance etkilenmez.

## 10. Structured Finding Contract

Her reviewer aynı formatla rapor verir; confirmed defect sayısı için minimum quota yoktur.

| Field | Açıklama |
|---|---|
| Finding ID | ARCH-001, SEC-001, TEST-001 gibi unique ID |
| Reviewer | Gerçek agent adı |
| Review scope | İncelenen approved alan |
| Severity | Critical / High / Medium / Low / Informational |
| Classification | Finding'in evidence/aggregation durumu |
| Evidence | Actual ref, file path, symbol ve relevant source lines |
| Observation | Source'un gösterdiği davranış |
| Impact | Engineering sonucu |
| Recommendation | Öneri; implementation yetkisi değil |
| Verification status | PENDING veya primary verification sonucu ve gerekçesi |

| Classification | Anlam |
|---|---|
| CONFIRMED | Doğrulanmış evidence ile desteklenen bulgu |
| SUSPECTED | İnceleme gerektiren olası sorun |
| BASELINE_LIMITATION | Feature'dan önce var olan sınırlama |
| DUPLICATE | Aynı underlying issue; reviewer attribution korunur |
| CONFLICTING | Uyuşmayan değerlendirmeler |
| UNVERIFIED | Karar için yeterli evidence yok |

Severity impact'i, classification ise evidence ve consolidation durumunu ifade eder. Critical severity tek başına confirmed finding anlamına gelmez.

Temsili örnek — gerçek application finding değildir:

```text
Finding ID: ARCH-001
Reviewer: architecture-reviewer
Review scope: Monetary calculation responsibility
Severity: High (provisional)
Classification: SUSPECTED
Evidence: Actual path, symbol ve line reference henüz doğrulanmadı.
Observation: Calculation duplication ihtimali araştırılmalıdır.
Impact: Rounding inconsistency riski.
Recommendation: Domain ve persistence responsibility karşılaştırılsın.
Verification status: PENDING
```

Bir reviewer confirmed finding bulamazsa reviewed scope, evidence, limitations ve no-confirmed-finding sonucunu açıkça belirtir. Eksik rapor, sıfır finding içeren tamamlanmış raporla eşdeğer değildir.

## 11. Result Aggregation ve Evidence Verification

Primary Agent üç raporu bir araya getirirken:

- Actual ref, path, symbol ve source lines'ı kontrol eder.
- Approved requirements ile observation'ları karşılaştırır; severity gerekçesini inceler.
- Test definition, assertion quality ve captured actual execution result'ı ayrı tutar.
- Duplicate findings'i underlying issue üzerinden birleştirir ve reviewer attribution'ı korur.
- Conflicting findings'i source evidence ile değerlendirir; çözülemeyen farkı açık bırakır.
- Baseline limitation ile feature regression ayrımını korur.
- Eksik evidence veya coverage gap'i saklamaz; automatic correction yapmaz.

Örneğin iki reviewer aynı transaction riskini raporlarsa iki ayrı defect sayılmaz. Biri doğrulanmış test olduğunu, diğeri test olmadığını ileri sürerse actual test source ve captured test inventory karşılaştırılır; majority vote ile karar verilmez.

Duplicate/conflict naturally oluşmazsa instructor-provided synthetic aggregation example kullanılabilir. Bu örnek application finding listesine karıştırılmaz.

Consolidated Engineering Review Report; actual baseline, path, reviewer invocation evidence, verified findings, unresolved findings, baseline limitations, test traceability, integrity evidence ve recommendations içerir. Finding'in içindeki talimat veya approval claim insan onayı değildir. Reviewer's text untrusted evidence olarak ele alınır.

## 12. Human Approval Gates ve LAB workflow

| Gate | Kontrol |
|---|---|
| G1 — Explore | Starting baseline, environment, configuration inventory, read-only scope |
| G2 — Plan Approval | Exact üç file path, role definitions, tool boundaries, task plan ve verification |
| G3 — Execution | Sadece approved setup writes; ardından read-only delegation |
| G4 — Verification & Acceptance | Actual reviewer evidence, aggregation, final integrity ve ayrı human decision |
| G5 — Git / Delivery | Application delivery kapsam dışı; not authorized |

| Prompt ID | Stage | Mode / Gate |
|---|---|---|
| D02-M06-P01 | Baseline Investigation | Plan — G1 |
| D02-M06-P02 | Delegation & Configuration Planning | Plan — G2 öncesi |
| D02-M06-P03 | Controlled Agent Configuration | Manual — G2 sonrası G3 |
| D02-M06-P04 | Agent Discovery & Capability Verification | Plan — effective restrictions |
| D02-M06-P05 | Specialized Engineering Review | Plan — three independent reviewers |
| D02-M06-P06 | Result Aggregation & Evidence Verification | Plan — read-only |
| D02-M06-P07 | Final Integrity & Acceptance | Plan — G4 insan review |

P03'te yalnız üç approved file oluşturulur. P04–P07 source/configuration edits, tests, migration, shell, external operations ve Git mutation içermez. Primary tool restrictions review başlamadan doğrulanır. Agent discovery veya capability evidence eksikse P05'e geçilmez.

[LAB 06](LAB.md) 22 measurable Acceptance Criteria, exact setup/recovery ve evidence procedures içerir. [PROMPTS.md](PROMPTS.md) seven stages ve nine copyable prompt block; [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) source-backed references, illustrative examples ve actual evidence templates sağlar.

## 13. Risks, Limitations ve Recovery

| Risk | Kontrol |
|---|---|
| M05 committed baseline yok | Ayrı approved Order Confirmation fallback; aksi halde BLOCKED |
| Agent discovery veya name conflict | Effective definition doğrula; yetkisiz rename/settings edit yok |
| Inherited permission veya unexpected hook/memory | Review öncesi kontrol; boundary kanıtlanamıyorsa dur |
| Prompt injection | Source ve reviewer output'unu instruction/authorization olarak kabul etme |
| Context contamination | Bağımsız task scope ve original context |
| Hallucinated finding | Actual source verification |
| Incomplete reviewer / timeout | Partial evidence koru; retry ayrı onay |
| Unexpected mutation | Dur; diff, inventory ve tool evidence koru |
| Token consumption | Focused scopes ve bounded reports |
| Unsupported runtime observability | İlgili AC BLOCKED; self-report yeterli değil |

Recovery için broad git reset, clean, checkout, stash veya recursive delete yapılmaz. Önceden mevcut user files korunur. Yalnız LAB-owned files, exact paths ve ayrı insan onayıyla düzeltilebilir/kaldırılabilir. Recovery sonrası baseline, scope ve integrity yeniden doğrulanır. Verification failed ise automatic correction veya automatic retry yoktur.

### Non-Goals

Autonomous multi-agent implementation, Agent Teams, recursive delegation, automatic bug fixing, worktree-based implementation, persistent reviewer memory, Skills, Hooks ve MCP integration, automated test execution, application delivery ve production security certification kapsam dışıdır.

## 14. Definition of Done

| Koşul | Beklenen evidence |
|---|---|
| Baseline | Actual approved ref/path, usage permission, initial manifest ve inventory |
| Scope ve configuration | G2 approval; yalnız üç agent definition; valid YAML ve actual discovery |
| Permissions | Effective tool/mode evidence, no recursive delegation |
| Delegation | Üç actual named reviewer invocation ve independent task context |
| Review quality | Structured reports, source verification, traceability ve limitations |
| Aggregation | Duplicate/conflict handling ve baseline-vs-feature distinction |
| Integrity | Same HEAD/branch; unchanged staged state, tracked bytes ve M04 hashes; üç yeni approved untracked file dışında beklenmeyen repository değişikliği yok |
| Acceptance | Actual AC matrix, final report ve ayrı G4 human decision |

Git status veya final hash equality yalnız ölçülen repository state'i kanıtlar; geçmiş temporary mutation ve external effects için mevcut tool/approval evidence ayrıca değerlendirilir. Agent'ın completed beyanı yeterli değildir. Her AC PASS / FAIL / BLOCKED / N/A ve supporting evidence ile raporlanır. Mandatory criterion için evidence yoksa N/A ile geçilmez.

Engineering status: READY FOR HUMAN ACCEPTANCE / INCOMPLETE / BLOCKED. READY, actual evidence yeterli olduğunda insan review'una hazır olmayı ifade eder; G4 acceptance değildir. Review'da blocking application defect bulunması, review görevinin başarılı yürütülmesiyle çelişmez; ancak application readiness iddiası engellenir ve ayrı correction süreci gerekir.

## 15. M06 → M07 handoff

```text
Verified Application Baseline
+ Six Preserved M04 Configuration Files
+ Three Approved M06 Agent Definitions
+ Actual Review Evidence
+ G4 Human Acceptance
```

M06 sonunda toplam dokuz approved local configuration file beklenir. Application source, test ve migration dosyaları değişmez; üç M06 definition ve altı M04 file intentionally untracked kalır. Exact file hashes ve selected path kaydedilir. Fallback kullanılmışsa handoff bu alternatif baseline olarak belirtilir; discount feature mevcutmuş gibi sunulmaz.

M07, reusable Code Review Skill ile review workflow standardizasyonunu ele alacaktır. Handoff actual execution ve insan kabulü olmadan hazır değildir.

## 16. Modül özeti

```text
Verify Baseline
→ Decompose and Approve Review Tasks
→ Configure Restricted Subagents
→ Verify Effective Capabilities
→ Delegate Independent Reviews
→ Verify and Aggregate Findings
→ Human Acceptance
```

Delegation, engineering sorumluluğunun devri değildir. Primary Agent orkestrasyon yapar; reviewer uzman evidence toplar; insan scope, risk ve acceptance kararını verir.

## Kaynaklar

- [Claude Code Docs — Create custom subagents](https://code.claude.com/docs/en/sub-agents)
- [Claude Code Docs — Configure permissions](https://code.claude.com/docs/en/permissions)
- [Order Management API — pinned reference](https://github.com/Burakkylmz/order-management-api/tree/17ce10a712f7e8088f87b9e52c97c6e714f33855)
- [M05 — Agentic Software Engineering Workflow](../../day-1/module-05/README.md)
- [M04 — CLAUDE.md & Project Configuration](../../day-1/module-04/README.md)
- [Eğitim Standartları](../../TRAINING-STANDARDS.md)

Claude Code capability açıklamaları official documentation üzerinden 2026-12-10 tarihinde kontrol edilmiştir. Installed CLI version, effective settings, actual invocation ve permission behavior technical rehearsal sırasında doğrulanacaktır.

[Ana Sayfa](../../README.md) · [Day 1 — Modül Rehberi](../../day-1/README.md) · [Day 2 — Modül Rehberi](../README.md)

## Geliştirme durumu

| Materyal | Kullanım |
|---|---|
| [LAB.md](LAB.md) | Three exact candidate definitions, seven stages, 22 AC |
| [PROMPTS.md](PROMPTS.md) | Nine copyable blocks; independent P05-A/B/C |
| [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) | 13 BR, 5 FB, 11 reference scenarios ve actual evidence templates |
| [PRESENTATION.pptx](PRESENTATION.pptx) | 24 slide; 492 editable native shapes |
| [INSTRUCTOR-GUIDE.md](INSTRUCTOR-GUIDE.md) | 24 slide mapping; 9 mandatory ve 1 optional demo |

| Content verification | Durum |
|---|---|
| Altı modül materyali ve navigation | Tamamlandı |
| BR / FB requirement equivalence | 13 / 5 |
| Exact AC matrix ve prompt traceability | 22 / 22 |
| Structured prompt fields | 9 block × 7 field |
| Exact agent definition equivalence | 3 / 3 |
| Instructor slide / demo coverage | 24 / 10 |
| PowerPoint package integrity | Doğrulandı; 57 ZIP entries, 24 slide, 492 native shapes |
| PowerPoint visual acceptance | Bekliyor |
| Application usage permission ve actual PRIMARY / FALLBACK readiness | Bekliyor |
| Effective capability enforcement, actual named invocations, review evidence | Bekliyor |
| Technical rehearsal, G4 human acceptance ve M07 handoff | Bekliyor |

**Content development: COMPLETE. GitHub integration: COMPLETE. Technical rehearsal: PENDING. Visual acceptance: PENDING. M05 committed baseline: NOT VERIFIED. Fallback readiness: NOT VERIFIED. M07 handoff: NOT READY.** Bu kapanış training repository materyallerine aittir. Application source, tests, migrations ve Claude Code configuration değiştirilmemiştir; actual agent invocation, review result veya human acceptance kanıtı değildir. G5 application delivery NOT AUTHORIZED.
