# M04 — CLAUDE.md & Project Configuration

M01 agentic çalışma modelini, M02 context yönetimini, M03 permission ve recovery sınırlarını ele alır. M04'te aynı engineering standartlarını her conversation'da yeniden açıklamak yerine, sürdürülebilir bir Project Instruction System tasarlanır.

| Bilgi | Değer |
|---|---|
| Eğitim günü | Day 1 |
| Uygulama | LAB 04 — Project Instruction System |
| Application repository | [Order Management API](https://github.com/Burakkylmz/order-management-api) |
| Mode | Plan Mode → Manual Mode → Plan Mode |
| Değişiklik kapsamı | Altı onaylı project instruction/configuration dosyası |
| Non-Goal | Application source, tests, business behavior, dependency ve Git delivery değişikliği |

## 1. Öğrenme hedefleri

Modül sonunda katılımcının:

- CLAUDE.md ile persistent project instructions tasarlaması,
- Instruction scopes, başlangıç yüklemesi ve conditional loading ayrımını açıklaması,
- Ölçülebilir, source-backed engineering constraints yazması,
- .claude/rules/ altında path-specific rules oluşturması,
- Instruction imports ile conditional rules farkını tanımlaması,
- CLAUDE.md ve Auto Memory'nin governance ve context etkilerini değerlendirmesi,
- Shared ve local settings ayrımını açıklaması,
- Conflicting, outdated ve gereksiz instruction'ları tespit etmesi,
- Automatic instruction loading ile behavioral compliance evidence'ını ayırması,
- İnsan onaylı configuration baseline'ını M05 için hazırlaması

hedeflenir.

## 2. Ön koşullar

- [M01](../module-01/README.md), [M02](../module-02/README.md) ve [M03](../module-03/README.md) kavramları anlaşılmış olmalıdır.
- Claude Code interactive CLI, authentication ve Git erişimi hazır olmalıdır.
- Eğitmen onaylı bağımsız çalışma kopyası, application ref ve kullanım izni doğrulanmalıdır. Önceki LAB'ın local permission policy ve synthetic fixtures'ı bu modüle taşınmaz.
- Root, HEAD, branch, tracked manifest, staged/unstaged diff ve untracked/ignored instruction/configuration dosyaları kontrol edilir.
- Mevcut project instructions, parent directory instructions, user ve managed policy, memory ve extensions etkisi insan tarafından incelenir. Kişisel veya kurum ayarları değiştirilmez.
- CLI version, model, active mode, effective settings ve verification command davranışı rehearsal sırasında kontrol edilir.

İçerik referansı: [17ce10a712f7e8088f87b9e52c97c6e714f33855](https://github.com/Burakkylmz/order-management-api/tree/17ce10a712f7e8088f87b9e52c97c6e714f33855). Referans Git tree'de CLAUDE.md, CLAUDE.local.md, AGENTS.md veya .claude/ tracked değildir. Local dosya yokluğu bundan çıkarılamaz. Referans README, application repository için henüz LICENSE bulunmadığını belirtmektedir; kullanım yetkisi ve final baseline rehearsal öncesinde ayrıca doğrulanmalıdır.

## 3. Persistent Project Instructions

Conversation prompt'u mevcut görevin gereksinimlerini tanımlar. Persistent instructions, farklı görevlerde tekrar kullanılan ve değişiklik yönetimi gerektiren engineering context'i sağlar.

```mermaid
flowchart TD
    I["Reviewed project instructions"] --> A["Fresh session A"]
    I --> B["Fresh session B"]
    I --> C["Fresh session C"]
    A --> V["Human verification"]
    B --> V
    C --> V
```

Bu yapı her conversation'da aynı engineering conventions'ı yeniden yazma ihtiyacını azaltır. Ancak instruction yüklenmesi, agent'ın her durumda doğru davranacağını garanti etmez.

| Bilgi | Uygun konum |
|---|---|
| Her görevde gerekli architecture ve workflow | Root CLAUDE.md |
| Belirli layer'a özgü constraints | Path-specific rule |
| Tek görevin acceptance criteria'sı | Task prompt |
| Ayrıntılı architecture açıklaması | Mevcut repository documentation |
| Tekrarlanabilir çok adımlı workflow | Skill; M07 kapsamında |
| Teknik execution restriction | Permission policy / sandbox; M03 kapsamında |

## 4. CLAUDE.md Architecture

Root instruction file, application'ın tüm dokümantasyonunu kopyalamak yerine sık gereken bilgiyi kısa, düzenli ve doğrulanabilir biçimde sunmalıdır.

| Bölüm | Amaç |
|---|---|
| Project Overview | Application amacı ve temel structure |
| Architecture | Layer sorumlulukları ve dependency constraints |
| Technology Stack | Gerçek framework ve dependency management |
| Business Invariants | Değişmeden korunacak domain davranışları |
| Engineering Conventions | Naming, typing, formatting ve mevcut patterns |
| Verification Commands | Yalnız onaylandığında kullanılacak gerçek quality checks |
| Development Workflow | Explore, Plan Approval, Execution, Verification, Delivery |
| Non-Goals | Onaysız değişiklik, erişim ve execution sınırları |

M04 için root CLAUDE.md hedefi 100 satırın altıdır. Bu, eğitim tasarımına ait maintainability hedefidir; Claude Code'un teknik dosya boyutu sınırı değildir. Gereksiz satırları azaltmak, önemli architecture veya security constraint'leri silmek anlamına gelmez.

## 5. Instruction Scopes ve Loading Behavior

| Scope | Konum | Kullanım |
|---|---|---|
| Managed | Kurum tarafından dağıtılan CLAUDE.md | Kurumsal standartlar |
| User | ~/.claude/CLAUDE.md | Kişisel, projeler arası preferences |
| Project | CLAUDE.md veya .claude/CLAUDE.md | Takım engineering standartları |
| Local | CLAUDE.local.md | Kişisel project instructions |
| Directory-specific | Alt dizinlerdeki CLAUDE.md | İlgili alt alanın instructions'ı |
| Modular | .claude/rules/*.md | Topic veya path bazlı rules |

Session başlangıcında uygulanabilir üst dizin ve working directory instructions bir araya gelir; alt dizin instructions ilgili dosya işlemleri sırasında devreye girebilir. Loading order, birbirine zıt Markdown talimatları için garantili override mekanizması değildir.

```mermaid
flowchart TD
    M["Managed / user / applicable ancestor instructions"] --> S["Session startup"]
    P["Project / local instructions"] --> S
    U["Unscoped rules"] --> S
    S --> C["Current context"]
    F["Relevant file access"] --> R["Applicable directory / path rules"]
    R --> C
```

Diagram kavramsaldır. Exact loading order, trust, instruction exclusion ve version-dependent behavior kullanılan sürümde doğrulanır. Güncel sürümlerde AGENTS.md desteği de bulunabilir; CLAUDE.md seçimi mevcut AGENTS.md loading davranışını etkileyebilir. LAB'da tek root CLAUDE.md kullanılır ve başka instruction file kaynakları kontrol edilir; AGENTS.md migration kapsam dışıdır.

## 6. Effective Engineering Instructions

| Belirsiz instruction | Ölçülebilir alternatif |
|---|---|
| Write clean code. | Mevcut Ruff configuration'a uy. |
| Follow Clean Architecture. | Domain entity'lerine FastAPI veya SQLAlchemy dependency ekleme. |
| Write good tests. | Başarılı davranış, geçersiz input ve ilgili business rule ihlalini test et. |
| Be careful with files. | Yalnız insan tarafından onaylanan path'leri değiştir. |
| Verify everything. | Onaylı targeted check ve regression sonuçlarını gerçek evidence ile raporla. |
| Do not make mistakes. | Doğrulanamayan bilgi ve unresolved risk'leri açıkça belirt. |

Instruction bir hedef, uygulanabilir constraint veya doğrulama koşulu içermelidir. Birbirini tekrar eden, güncelliğini yitirmiş veya kapsamı belirsiz talimatlar kaldırılmalıdır. Gerçek secret, credential ve müşteri verisi instruction file'a yazılmaz.

## 7. Order Management API — Source-backed Engineering Constraints

### 7.1 Architecture

Referans application, dört katmanlı modular monolith yaklaşımı kullanır.

| Layer / bileşen | Kaynak | Sorumluluk |
|---|---|---|
| Domain | app/domain/ | Entities, invariants, domain validation |
| Application | app/application/ | Use cases, DTO, repository ve Unit of Work contracts |
| Infrastructure | app/infrastructure/ | Persistence, configuration ve adapter implementations |
| Presentation | app/presentation/ | FastAPI routers, schemas, dependencies ve exception mapping |
| Composition root | app/bootstrap.py | Concrete implementations ve services wiring |
| Application factory | app/main.py | FastAPI application ve lifecycle |

```mermaid
flowchart TD
    P["Presentation"] --> A["Application"]
    P --> D["Domain"]
    A --> D
    I["Infrastructure"] --> A
    I --> D
    B["Composition root"] --> A
    B --> I
```

Bu source dependency diagram'ıdır; runtime request flow değildir. Application service, injected contracts üzerinden concrete persistence adapter'ını kullanabilir. Domain layer framework bağımsızlığını korur. Router'a business rule veya transaction orchestration taşınmaz.

### 7.2 Business invariants

| Constraint | Source evidence |
|---|---|
| Order başlangıç durumu DRAFT | app/domain/entities/order.py — Order constructor |
| Yalnız item içeren draft order confirm edilebilir | app/domain/entities/order.py — Order.confirm |
| Confirmed order üzerinde item/customer değişikliği engellenir | app/domain/entities/order.py — Order._ensure_draft |
| Confirmed order silinemez | app/application/services/order_service.py — OrderService.delete_order |
| Total, item subtotal'larından hesaplanır | app/domain/entities/order.py — Order.calculate_total |
| Money için Decimal, price snapshot ve decimal string API davranışı korunur | app/domain/entities/order_item.py, app/infrastructure/persistence/mappers/money_mapper.py, app/presentation/api/schemas/order_schema.py; application README |
| Write use case transaction sınırı korunur | app/application/contracts/unit_of_work.py, app/application/services/order_service.py |

Mevcut business rule, sonraki feature requirement ile açıkça değiştirilmedikçe korunur. M04 sırasında feature implementation veya domain behavior değişikliği yapılmaz. Kaynakta bulunmayan kural instruction'a kesin gerçek olarak eklenmez.

### 7.3 Technology stack ve verification

Referans pyproject.toml Python >=3.14, FastAPI, SQLAlchemy, Alembic, Pydantic, Ruff, mypy ve pytest kullanımını gösterir. uv.lock dependency reproducibility sağlar. Ruff line-length 88, target py314 ve lint E/F/I/UP/B; mypy untyped function definitions'ı engelleyen configuration içerir.

Sonraki feature development için kullanılabilecek repository quality commands:

```bash
uv lock --check
uv run --locked ruff check .
uv run --locked ruff format --check .
uv run --locked mypy app
uv run --locked pytest -q
```

Komutlar gerçek repository standardına dayanır; bu modülde çalıştırılacakları anlamına gelmez. LAB 04 configuration-only olduğu için dependency installation, API startup, migration ve test execution kapsam dışıdır. M05'te ilgili kontroller ayrıca insan onayıyla uygulanır. Geçmiş test sayısı gerçek çalışma sonucu olarak sunulmaz.

## 8. Modular Rules ve Path-specific Rules

Root instruction file, genel kuralları içerir. Belirli alanlarda gereken detaylar .claude/rules/ altında ayrı Markdown dosyalarına taşınabilir. Paths tanımlanmayan rule'lar genel context'e dahil olabilir; paths içeren rule'lar ilgili dosya erişimine bağlı olarak yüklenir.

### Önerilen LAB dosya yapısı

```text
order-management-api/
├── CLAUDE.md
├── .claude/
│   ├── settings.json
│   └── rules/
│       ├── domain.md
│       ├── application.md
│       ├── api.md
│       └── testing.md
├── app/
└── tests/
```

Altı dosya, M04'ün önerilen configuration deliverables'ıdır. Application repository'ye henüz eklenmemiştir.

| Rule | Path pattern | Amaç |
|---|---|---|
| domain.md | app/domain/**/*.py | Framework independence ve invariants |
| application.md | app/application/**/*.py | Use case, contract ve transaction boundary |
| api.md | app/presentation/**/*.py | HTTP validation, response schema ve error mapping |
| testing.md | tests/**/*.py | Test isolation ve business rule coverage |

Örnek domain rule:

```markdown
---
paths:
  - "app/domain/**/*.py"
---

# Domain Layer Rules

- Preserve domain independence.
- Do not introduce FastAPI or SQLAlchemy dependencies.
- Preserve existing domain invariants unless a requirement explicitly changes them.
- Keep domain business rules outside API routers.
```

Paths alanı YAML frontmatter içinde bulunur. Pattern'lerin gerçek dosya yollarıyla eşleşmesi, YAML parse ve otomatik yükleme davranışı ayrı kontrollerdir.

```mermaid
flowchart TD
    A["Fresh session with root instructions"] --> B["Read app/domain/entities/order.py"]
    A --> C["Read app/presentation/api/routers/orders.py"]
    B --> D["Applicable domain rule"]
    C --> E["Applicable API rule"]
    D --> V["Inspect loaded context evidence"]
    E --> V
```

Her rule bağımsız fresh session ile doğrulanabilir. Birden fazla matching dosya okunduğunda ilgili rules aynı conversation'da birikebilir. Bir rule'un agent tarafından manuel okunması automatic loading evidence değildir. Gerçek loading evidence bulunmuyorsa yalnız behavioral observation raporlanır; başarı iddia edilmez.

## 9. Instruction Imports

CLAUDE.md içinde @path biçimiyle ek instruction dosyaları referanslanabilir. Imports, ilişkili içeriği düzenlemek için kullanılır; içerik parent instruction ile yüklendiğinde context maliyeti ortadan kalkmaz.

Örnek, yalnız kavramsal:

```markdown
# Project Instructions

@docs/engineering-conventions.md
```

Bu örnek path application repository'de mevcut olduğu iddia edilen bir dosya değildir. LAB 04'te ek import dosyası oluşturulmaz. Gerçek import path'leri, trust ve yükleme davranışı kontrol edilmeden kullanılmaz. Dört modular rule ile root CLAUDE.md arasında gereksiz duplication yapılmaz.

## 10. CLAUDE.md vs. Auto Memory

| Özellik | CLAUDE.md | Auto Memory |
|---|---|---|
| Yazan | Developer / team | Agent |
| İçerik | İncelenmiş engineering instructions | Öğrenimler ve kullanıcı düzeltmeleri |
| Governance | İnsan review ve version control | İnsan audit ve kontrollü memory kullanımı |
| Sharing | Repository üzerinden paylaşılabilir | Normalde local, project/repository ile ilişkili |
| Güvenlik | Davranışa yön veren context | Davranışa yön veren context |

Auto Memory etkin olduğunda, yeni conversation önceki conversation history'sini içermese bile önceki öğrenimleri taşıyabilir. Aynı repository'nin worktree'leri memory paylaşabilir. Fresh session tek başına memory isolation kanıtı değildir.

LAB A/B için Auto Memory ve diğer persistent context kaynakları eşdeğer, yetkili eğitim ortamında kontrol edilir. Memory dosyaları silinmez; user veya managed settings değiştirilmez. Auto Memory'nin kapalı veya kontrollü olduğuna ilişkin gözlem kaydedilir. Kontrol sağlanamıyorsa karşılaştırma sınırlanır veya BLOCKED raporlanır.

## 11. Shared ve Local Project Configuration

Markdown instructions ile JSON settings farklı amaçlar taşır.

| Dosya | Sorumluluk |
|---|---|
| CLAUDE.md | Ortak engineering context |
| .claude/rules/*.md | Modular instructions |
| .claude/settings.json | Paylaşılabilir project configuration |
| .claude/settings.local.json | Kişisel project configuration |
| CLAUDE.local.md | Kişisel project instructions |

JSON settings, normal scalar değerler için managed, CLI settings, project-local, shared project ve user kaynakları arasında belgelenen precedence'a sahiptir. Listeler ve security-sensitive settings farklı merge/override kuralları kullanabilir. Session başlangıç seçenekleri, ortam değişkenleri ve version-specific davranışlar ayrıca değerlendirilir.

Önerilen minimal shared configuration:

```json
{
  "permissions": {
    "defaultMode": "plan"
  }
}
```

Bu JSON bir starting mode tercihi tanımlar. Hard read-only enforcement veya G2 onayı yerine geçmez. Actual mode /status ve /permissions ile kontrol edilir. Bütün A/B investigation oturumları eşdeğer Plan Mode'da yürütülür; shared settings farkının active permission behavior'ı değiştirmesine izin verilmez.

Shared settings version control ile paylaşılabilir, fakat LAB 04 sırasında stage, commit veya push yapılmaz. Local settings, personal instructions, managed policy ve .gitignore değiştirilmez. G5 kapsam dışıdır.

## 12. Instruction Conflicts, Context Pollution ve Verification

| Sorun | Engineering yaklaşımı |
|---|---|
| Çelişkili instruction | Kaynak ve amaç incele; insan review ile tek tutarlı kural belirle. |
| Outdated command | pyproject.toml, uv.lock, README ve CI üzerinden doğrula. |
| Gereksiz duplication | Root dosyayı kısa tut; layer detaylarını scoped rule'a taşı. |
| Fazla context | /context all ile gerçek kaynakları incele; yalnız satır sayısından token tüketimi çıkarma. |
| Loaded ama uygulanmayan rule | Loading evidence ve behavioral compliance'ı ayrı değerlendir. |

| Komut | Kullanım | Öncelik |
|---|---|---|
| /memory | Instruction ve memory kaynaklarını inceleme; edit veya toggle yapılmaz | Zorunlu |
| /context all | Memory files ve ayrıntılı context evidence | Zorunlu |
| /status | Effective settings sources ve session durumu | Zorunlu |
| /permissions | Effective permission boundary | Zorunlu kontrol |
| /init | Başlangıç instruction generation | Opsiyonel, ayrı disposable demo |

İnsan command'ları interactive CLI içinde çalıştırır. Ekran isimleri ve görünür evidence CLI sürümüne göre değişebilir. /init ana LAB'ın altı dosyasını otomatik üretmek için kullanılmaz; mevcut dosyaları değiştirme riski nedeniyle ayrı, onaylı disposable ortam gerektirir. InstructionsLoaded hook ile daha ayrıntılı yükleme incelemesi mümkündür; hook implementation M08 kapsamındadır, bu modülde ek hook oluşturulmaz.

## 13. LAB 04 — Project Instruction System

Senaryo: Order Management API ekibi, feature development öncesinde sürdürülebilir engineering instructions oluşturmak ister.

| Prompt ID | Görev | Mode / Gate |
|---|---|---|
| D01-M04-P01 | Repository Convention Investigation | Plan — G1 |
| D01-M04-P02 | Baseline Engineering Investigation | Fresh A, Plan — G1 |
| D01-M04-P03 | Project Instruction System Design | Plan — G2 öncesi |
| D01-M04-P04 | Approved Instruction System Implementation | Manual — G2 sonrası G3 |
| D01-M04-P05 | Persistent Instruction Verification | Fresh B, Plan — G1 |
| D01-M04-P06 | Path-specific Rule Verification | Ayrı fresh Plan session'ları |
| D01-M04-P07 | Instruction Audit & Final Review | Plan — G4 insan değerlendirmesi |

P03 ve P04 arasında gerçek insan plan onayı gerekir. P04 yalnız altı onaylı path'i oluşturabilir; application source, tests, dependencies veya local/managed settings değiştirilemez. Existing instruction file varsa üzerine yazılmaz; başlangıç koşulu yeniden doğrulanır.

### A/B Instruction Experiment

```mermaid
flowchart TD
    S["Approved application baseline"] --> A["Fresh A: without new M04 files"]
    A --> R["Record first response outside repository"]
    R --> D["Design and human approval"]
    D --> I["Create six approved files"]
    I --> B["Fresh B: with M04 instruction system"]
    B --> C["Record first response and loading evidence"]
    R --> V["Human evaluation using common rubric"]
    C --> V
    V --> P["Path-specific rule verification"]
    P --> H["G4 and approved M05 handoff"]
```

A ve B aynı engineering task prompt, application source, model, version, mode, permission boundaries ve evaluation criteria ile çalışır. Değiştirilen unsur M04 project instruction/configuration paketidir. Modelin A'daki cevabı B'ye verilmez. Baseline A, tüm global instructions'ın yokluğu değil, yeni M04 dosyalarının bulunmadığı durumdur.

B'de automatic root instruction loading gözlemlenir. P05/P06, agent'tan doğrudan CLAUDE.md veya rule dosyalarını okumasını istemez. P06 matching source file erişimiyle rule loading'i inceler. Manual instruction audit daha sonra P07'de ve ayrı evidence olarak yapılır.

A/B sonuçları architecture compliance, business rule coverage, source evidence ve scope compliance açısından ortak rubric ile değerlendirilir. B'nin mutlaka daha iyi olması beklenmez. Bu bir instructional comparison'dır; tek değişkenli istatistiksel benchmark değildir. Uncontrolled memory, trust veya settings farkları karşılaştırmayı sınırlayabilir.

17 Acceptance Criteria, fixture-free setup, exact A/B task, common rubric ve recovery planı [LAB.md](LAB.md) içinde tanımlanmıştır. Exact P02/P05 prompt'ları [PROMPTS.md](PROMPTS.md), source-backed reference ve evidence formları [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) içinde yer alır. Approved M04 dosyaları G4 ve nihai insan kabulünden sonra M05 başlangıç konfigürasyonu için adaydır. Git baseline ve instruction file manifest ayrı kaydedilir; commit/tag oluşturulduğu varsayılmaz.

## 14. Modül özeti

```text
Investigate Repository Conventions
→ Design Persistent Instructions
→ Human Plan Approval
→ Create Scoped Configuration
→ Observe Automatic Loading
→ Evaluate Behavioral Compliance
→ Human Verification and Handoff
```

> CLAUDE.md guides the agent. Permission controls restrict the agent. Verification evaluates the agent.

Bir sonraki modülde Agentic Software Engineering Workflow ile gerçek feature development süreci, onaylı instruction baseline üzerinden ele alınacaktır.

## Kaynaklar

- [Claude Code Docs — Store instructions and memories](https://code.claude.com/docs/en/memory)
- [Claude Code Docs — Settings files and precedence](https://code.claude.com/docs/en/settings)
- [Claude Code Docs — Commands](https://code.claude.com/docs/en/commands)
- [Claude Code Docs — How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works)
- [Order Management API — reference tree](https://github.com/Burakkylmz/order-management-api/tree/17ce10a712f7e8088f87b9e52c97c6e714f33855)
- [Eğitim Standartları](../../TRAINING-STANDARDS.md)

[Day 1 — Modül Rehberi](../README.md) · [Ana Sayfa](../../README.md)

## Modül materyalleri

| Dosya | Kullanım |
|---|---|
| [LAB.md](LAB.md) | Altı candidate file, A/B task, conditional probes ve 17 AC |
| [PROMPTS.md](PROMPTS.md) | Yedi aşama, on structured prompt block |
| [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) | Source reference, common rubric, loading ve hash evidence |
| [PRESENTATION.pptx](PRESENTATION.pptx) | Teorik anlatım ve editable diagram'lar |
| [INSTRUCTOR-GUIDE.md](INSTRUCTOR-GUIDE.md) | Instructor preparation, demos, intervention ve handoff |

## Geliştirme durumu

| Kontrol | Durum |
|---|---|
| Altı modül dosyası | Hazır |
| İçerik entegrasyonu ve statik tutarlılık | Tamamlandı |
| Altı candidate file — LAB / PROMPTS / EXPECTED-OUTPUTS | Birebir aynı |
| P02 / P05 prompt equivalence | Birebir aynı |
| Structured Prompt Template | On block; yedi zorunlu alan |
| P06 independent probes | Dört probe; expected rule adları prompt dışında |
| Common A/B rubric | 100 puan; örnek skorlar temsili |
| Acceptance Criteria traceability | AC-01–AC-17 |
| Instructor slide ve demo coverage | 22 slide, 12 demo (11 zorunlu, 1 opsiyonel) |
| PowerPoint package integrity | Doğrulandı |
| PowerPoint görsel kontrolü | Bekliyor |
| Actual six-file creation, YAML runtime parsing ve effective settings | Bekliyor |
| A/B isolation, root/scoped loading ve behavioral evidence | Bekliyor |
| Actual hashes, application usage permission ve final baseline | Bekliyor |
| M05 handoff ve nihai insan kabulü | Bekliyor |

**Content development: COMPLETE. Technical rehearsal: PENDING. M05 handoff: NOT VERIFIED.** Altı candidate file application repository'ye eklenmemiştir. Static validation ve illustrative scores actual loading veya behavioral compliance evidence değildir. M05 başlangıç state'i yalnız G4 verification ve ayrı insan kabulü ile onaylanır.
